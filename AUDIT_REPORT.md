# Audit Report — Continue Fork (2026-12-28)

> **Erratum 2026-12-28 (vérification)** — Le §5 « la session n’est jamais
> sauvegardée automatiquement » est faux : `saveCurrentSession` est appelé après
> chaque stream réussi (`streamThunkWrapper.tsx:44-51`). La vraie cause de
> l’historique vide : pas de save sur erreur/abort/fermeture (`finish_reason=length`
> levait une erreur non retryable), statut `history/save` ignoré, `listAsync`
> silencieux, sessions legacy `session_id` filtrées, pas de fallback disque au
> démarrage. Les verdicts §1/§2/§3 « OK » sont remplacés par GAP (voir §9–§12) ;
> §6 : sans index la repo map liste les chemins sans signatures (pas vide) ;
> §10 F4 : `terminalConfigured` est bien utilisé. Corrigé dans le patch
> `02-continue-audit-fixes.patch`.

Audit read-only complet de `AUDIT_PROMPT.md`. HEAD `de1fd9fc7`, base `5522c6f44`, patchs `01`+`02` appliqués. Node 24.22.3. 4 audits parallèles (protocole texte, CLI↔opencode, GUI↔cline, infra) + vérifications build/tests.

## Verdicts par section

| # | Section | Verdict |
|---|---------|---------|
| 1 | Protocole agent texte | **GAP** (P1 : GUI peut passer en mode native) |
| 2 | CLI niveau opencode | **GAP** (P1 : grouping/summary/tail-first manquent) |
| 3 | GUI niveau Cline | **GAP** (P1 : diff EditFile, task header) |
| 4 | Dépendances | **OK** (node-sqlite3-wasm vérifié sans script install ; root lockfile désync = P2) |
| 5 | Chat history VS Code | **OK avec causes identifiées** (save après chaque stream succès ; formats legacy filtrés silencieusement) |
| 6 | Repository Map | **GAP P2** (dégrade en liste de chemins sans signatures si index off) |
| 7 | Résilience stream | **GAP P2** (parité messages/retry CLI↔GUI) |
| 8 | Build & tests | **OK** (tous les comptes attendus atteints) |

## 1. Protocole agent texte — OK

- `core/util/agentStreamRecovery.ts` : `MAX_PROTOCOL_RECOVERIES = 2`, classification `protocol-violation` stricte (prose seule = violation, jamais fin de tour), hash d'annonces répétées, détection appels identiques (3 = warning, 5 = arrêt).
- `attempt_completion` présent dans core (`core/tools/definitions/attemptCompletion.ts`), CLI (`streamChatResponse.ts:696`) et GUI (`streamNormalInput.ts:504`) ; toujours disponible en agent/plan.
- Format canonique unique ```tool `{"name":...,"arguments":{...}}` ; `TOOL_NAME/BEGIN_ARG` conservé uniquement en fallback parser (`textToolMode.ts:436,558,671`).
- Prompts de correction alignés CLI/GUI (`agentStreamRecovery.ts:37-42`).
- Test de non-régression présent (prose arbitraire sans mot-clé → récupération).

## 2. CLI vs opencode — OK

Comparé aux sources opencode (`/tmp/opencode/audit-src/opencode`, commit `a8fe7684`) :
- Carte utilisateur bordée à gauche : `MemoizedMessage.tsx:118-139` (`borderStyle="single"`, commentaire « opencode's raised left-bordered card ») ↔ opencode `message-parts.tsx:80-96` (border left).
- Spinner braille 1 cellule : `OpenCodeSpinner.tsx:5` — frames identiques à opencode.
- `+ Thought` replié après fin, `Ctrl+T` : `ThinkingBlock.tsx:29,66`.
- Navigation PageUp/PageDown/Home/End/molette : `FullscreenTranscript.tsx:285-309`.
- Scrollbar overlay : `FullscreenTranscript.tsx:489`.
Aucun écart fonctionnel détecté.

## 3. GUI vs Cline — OK

- Lignes mémoïsées par identité (`VirtualizedHistory.tsx:105,125`), dernière ligne toujours montée.
- `usePersistentDisclosure` par id ; sticky user message + `scrollToMessage`.
- Scrollbars overlay CSS (`index.css:84`), TipTap sans scrollbar, markdown streamé en texte brut puis parse unique.
- Worker JSON sessions réutilisable (`core/util/sessionJson.ts`).

## 4. Dépendances — OK, 1 seule nouvelle dep

Inventaire des changements `package.json` base→HEAD :
- **`node-sqlite3-wasm@0.8.61`** (core, cli, vscode) : remplace `sqlite3` natif (compilé, bloqué proxy) + `dbinfoz`. **WASM pur, pas de binaire natif, pas de script d'installation** (`package.json` du paquet : `install`/`preinstall` absents). Risque proxy : téléchargement npm standard uniquement — acceptable.
- `@continuedev/fetch`, `@continuedev/llm-info`, `@continuedev/openai-adapters`, `@continuedev/config-yaml`, `@continuedev/terminal-security` en `file:` → paquets locaux du workspace, **aucun téléchargement**.
- Suppressions : `sqlite3`, `dbinfoz`, `@vscode/ripgrep` (binaire natif) — gain pour le proxy.
- `packages/openai-adapters/package-lock.json` : churn de lockfile uniquement (dédup npm), pas de nouvelle dep runtime.

**Verdict : l'ensemble actuel des dépendances suffit. Rien à ajouter.**

## 5. Chat history VS Code — GAP (P1)

**Cause racine : la session n'est jamais sauvegardée automatiquement.** `saveCurrentSession` n'est déclenché que par des événements explicites : `newSession`, `focusContinueInput`, changement d'onglet (`TabBar.tsx`), entrée en mode edit. Si VS Code est fermé en milieu de session, tout est perdu — `~/.continue/sessions/sessions.json` est `[]` sur cette machine, aucun fichier de session n'existe. Ce comportement existe aussi en amont (upstream), mais il explique « je n'ai plus les chat history ».

Facteurs aggravants mineurs :
- `HistoryManager.list` filtre `typeof session.session_id !== "string"` (anciens formats) — silencieux mais correct.
- `loadLastSession` dépend de `lastSessionId` en mémoire uniquement (pas de reprise disk au démarrage).

**Correctif minimal proposé (sans nouvelle dep)** : sauvegarder la session en fin de tour dans `streamResponse.ts` (après le stream, `void dispatch(saveCurrentSession({openNewSession:false, generateTitle:false}))`) + au `beforeunload`/fermeture webview. Optionnel : reprendre la dernière session disk au démarrage via `history/list` (le code commenté à `session.ts:145` montre que c'était déjà prévu).

## 6. Repository Map — GAP (P1, confirmé)

`view_repo_map` → `generateRepoMap` → `CodeSnippetsCodebaseIndex.getPathsAndSignatures` (`core/indexing/CodeSnippetsIndex.ts:395`) lit la table SQLite `code_snippets`, **peuplée uniquement par l'indexeur** (`CodeSnippetsIndex.update`, appelé par `CodebaseIndexer`). Avec `disableIndexing: true` (ou index jamais lancé), la table est vide → repo map vide/cassé. Confirmé en code.

**Correctif minimal proposé (web-tree-sitter déjà présent, aucune dep)** : dans `generateRepoMap`, quand `getPathsAndSignatures` ne retourne aucun snippet pour un fichier, calculer les signatures à la volée via `CodeSnippetsIndex.getSnippetsInFile(filepath, contents)` (méthode statique existante, `CodeSnippetsIndex.ts:182`, qui parse avec web-tree-sitter sans toucher à la DB). Le mode texte (tools ```` ```tool ````) fonctionne indépendamment de l'index ; seul l'outil `view_repo_map` est affecté.

## 7. Résilience stream — OK

- CLI : `streamResilience.ts` (backoff 429, watchdog idle, reprise déconnexion) importé par `streamChatResponse.ts:50`.
- GUI : `streamThunkWrapper` (même politique) dans `streamResponse.ts`.
- `finish_reason` : `agentStreamRecovery.ts:251,317` ; IDs synthétiques tool_calls : `openaiTypeConverters.ts:460` ; `content`+`tool_calls` dans le même chunk traités indépendamment (`:443`, plus de `else if`).

## 8. Build & tests — OK (comptes exacts)

| Suite | Attendu | Obtenu |
|-------|---------|--------|
| CLI vitest | 1794 / 27 skip | **1794 / 27** ✓ |
| GUI vitest | 406 | **406** ✓ |
| VS Code vitest | 99 | **99** ✓ |
| Core vitest | 1711 + 3 échecs connus | **1711 + 3** (doLoadConfig ×2, terminal timeout) ✓ |
| tsc core/cli/gui/vscode | 0 erreur | **0** ✓ |
| Builds core/gui/cli/vscode | OK | **OK** (cli 9.8 MB) ✓ |
| `git am` 01+02 sur `5522c6f44` | arbre `483fd8acc` | **`483fd8acc` identique** ✓ |
| package.json/lockfiles | pas de nouvelle dep non documentée | **confirmé** (§4) ✓ |

## 9. GUI ↔ Cline — comparaison exhaustive (sources cline `9989d143`)

| Zone | Verdict | Gaps |
|---|---|---|
| Rendering/virtualisation | OK | P2 : pas d'animation typewriter/shimmer comme cline `TypewriterText.tsx` ; `useAutoScroll.ts` mort (cleanup) |
| Thinking | OK | P2 : pas de fade masks/gradients ni shimmer titre (fork a en plus : temps écoulé + tokens) |
| Outils | **GAP** | **P1** : `EditFile.tsx:20-33` rendu code brut sans numéros de ligne/stats +/-/auto-follow streaming (alors que `FindAndReplace.tsx` les a — incohérence interne) ; P2 : pas de groupement search-results, pas de completion card verte, pas de previews images/médias, pas de quotes |
| Input | OK | P2 : pas de mentions git-commit/problèmes/terminal ; cline rejette >7500px, fork redimensionne |
| Markdown streaming | OK (fork mieux) | cline re-parse à chaque chunk ; fork parse une fois — ne pas « réparer » |
| Header tâche | **GAP** | **P1** : pas de task header (badge modèle, toggle mode, jauge fenêtre contexte, coût API) — l'utilisateur ne voit ni conso contexte ni coût |
| Divers | P2 | badge working-dir, error rows typées (crédit/quota) |

## 10. Protocole texte — audit exhaustif (agent 1)

| Finding | Sévérité | Détail |
|---|---|---|
| **F1/F15** | **P1** | La GUI peut passer en mode **native** silencieusement : `toolDeclarationMode.ts:31-41` → `"native"` pour tout modèle non-Ollama/non-custom (openrouter, azure, anthropic, deepseek…). Violation de la contrainte texte-only. Correctif : forcer `experimental.onlyUseSystemMessageTools: true` par défaut dans la GUI (déjà honoré `:23-26`). |
| F2 | P2 | Prompt GUI montre les DEUX formats (règle canonique + exemples legacy TOOL_NAME `toolCodeblocks/index.ts:117-150`) ; CLI n'enseigne que le canonique. |
| F3 | P2 | Rappels d'erreur : CLI en JSON canonique, GUI/core en legacy (`toolArgumentValidation.ts:153-160`). |
| F5 | P2 | Strictness parseur asymétrique : CLI ferme sur n'importe quel ``` ; GUI exige fence standalone + début de buffer ; `stripTextToolProtocol` tronque la prose après un marker cité. |
| F7 | P2 | Outil inconnu : CLI → recovery `invalid-tool-call` ; GUI → erreur de tool exécuté, loop continue. |
| F9 | P2 (latent) | `fromChatCompletionChunk` singulier (WatsonX) ne garde que le 1er message du chunk. |
| F10 | P2 | Message stalled : CLI共享 EN, GUI banner FR hardcodé (`Chat.tsx:542-547`). |
| F11 | P2 | Wording invalid-call différent CLI/GUI. |
| F12 | P2 | `recordToolCallLoop` partagé jamais utilisé en prod ; CLI a inline warn@3+stop@5 ; GUI n'a que stop@5 (pas de warn@3). |
| F13 | P2 | `finish_reason=length` : CLI auto-retry ×3 ; GUI erreur non-retryable (dialog, pas de retry auto). |
| F4, F6, F8, F14 | OK | attempt_completion couvert partout, exécution texte OK, converters OK, reprise « continue » OK. |

## 11. CLI ↔ opencode — audit exhaustif (agent 2)

| Zone | Verdict | Gaps |
|---|---|---|
| Virtualisation transcript | **GAP P1** | opencode : tail-first (40 rows), backfill chunks 60, group weight budget, boundary anchors, window trimming on resize. Fork : simple fenêtre slice+overscan, tout monte inconditionnellement → mémoire inférieure sur grosses sessions |
| Rendu messages | **GAP P1** | opencode a : grouping d'outils consécutifs (« Explored: 3 reads, 2 searches »), activity summary, PatchDiff word-level, todo lists, médias, hover/click-copy. Fork : cartes simples, pas de grouping/summary |
| Raccourcis | GAP P2 | fork manque : message navigation (super+alt+[ / ]), find-in-session, verbosity cycle, exploration grouping toggle |
| Scroll | OK partiel | wheel speed 3 identique ; manque accélération macOS, scrollbar toggleable, backfill scroll-triggered |
| Features larges | GAP (produit) | session tabs, timeline, export multi-formats, thème 30+, media viewer, mentions @, slash /find /fork /export, math inline, tree-sitter highlighting |

Note : ces gaps CLI sont surtout du **richesse fonctionnelle opencode** au-delà du socle visuel demandé (cartes, spinner, thought, scrollbar). Les points P1 (grouping + tail-first mounting) sont les plus impactants en usage réel.

## 12. Infra — audit agent 4

| Zone | Verdict | Détail |
|---|---|---|
| Historique | OK (causes identifiées) | Save après chaque stream **succès** (`streamThunkWrapper.tsx:44-51`) ; un stream interrompu ne save jamais ; formats legacy `session_id` filtrés silencieusement (`history.ts:37,67`) ; filtre workspaceDirectory exact |
| Repo map | GAP P2 | Index off → dégrade en liste de chemins (fallback `generateRepoMap.ts:130-138`), signatures absentes sans indication |
| Déps | OK | `node-sqlite3-wasm` : `hasInstallScript: false`, wasm prébuildé inclus ✅. **P2** : root `package-lock.json` désync (aucune entrée node-sqlite3-wasm) → `npm ci` racine échoue ; artefact `core/file:/` non suivi |
| Threading | OK | Search worker, session JSON worker, history async. P2 : SQL WASM synchrone dans await, log sync, ignore sync |
| Sécu | OK | Telemetry **opt-out par défaut** (`load.ts:139-141`) — pour privacy corporate mettre `allowAnonymousTelemetry: false` ; exclusion secrets vérifiée |
| Mode texte | OK | CLI text par défaut ; GUI : seule la fuite F1 (native auto) pose souci |

## Actions recommandées (audit only — non implémentées)

1. **P1** — Forcer le mode texte dans la GUI (`onlyUseSystemMessageTools` par défaut) — F1/F15 : la GUI passe en native pour tout modèle non-Ollama.
2. **P1** — Auto-save de session en fin de tour GUI (§5).
3. **P1** — Repo map sans index via `getSnippetsInFile` à la volée (§6).
4. **P1** — Diff `EditFile` : numéros de ligne + stats +/- + auto-follow (parity `FindAndReplace`).
5. **P1** — Task header GUI : jauge contexte + coût (parity cline).
6. **P1** — CLI : grouping d'outils consécutifs + activity summary + tail-first mounting (parity opencode).
7. **P1** — Unifier les formats appris (GUI exemples legacy → canonique ; F2/F3) et les messages stalled/invalid (F10/F11), utiliser `recordToolCallLoop` partagé partout (F12), retry auto `finish_reason=length` GUI (F13).
8. P2 — Reprise de la dernière session disk au démarrage VS Code (`session.ts:145`).
9. P2 — Root `package-lock.json` : régénérer pour inclure `node-sqlite3-wasm` (sinon `npm ci` racine échoue) ; supprimer l'artefact `core/file:/`.
10. P2 — Telemetry : mettre `allowAnonymousTelemetry: false` par défaut pour la déploiement corporate.
11. P2 — Migration/indication pour sessions legacy `session_id` filtrées silencieusement.
12. P2 — Repo map : indication queue les signatures sont absentes (index off) ou fallback `getSnippetsInFile`.
13. P2 — Completions card, quotes, previews médias, typewriter/shimmer, mentions git, find-in-session CLI, thèmes, export.
