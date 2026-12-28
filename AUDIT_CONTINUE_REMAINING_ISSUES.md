# Audit post-patch Continue — défauts restants et corrections requises

> **Mise à jour patch 02 audit fixes (2026-12-28)** — Distribution en **2 patchs** :
> `01-continue-improvements.patch` (consolidé unique : anciens 01→13 **et** ancien
> protocole strict/Cline, arbre `483fd8acc`, = HEAD `de1fd9fc7`) et
> `02-continue-audit-fixes.patch` (incrémental, arbre `db1273267`). Le patch 02
> corrige l’audit : historique fiable (save sur tous les chemins, `pagehide`,
> statut vérifié, écritures atomiques/sérialisées, migration sessions legacy
> `session_id`, fallback dernière session), mode texte **par défaut** en GUI
> (natif seulement sur `onlyUseSystemMessageTools: false`), prompts/exemples/
> rappels en JSON canonique unique + parseur partagé, `recordToolCallLoop` et
> messages stalled/invalid partagés, reprise `finish_reason=length` côté GUI,
> Repository Map avec signatures à la volée via web-tree-sitter sans index,
> diff `EditFile` avec numéros/stats/bandes/auto-follow, header tâche permanent,
> thinking fade/shimmer, suppression `useAutoScroll`, CLI tail-first + grouping
> d’outils, télémétrie opt-in par défaut. Validation Node 24.15 : CLI 1797 /
> 27 ignorés, GUI 409, VS Code 99, core vitest 1717 + 3 échecs préexistants,
> Jest ciblés 49, builds/tsc OK, `git am` 01+02 vérifié sur `5522c6f44`
> (arbres `483fd8acc626d5a4a88bc2708204657fb03fe59e` puis
> `db1273267fa912741482671044afc858c07d7f96`). Les sections historiques
> ci-dessous gardent la trace de l’audit 01→12.

Audit du 2026-12-23 sur le checkout `continue/` (HEAD `c6449048e`, empilement
01→10 appliqué, arbre de travail propre). Audit en lecture seule : aucun code
modifié.

## 1. Résumé exécutif

- **CLI** : maturation correcte — boucle agent, mode texte, plein écran et
  blocage réseau sont en place et testés (1759 tests passés). Reste : pas de
  streaming visible en mode texte (le mode par défaut), heuristiques de
  continuation trop étroites, progression des tools invisible.
- **VS Code** : gel confirmé par I/O synchrone dans l'extension host
  (`nativeSearch.ts`) et par pertes silencieuses de données dans le reducer
  `streamUpdate` (early `return` sur batch).
- **Core partagé** : deux implémentations parallèles CLI/GUI divergentes
  (retries, watchdog, parsing tool calls) ; la conversion OpenAI perd des
  `tool_calls` dans des cas légitimes.
- **Patchs** : 10/10 localisés et intégrés (38 commits empilés, `git am`
  vérifié sur worktree propre). 9 corrects ; **1 partiellement correct**
  (patch 10, qui introduit une régression GUI mesurée : 1 test en échec).
- **Problèmes les plus graves** : perte silencieuse de tool calls (GUI),
  absence de streaming texte, continuation de l'agent limitée à des regex
  anglaises.
- **Face aux benchmarks** : OpenCode et Cline rendent la boucle
  déterministe côté outils (`finish_reason` et index→id) là où Continue reste
  sur des heuristiques texte ; c'est l'écart de fiabilité principal.

## 2. Validation des patchs existants

| Patch | Problème d'origine | Implémentation actuelle | Statut | Corrections restantes |
|---|---|---|---|---|
| 01-continue-improvements | stream fragile, 429, freezes | retries/backoff CLI, watchdog, `response.ok` | CORRECTLY FIXED | — |
| 02-continue-cli-modes | pas de modes chat/agent | modes + streaming live + virtualisation | CORRECTLY FIXED | — |
| 03-continue-fallbacks | SQLite natif, ripgrep | `node-sqlite3-wasm`, recherche intégrée | CORRECTLY FIXED | — |
| 04-continue-cli-tools | tools natifs cassés en texte | system message unique, XML repair, VSIX ciblé | CORRECTLY FIXED | — |
| 05-continue-vscode-activation | activation Windows | logs, CA système, win-ca ; CI succès run 45440621810 | CORRECTLY FIXED | — |
| 06-continue-agent-performance | agent lent | outils agent, tokenizer worker | CORRECTLY FIXED | — |
| 07-continue-text-tools | mode texte OpenAI-compatible | alias, réparation args, limite 100, virtualisation GUI | CORRECTLY FIXED | — |
| 08-continue-cli-streaming-vscode | affichage streaming instable | hauteur fixe, queue, flush | PARTIALLY FIXED | le stabilisateur est neutralisé en mode texte par le défaut CLI-1 (aucun `onContent` déclenché) ; le gain utilisateur est invisible |
| 09-continue-no-web-fullscreen-cli | accès web, scroll CMD | suppression web, blocage réseau, alt-screen | CORRECTLY FIXED | — |
| 10-continue-runtime-maturity | arrêts prématurés, freeze GUI | auto-continuation, classify terminal, webview protocol, backpressure | PARTIALLY FIXED | régression GUI mesurée (test `streamResponse_toolCalls` en échec), `return` perdrant les batches (GUI-1), heuristiques d'annonce GUI en anglais uniquement |

Preuves : empilement 14+4+1+6+1+1+1+1+1+8 = 38 commits ; `git am` du patch 10
sur 81226b4f1 → propre ; tests CLI 1759 passés ; GUI 397 passés / **1 échec** ;
vscode webviewProtocol 8 passés.

## 3. Corrections critiques restantes — P0/P1

### [P1] [CONFIRMED] GUI-1 — `streamUpdate` abandonne la fin d'un batch

- **Component:** VS Code (gui)
- **Existing patch:** 10
- **Affected files:** `gui/src/redux/slices/sessionSlice.ts`
- **Affected symbols:** reducer `streamUpdate`
- **Code references:** lignes 576-611 (`return` ligne 610)
- **Current behavior:** dès qu'un message du batch matche
  `/<think>([\s\S]*)<\/think>([\s\S]*)/`, le reducer fait `return` au lieu de
  `continue` : tous les messages suivants du même batch (typiquement les
  `tool_calls` du tour) sont jetés silencieusement.
- **Problem:** avec le batching 256 chunks du patch 10, un provider qui
  envoie contenu + tool_calls dans le même batch perd les tool_calls.
- **Root cause:** early return au lieu de break/continue dans la boucle de
  traitement du batch.
- **Impact:** tool calls disparus, tour incohérent, agent qui s'arrête alors
  qu'il devait appeler un outil — exactement le symptôme « arrêt prématuré ».
- **Required correction:** remplacer `return` (ligne 610) par `continue` pour
  traiter le reste du batch.
- **Acceptance criteria:** test GUI ajouté : batch mélangeant message texte
  `<think>`, tool_calls et messages suivants → tous présents dans
  `state.history` ; suite `streamResponse_toolCalls` verte.
- **Dependencies:** aucune.
- **Confidence:** CONFIRMED (lecture du code, `return` en fin de bloc).

### [P1] [CONFIRMED] CORE-1 — conversion OpenAI : `content` exclusif de `tool_calls`

- **Component:** Shared Core
- **Existing patch:** aucun
- **Affected files:** `core/llm/openaiTypeConverters.ts`
- **Affected symbols:** `fromChatCompletionChunkAll`, `fromChatResponse`
- **Code references:** lignes 399-404 (`else if (delta.tool_calls)`), ligne
  321 (même schéma)
- **Current behavior:** si un chunk contient `delta.content` **et**
  `delta.tool_calls`, les tool_calls sont silencieusement ignorés.
- **Problem:** certains serveurs compatibles envoient les deux dans le même
  chunk ; les tool_calls disparaissent.
- **Root cause:** `else if` au lieu de deux branches indépendantes.
- **Impact:** appels d'outils perdus, agent texte là où le modèle a émis un
  appel.
- **Required correction:** tester `delta.content` et `delta.tool_calls`
  indépendamment (pas de `else`).
- **Acceptance criteria:** test unitaire : chunk `{content, tool_calls}` →
  deux messages produits.
- **Dependencies:** aucune.
- **Confidence:** CONFIRMED.

### [P1] [CONFIRMED] GUI-2 — fragments tool_calls sans `index` fusionnés dans le mauvais appel

- **Component:** VS Code (gui)
- **Existing patch:** aucun
- **Affected files:** `core/llm/openaiTypeConverters.ts`,
  `gui/src/redux/slices/sessionSlice.ts`
- **Affected symbols:** `fromChatCompletionChunkAll` (l. 405-417),
  `applyToolCallDelta` (sessionSlice.ts:122-161)
- **Current behavior:** la conversion supprime `index` des fragments ; le GUI
  retombe sur « dernier tool call connu » quand `id` est absent. Le CLI, lui,
  maintient une map `index→id` (`processToolCallDelta`,
  `extensions/cli/src/stream/streamChatResponse.helpers.ts`).
- **Problem:** les providers compatibles envoient des fragments sans id sur les
  appels parallèles ; le GUI concatène les arguments JSON du mauvais tool call.
- **Impact:** appels parallèles corrompus sous charge — exactement le scénario
  « LLM d'entreprise sous concurrence » ; cause probable de freeze par
  attente d'un appel qui ne se terminera jamais proprement.
- **Required correction:** conserver `index` dans la conversion core et
  reconstruire id→index dans `applyToolCallDelta` comme le fait le CLI.
- **Acceptance criteria:** test : 2 appels parallèles en fragments sans id →
  arguments recomposés correctement pour chaque id.
- **Dependencies:** GUI-1 (même zone).
- **Confidence:** CONFIRMED.

### [P1] [CONFIRMED] CLI-1 — aucun streaming affiché en mode texte (mode par défaut)

- **Component:** CLI
- **Existing patch:** 08 (neutralisé), 10
- **Affected files:** `extensions/cli/src/stream/streamResilience.ts`
- **Affected symbols:** `processChunk`
- **Code references:** lignes 81-92
- **Current behavior:** `callbacks.onContent` n'est appelé que dans la branche
  `toolMode === "native"` (via `processChunkContent`,
  `streamChatResponse.helpers.ts:182-197`). En mode texte, le contenu est
  accumulé sans notifier l'UI.
- **Problem:** le mode texte est le défaut pour tous les providers
  (`ToolPermissionService.ts:55`). `StreamingContent` ne reçoit jamais rien :
  spinner jusqu'à la fin du tour, puis texte d'un coup.
- **Impact:** le stabilisateur d'affichage du patch 08 est invisible pour le
  provider cible ; sensation d'inactivité prolongée.
- **Required correction:** appeler `processChunkContent` dans les deux modes.
- **Acceptance criteria:** test TUI : mode texte → `StreamingContent` reçoit
  les deltas en cours de tour.
- **Dependencies:** aucune.
- **Confidence:** CONFIRMED.

### [P1] [PROBABLE] CLI-2 — continuation limitée à des regex anglaises étroites

- **Component:** CLI (+ GUI asymétrique)
- **Existing patch:** 10
- **Affected files:** `extensions/cli/src/stream/streamChatResponse.ts`,
  `extensions/cli/src/tools/textToolMode.ts`,
  `gui/src/redux/thunks/streamNormalInput.ts`
- **Affected symbols:** `getToolFreeRecoveryReason` (CLI, inclut le français),
  `looksLikeToolAnnouncement` (les deux), regex ambigu après tools
  (`next step|then i'll|we still need to|remaining work|ready to`)
- **Current behavior:** la reprise automatique ne se déclenche que si le texte
  final matche une liste courte d'expressions anglaises (regex ambigu GUI
  anglais uniquement ; annonce CLI FR+EN).
- **Problem:** une transition hors liste (« Done, next task is… », « Il ne
  reste plus qu'à… », « Now I have… », etc.) met fin à la boucle sans
  récupération. Cause la plus directe du « taper Continue pour reprendre ».
- **Impact:** arrêts prématurés non couverts ; GUI plus strict que CLI
  (divergence).
- **Required correction:** élargir les listes (FR/EN) et surtout ajouter une
  règle structurelle : après un tour d'outils réussi, si aucun critôme de
  fin légitime n'est détecté (texte final court + pas d'annonce), nudge
  automatique borné — modèle Cline `noToolsUsed` / OpenCode reminders.
- **Acceptance criteria:** test : réponse finale « Done, next task is … » →
  boucle reprise ; parity CLI/GUI sur les mêmes cas.
- **Dependencies:** GUI-1.
- **Confidence:** PROBABLE (symptôme utilisateur constant, non reproduit avec
  le provider réel).

### [P1] [CONFIRMED] GUI-3 — retry 429 par comparaison de chaînes, régression patch 10

- **Component:** VS Code (gui)
- **Existing patch:** 10 (partiellement)
- **Affected files:** `gui/src/redux/thunks/streamThunkWrapper.tsx`
- **Code references:** lignes 22-49
- **Current behavior:** classification par `message.includes("http 429")` /
  `"too many requests"` ; `"429 status code (no body)"` ne matche aucun
  pattern → pas de retry. Aucun respect de `Retry-After`.
- **Problem:** le CLI utilise déjà `error.status` (`isRetryableHttpStatus`,
  `extensions/cli/src/util/exponentialBackoff.ts`) ; le GUI reste en
  heuristique texte.
- **Impact:** sous charge serveur (429 fréquents), le GUI abandonne là où le
  CLI repart — freeze perçu.
- **Required correction:** classifier par `error.status` quand disponible
  (parité CLI), en gardant les strings en fallback.
- **Acceptance criteria:** test : erreur `{status:429}` sans corps → retry.
- **Dependencies:** aucune.
- **Confidence:** CONFIRMED.

### [P1] [CONFIRMED] FETCH-1 — un commentaire SSE `: ping` termine le stream

- **Component:** Shared Core
- **Affected files:** `packages/fetch/src/stream.ts`
- **Affected symbols:** `parseSseLine`, `parseDataLine`
- **Code references:** lignes 110-121
- **Current behavior:** une ligne `: ping` (keepalive SSE standard) renvoie
  `done:true` ; un fragment non-JSON fait thrower le stream entier.
- **Impact:** tout provider envoyant des keepalives pendant une attente de
  premier token longue le voit se terminer prématurément (chemins
  Deepseek/VertexAI/WatsonX/HuggingFace).
- **Required correction:** `: ping` → `done:false, data:undefined` ;
  `parseDataLine` malformé → log + skip au lieu de throw.
- **Acceptance criteria:** test : flux avec `: ping` intercalés → stream non
  terminé.
- **Dependencies:** aucune.
- **Confidence:** CONFIRMED.

## 4. CLI — corrections restantes

- **CLI-1** (P1) : streaming texte — voir §3.
- **CLI-2** (P1) : heuristiques de continuation — voir §3.
- **[P2] [CONFIRMED] CLI-3 — `finish_reason: content_filter` ignoré.**
  `extensions/cli/src/stream/streamResilience.ts:307-309,580-584` : seul
  `length` déclenche `TruncatedStreamError`. Ajouter `content_filter` à la
  liste des raisons de troncature. Critère : test chunk
  `finish_reason:"content_filter"` → récupération. CONFIRMED.
- **[P2] [CONFIRMED] CLI-4 — `tools` comptés dans la validation de contexte
  en mode texte.** `streamChatResponse.ts:235-241` et
  `streamChatResponse.compactionHelpers.ts:97-103` passent `tools` à
  `validateContextLength` alors que la requête texte n'envoie pas le
  paramètre `tools` (déjà décrit dans le system message) →
  surestimation → compaction prématurée, voire
  `Context length validation failed` qui interrompt l'agent
  (`streamChatResponse.ts:261-263`). Correction : ne compter `tools` qu'en
  mode natif. CONFIRMED.
- **[P2] [CONFIRMED] CLI-5 — pas de progression des tools dans la barre de
  statut.** `TUIChat.tsx:478-486` (`ActionStatus`) : spinner + timer +
  « esc to interrupt » uniquement ; aucun compteur « N tool calls » ni nom du
  tool courant. Avec CLI-1, l'utilisateur ne voit rien pendant tout un tour
  d'outils. Correction : exposer le nom/compteur du tool actif dans
  `ActionStatus`. PROBABLE en impact, CONFIRMED en absence.
- **[P3] [CONFIRMED] CLI-6 — `MemoizedMessage` re-`JSON.stringify` l'état
  des tools à chaque rendu** (`components/MemoizedMessage.tsx:198-206`) :
  O(historique) en JSON à chaque flush (~150 ms). Correction : comparer par
  identité de référence (`prevToolStates === nextToolStates`). CONFIRMED.
- **[P3] [CONFIRMED] CLI-7 — `FullscreenTranscript` : cache de hauteurs non
  invalidé au resize + pas d'indicateur de position**
  (`components/FullscreenTranscript.tsx:35-48,151-164`). Invalider `heights`
  quand `columns` change ; afficher « N nouvelles lignes plus bas ».
  CONFIRMED.

## 5. Extension VS Code — corrections restantes

- **GUI-1** (P1), **GUI-2** (P1), **GUI-3** (P1) : voir §3.
- **[P1] [CONFIRMED] GUI-4 — suite de tests GUI rouge (régression patch 10).**
  `gui/src/redux/thunks/streamResponse_toolCalls.test.ts:2307` :
  `dialogMessage` attendu `undefined`, obtenu une boîte d'erreur
  « The model stopped with no usable result… » thrown par
  `streamNormalInput.ts:527`. Cause : `looksLikeToolAnnouncement` GUI
  (anglais seulement, `streamNormalInput.ts:77-83`) se déclenche sur le texte
  ordinaire « I'll run the eval command for you. » → 2 recoveries →
  `incomplete` → throw. Preuve : le test passe sur 81226b4f1 et échoue sur
  HEAD. Correction : aligner la regex GUI sur celle du CLI (FR+EN) et
  recalibrer le test ; ne pas supprimer le test. CONFIRMED.
- **[P2] [CONFIRMED] GUI-5 — I/O synchrone dans l'extension host.**
  `extensions/vscode/src/util/nativeSearch.ts:62,127,277` :
  `readFileSync`/`readdirSync` sur le thread de l'hôte → gel de l'UI VS Code
  sur gros workspace, amplifié par les tools parallèles. Correction : passages
  async (`fs.promises` + lotissement), comme déjà fait pour le tokenizer.
  CONFIRMED (code) ; PROBABLE (reproduction gel).
- **[P2] [CONFIRMED] GUI-6 — backpressure absente côté extension.**
  `extensions/vscode/src/webviewProtocol.ts:244-263` poste chaque chunk un
  par un ; le cap GUI (`MAX_STREAM_BUFFER_*`,
  `gui/src/context/IdeMessenger.tsx:28-29`) **interrompt** le stream au lieu
  de le ralentir. Correction : batching côté extension (envoi par lots
  120 ms/256 chunks) pour que le cap GUI ne soit jamais atteint. PROBABLE.
- **[P2] [CONFIRMED] GUI-7 — timeouts en cascade incohérents.**
  Extension 15 s (`webviewProtocol.ts:10`), GUI 30 s
  (`IdeMessenger.tsx:26`), agent HTTP 2 h
  (`packages/fetch/src/getAgentOptions.ts`). Un appel légitime >15 s échoue
  côté extension avec un message ambigu. Correction : aligner les deux
  couches ou propager le timeout avec son niveau. CONFIRMED.

## 6. Core partagé — corrections restantes

- **CORE-1** (P1), **GUI-2** (P1), **FETCH-1** (P1) : voir §3.
- **[P2] [CONFIRMED] CORE-2 — `fromChatCompletionChunk` (singulier) sur le
  chemin adapter principal.** `core/llm/index.ts:1062` utilise la version qui
  ne renvoie que `chunks[0]`, alors que `core/llm/llms/OpenAI.ts:613` utilise
  `All`. Un delta reasoning+content perd un message. Correction : utiliser
  `All` partout. CONFIRMED.
- **[P2] [CONFIRMED] CORE-3 — logique dupliquée CLI/GUI sans source
  unique.** Watchdog 120 s vs 60 s, retries 1/2/4 vs 2/4/8/16 s, parsers de
  tool calls distincts, cas de récupération non couverts par le GUI
  (`invalid-tool-call` absent de `classifyAgentStreamTerminalResult`).
  Correction : extraire la classification de terminal, la liste des
  recoveries et le watchdog dans un module partagé (`packages/`) consommé
  par les deux fronts. Preuve de l'impact : GUI-4. PROBABLE (divergence
  CONFIRMED, impact utilisateur INDIRECT).

## 7. Compatibilité LLM d'entreprise

- 429 : GUI ne retrye pas (`GUI-3`) ; CLI retry correctement — défaut
  Continue, pas serveur.
- Fragments tool_calls sans id : résolution par index dans le CLI, par
  « dernier » dans le GUI (`GUI-2`) — défaut Continue.
- Keepalives SSE (`FETCH-1`) : défaut Continue pour les providers utilisant
  `streamSse`.
- Limite serveur réelle (à ne pas corriger côté Continue) : 429/throttling
  inhérents à la charge du LLM d'entreprise ; le correctif est la parité de
  retry GUI, pas plus de retries aveugles.

## 8. Écarts de maturité vs OpenCode et Cline

| Aspect | OpenCode | Cline | Continue aujourd'hui | Correction |
|---|---|---|---|---|
| Continuation de boucle | `finish` ≠ tool-calls **et** aucun tool part → sortie ; `length` → message de continuation synthétique | `noToolsUsed` injecté à chaque tour sans tool + `maxConsecutiveMistakes` | heuristiques texte seulement (CLI-2) | règle structurelle : nudge borné après tour sans tool, indépendant des regex (CLI-2) |
| Retry API | SDK + retry adapter | 3 retries auto (2/4/8 s) avec compteur affiché à l'utilisateur | CLI 1/2/4 ok ; GUI strings (GUI-3) | parité via `error.status` (GUI-3) |
| Progression visible | spinner + étapes | compteur de tentatives d'erreur dans l'UI | aucun compteur de tools (CLI-5) | CLI-5 |

Seuls ces trois écarts ont un impact démontré sur la fiabilité ; les autres
différences (multi-agent, plans) sont des capacités, pas des défauts.

## 9. Dépendances et performance

- `openai` 4.104.0 installé vs 7.82.1 sur le registre npm (vérifié le
  2026-12-23) : écart majeur, **pas** de recommandation de upgrade sans
  analyse des breaking changes — à traiter hors audit.
- `ink` 6.2.2 vs 8.0.0 sur le registre : idem.
- Performance démontrée : CLI-6 (JSON.stringify par rendu), GUI-5 (I/O
  synchrone), GUI-6 (pas de batching extension). Les autres optimisations
  (tokenizer worker, virtualisation) sont déjà en place.

## 10. Ordre de correction recommandé

1. **GUI-1** (régression patch 10, perte de batch) + **GUI-4** (test rouge) —
   même commit.
2. **CORE-1**, **GUI-2**, **CORE-2** — intégrité des tool calls.
3. **GUI-3**, **GUI-7**, **FETCH-1** — fiabilité provider.
4. **CLI-1**, **CLI-4**, **GUI-5** — affichage streaming, contexte, freeze.
5. **CLI-2** (+ parité GUI via CORE-3) — continuation structurelle.
6. **CLI-3/5/6/7**, **GUI-6** — UX terminal et backpressure.

## 11. Problèmes non vérifiés

- **CLI-2** : non reproduit avec le LLM d'entreprise réel (indisponible
  depuis cet environnement) ; validation : journaliser les réponses finales
  hors liste sur 20 tours réels.
- **GUI-5** : gel réel sous charge non mesuré ; validation : profiler
  l'extension host avec un workspace >5 000 fichiers.
- **GUI-6** : inondation postMessage non reproduite ; validation : stream de
  10k chunks avec tool args volumineux.
- Échecs core préexistants documentés (`doLoadConfig` mock MCP, timeout
  streaming) : inchangés, hors périmètre de ce patch-set.
## Mise à jour patch 11 (C1→C57) — corrections appliquées

Le patch `11-continue-audit-fixes-cli-ux.patch` (1 commit, empilement 39 commits
sur `refs/heads/main`) corrige les points du plan
`/tmp/opencode/PLAN-continue-patch11.md` :

- **Core / OpenAI-compatible** : `fromChatCompletionChunkAll` conserve
  `content` + `tool_calls` + `reasoning*` dans le même delta (C1, C2) ;
  `toChatBody`/`convertFromUnifiedHistoryWithSystemMessage` ne rejouent jamais
  le thinking comme contenu assistant (C51) ; en mode natif avec tools, les
  champs `reasoning_content`/`reasoning`/`reasoning_details` signés sont
  rejoués à l'identique selon le provider (C55).
- **Stream / résilience** : SSE `: ping` et lignes JSON corrompues ignorées
  sans tuer le flux (C3) ; `finish_reason=length/content_filter/aborted/...`
  traités comme incomplets (C8/C55) ; streaming texte CLI filtré du protocole
  ```tool (C7) ; reprise pensée/tools avec sortie texte partielle préservée,
  mode raisonnement jamais modifié automatiquement (C21/C51/C55).
- **Thinking / raisonnement** : `ReasoningMode = auto|off|low|medium|high`
  partagé ; `/think`, `/reasoning`, `/thinking`, `--thinking`,
  `CONTINUE_CLI_REASONING_MODE`, contrôle GUI toujours visible et persistant
  (C52/C56). Fallback `config.yaml` au niveau modèle/provider :
  `capabilities: [reasoning]`, `reasoningEffortOptions`, et
  `defaultCompletionOptions.reasoning/reasoningEffort/reasoningBudgetTokens`
  pour les serveurs qui ne publient pas leurs efforts (C57, documenté dans
  `continue-vsix-build.md`).
- **VS Code / GUI** : plus d'abort « Webview stream buffer limit exceeded » :
  flush anticipé + batching extension/GUI + test 2000 deltas thinking (C54/C15) ;
  recherche/glob déplacés dans un worker `node:worker_threads` avec timeout et
  AbortSignal, `nativeSearch` async, glob `{` non fermée sûr, regex risquée
  rejetée, plafonds taille/ligne (C14/C39/C53) ; défilement auto restauré
  dans les deux chemins de `VirtualizedHistory` (C44) ; suppression des blancs
  et cadres de commande vides (C16) ; mémoïsation `TipTapEditor`/`InputToolbar`
  corrigée (C38) ; diffs/diff rejections avec issue explicite et `streamId`
  correct (C32/C33/C34/C35/C36/C37) ; compaction : erreurs remontées et
  `loadSession` attendu (C42), images sécurisées réinitialisées (C43).
- **CLI** : politiques dynamiques plus restrictives (C19), gardes fichiers
  `.env`/hors-workspace (C20), sélection de session resynchronisée (C21),
  compaction sans tools + abort propagé (C22/C23), rejet « stop » du lot
  (C24), `AskQuestion` inactif en headless (C25), Bash sans réécriture de
  session par chunk + cleanup/groupe/abort (C26/C27), édition graphemes/emojis
  (C28), file de messages drainée/nettoyée (C29), contexte multimodal
  conservé (C30), `List`/`Search`/`Skills`/ordre et docs complètes des outils
  (C45/C46/C47/C48/C49/C50), `/cd` avec arbre de dossiers et rafraîchissement
  du workspace (C13), barre de statut outils + plein écran (C11/C12).
- **CI / docs** : workflow Windows applique 01→11 (C31) ; ce document et
  `continue-vsix-build.md` mis à jour (C18).

Validation finale (build/tests uniques Node 24.22.3) : voir la section
« Validation finale » de `continue-vsix-build.md` (mise à jour après le run).


## Correctif patch 12 — compilation core sans rebuild config-yaml

Après application du patch 11, `core` référençait directement
`model.reasoningEffortOptions` et `capabilities.includes("reasoning")` depuis
`@continuedev/config-yaml`. Sur une machine où `packages/config-yaml/dist`
n’avait pas été reconstruit, `tsc` échouait avec
`Property 'reasoningEffortOptions' does not exist on type 'ModelConfig'`.
`12-continue-core-build-fix.patch` utilise une vue typée rétro-compatible dans
`core/config/yaml/models.ts` : le core compile avec les anciens comme les
nouveaux types `config-yaml` (vérifié en simulant l’ancien `models.d.ts`).
