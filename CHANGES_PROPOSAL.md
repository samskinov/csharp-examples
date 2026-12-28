> **Statut (2026-12-28)** : tous les lots A–F sont implémentés dans le patch `02-continue-audit-fixes.patch` (l’ancien 02 est intégré dans `01-continue-improvements.patch`). Validation Node 24.15 : CLI 1797 passés / 27 ignorés, GUI 409, VS Code 99, core vitest 1717 + 3 échecs préexistants, Jest ciblés 49, builds/tsc OK, `git am` 01+02 vérifié.

# Proposition de changements — suite à l'audit (2026-12-28)

Base : `continue/` HEAD `de1fd9fc7` (base upstream `5522c6f44`, patchs 01+02).
Contraintes : **aucune modification de dépendances** (`package.json`/lockfiles inchangés),
**mode appel outil texte uniquement** (pas de tools natifs), patch 01 complet + nouveau patch incrémental.

---

## 0. Vérification du rapport d'audit — corrections

Le rapport `AUDIT_REPORT.md` contient des affirmations fausses ou contradictoires :

| Point | Rapport | Réalité vérifiée |
|---|---|---|
| §5 historique "jamais sauvegardée automatiquement" | faux | **Sauvegardée après chaque stream réussi** : `streamThunkWrapper.tsx:44-51` (`saveCurrentSession`) ; aussi sur `newSession`/`focusContinueInput` (`Layout.tsx:64,95`, `useMainEditorWebviewListeners.ts:69,98`). §12 le dit correctement. |
| §1/§2/§3 "OK" vs §10/§11/§9 "GAP" | contradiction | Les vrais verdicts : protocole **GAP** (F1 P1), CLI **GAP** (grouping/tail-first), GUI **GAP** (EditFile diff, task header). |
| §6 repo map "vide/cassé" sans index | inexact | Ça **dégrade en liste de chemins** (fallback `generateRepoMap.ts:128-138`) ; seules les **signatures** manquent. |
| §10 F4 `terminalConfigured` jamais utilisé | faux | Utilisé dans `if (!terminalConfigured \|\| ...)` (`selectActiveTools.ts:46-58`). |
| §7 "OK" vs §10 F13 | contradiction | F13 confirmé : `isRetryableStreamError` (`agentStreamRecovery.ts:387-426`) ne matche pas `finish_reason=` ; CLI retry ×3 (`streamResilience.ts`), GUI `throw` non retryable (`streamNormalInput.ts:507-515`). |

Autres points confirmés :
- **F1 P1** : `toolDeclarationMode.ts:31-41` → `"native"` pour tout modèle non-Ollama/non-custom ; `streamNormalInput.ts:235-247` envoie alors `completionOptions.tools`.
- **CLI** : pas de grouping d'outils ni activity summary ; virtualisation = simple slice (`FullscreenTranscript.tsx:405-416`), ouvert manque tail-first (`TRANSCRIPT_TAIL_ROWS=40`), backfill 60 et `rowWeight` (opencode `routes/session/mount-budget.ts`).
- **GUI** : `EditFile.tsx:20-33` = code block simple (pas de stats +/-/numéros) alors que `FindAndReplace.tsx:75-86,296-353` utilise déjà `diffLines` et affiche les stats ; `useAutoScroll.ts` mort ; `ContextStatus.tsx` n'apparaît que ≥60 % de contexte (pas de header permanent).
- **Déps** : `node-sqlite3-wasm@0.8.61` vérifié `hasInstallScript: false`, wasm prébuildé — rien à ajouter. Root `package-lock.json` désync = préexistant/hors périmètre (ne pas y toucher).
- Artefact de test `core/file:/` supprimé du worktree.

---

## 1. Cause réelle de l'historique VS Code vide

La sauvegarde existe mais elle est **conditionnelle et silencieuse** :

1. `saveCurrentSession` n'est appelé qu'**après un `runStream()` sans exception** (`streamThunkWrapper.tsx:44-51`). Or en mode texte strict / LLM d'entreprise :
   - `finish_reason=length` → **`throw`** (`streamNormalInput.ts:507-515`), non retryable (F13) → dialog d'erreur → **aucun save** ;
   - toute erreur terminale après les 4 retries (timeout, 5xx, parse) → **aucun save** ;
   - fermeture VS Code / rechargement webview pendant un stream → **aucun save** (pas de handler `pagehide`/`beforeunload`).
2. `updateSession` ignore le statut de `history/save` (`gui/src/redux/thunks/session.ts:79`) : un échec de sauvegarde est invisible.
3. `listAsync` avale toute erreur de lecture/parse (`history.ts:82`) et filtre sans trace les sessions legacy (`typeof session.session_id !== "string"`, `history.ts:37,67`).
4. Au démarrage, si la session persistée (`session.id` en localStorage) n'a pas été sauvée sur disque, `loadSession` récupère un session vide (`loadAsync` catch → historique vide) et il n'y a **aucun fallback** vers la dernière session disque (`loadLastSession` n'est pas appelé au démarrage, code `history/list` commenté `session.ts:143-152`).
5. `sessions.json` `[]` sur la machine d'audit = cohérent avec « jamais installé ici » (l'utilisateur patche au travail).

**Conséquence** : une session dont un tour échoue ou est interrompu n'est jamais persistée ; l'utilisateur voit un historique vide.

---

## 2. Changements proposés (aucune nouvelle dépendance)

### Lot A — Historique fiable (P0/P1, cause utilisateur)
- `gui/src/redux/thunks/streamThunkWrapper.tsx` : sauvegarder dans un `finally`/après le catch terminal (succès, erreur, abandon, stall) ; isoler l'échec de sauvegarde dans son propre try/catch pour ne jamais transformer une réponse réussie en erreur de stream.
- `gui/src/redux/thunks/session.ts` : vérifier `result.status` de `history/save` et logguer/signaler ; ne pas ignorer.
- `gui/src/components/Layout.tsx` (ou `ParallelListeners.tsx`) : sauvegarde fire-and-forget (`ideMessenger.post("history/save", snapshot)`) sur `pagehide`/`visibilitychange hidden`.
- `gui/src/redux/thunks/streamNormalInput.ts` + `core/util/agentStreamRecovery.ts` : rendre `finish_reason=length` retryable/reprenable côté GUI comme en CLI (parité F13), au lieu de `throw`.
- `core/util/history.ts` :
  - migration douce des sessions legacy `session_id` → `sessionId` (au lieu de les masquer) ;
  - écrire `sessions.json` de façon atomique (tmp + rename) et sérialiser les saves (file/mutex) pour éviter la corruption en cas d'écritures concurrentes ;
  - logguer les erreurs de lecture au lieu de retourner `[]` en silence.
- `gui/src/hooks/ParallelListeners.tsx` : après `refreshSessionMetadata`, si l'historique courant est vide et qu'une session disque existe, la charger (fallback dernier session) — réutilise `loadLastSession`/`history/list`.
- Tests : save sur erreur/abort, retry `finish_reason=length`, migration legacy, fallback démarrage, atomicité concurrente.

### Lot B — Cohérence protocole texte strict (P1)
- `gui/src/redux/util/toolDeclarationMode.ts` : **mode texte par défaut** ; natif uniquement sur `experimental.onlyUseSystemMessageTools === false` explicite (élimine F1/F15). Tests mis à jour.
- `core/tools/systemMessageTools/toolCodeblocks/index.ts` : exemples du prompt en format canonique ```tool JSON uniquement (supprimer les exemples legacy TOOL_NAME/BEGIN_ARG de l'enseignement) — fallback parser conservé.
- `core/tools/toolArgumentValidation.ts` : rappel d'arguments invalides en JSON canonique (aligné CLI `validateToolArgs.ts`).
- `core/util/agentStreamRecovery.ts` : utiliser `recordToolCallLoop` partagé dans CLI (`streamChatResponse.ts` inline) et GUI (`callToolById.ts`, ajouter warn@3) ; supprimer les duplications.
- `gui/src/pages/gui/Chat.tsx:542-547` : utiliser `PROTOCOL_STALLED_MESSAGE` partagé (EN) au lieu du bandeau FR codé en dur.
- Unifier le préfixe « invalid tool call » CLI/GUI.
- Unifier le parseur de bloc ```tool dans core (mêmes règles de fence/fermeture) utilisé par CLI et GUI ; garder `TOOL_NAME/BEGIN_ARG` en fallback uniquement.
- Tests : texte par défaut GUI, prompt identique CLI/GUI, loop warn@3/stop@5 partagé, `finish_reason` parity.

### Lot C — Repository Map sans index (P1, cause utilisateur)
- `core/indexing/CodeSnippetsIndex.ts` : exposer `getSnippetsInFile` en statique/helper réutilisable (déjà web-tree-sitter, aucune dep).
- `core/util/generateRepoMap.ts` : pour chaque URI sans signature en base (ou si `code_snippets` est vide), calculer les signatures à la volée via tree-sitter + queries existantes (`code-snippet-queries/*.scm`), avec cache par génération et respect du budget tokens. Fallback liste de chemins si parse impossible.
- Tests : repo map avec SQLite vide/index désactivé → signatures présentes.

### Lot D — GUI parité Cline (P1)
- `gui/src/pages/gui/ToolCallDiv/EditFile.tsx` : affichage diff avec numéros de ligne, stats `+/-` et bandes vert/rouge en réutilisant `diffLines` (déjà utilisé par `FindAndReplace.tsx`), auto-follow pendant le stream.
- Header compact permanent dans `Chat.tsx` (ou composant dédié) : badge modèle, toggle mode, jauge contexte (`state.session.contextPercentage`, déjà calculé) visible en continu — remplacer l'apparition conditionnelle ≥60 % de `ContextStatus` (ou l'intégrer).
- (P2) masques dégradés + shimmer thinking, removals `useAutoScroll.ts`.

### Lot E — CLI parité opencode (P1)
- `extensions/cli/src/ui/components/FullscreenTranscript.tsx` : tail-first mounting (monter les ~40 dernières lignes, backfill par chunks de 60 au scroll haut, pin viewport si l'utilisateur n'est pas en bas) comme opencode `routes/session/index.tsx` + `mount-budget.ts`.
- Grouping des appels d'outils consécutifs + résumé d'activité (« Explored: 3 reads, 2 searches ») dans le rendu transcript (`ChatScreenContent`/`MemoizedMessage`).
- (P2 optionnel) accélération scroll macOS, scrollbar toggle, raccourcis message next/prev, find-in-session.

### Lot F — Nettoyage / divers (P2)
- Supprimer code mort (`useAutoScroll.ts`), logs/erreurs silencieuses.
- Télémétrie : passer `allowAnonymousTelemetry` à `false` par défaut pour le déploiement corporate (option à valider).
- Ne PAS toucher `package.json`/lockfiles (root lock désync laissée telle quelle).

---

## 3. Workflow patchs (règle utilisateur)

1. **Consolider l'ancien** : intégrer `02-continue-cline-gui-agent-protocol.patch` dans `01-continue-improvements.patch` → `01` unique = base `5522c6f44` → arbre `483fd8acc` (HEAD `de1fd9fc7`). Vérifier `git am 01` sur base propre.
2. **Implémenter** les lots retenus sur `continue/` au-dessus de `de1fd9fc7`, sans toucher aux dépendances.
3. **Valider** : `tsc` core/cli/gui/vscode, tests CLI/GUI/VS Code/core (mêmes comptes + nouveaux tests), builds, diff `package.json`/lockfiles vide.
4. **Créer le nouveau patch incrémental** `02-continue-history-text-parity.patch` via `git format-patch -1 HEAD --stdout`, à appliquer après le `01` consolidé.
5. **Vérifier la chaîne** `5522c6f44` + `01` + `02` → arbre identique au nouveau HEAD.
6. Mettre à jour `.github/workflows/windows-vsix.yml`, `continue-vsix-build.md`, `AUDIT_CONTINUE_REMAINING_ISSUES.md`, commit + push `examples/` sur `origin/main`.
