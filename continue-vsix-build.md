# Installer / compiler Continue (VS Code + CLI) avec les patchs

Ce repo fournit **2 patchs** à appliquer sur `continuedev/continue` (v2.1.0 ou
main) qui suppriment les dépendances aux binaires natifs (SQLite natif,
ripgrep), rendent le build reproductible depuis le registry npm seul, corrigent
l’activation Windows, fiabilisent l’agent/streaming et modernisent l’affichage
du CLI (pensés pour les postes derrière un proxy d’entreprise).

## Les patchs (dans cet ordre)

| Ordre | Fichier | Contenu |
|---|---|---|
| 1 | `01-continue-improvements.patch` | **Patch consolidé unique (anciens 01→13 + audit fixes + parité Cline/opencode + deps pure JS)** : résilience stream/thinking/429, récupération agent, modes et tools texte, fallback SQLite WASM/recherche intégrée, activation VS Code/`system-ca`, performances/loops/GUI, plein écran TUI, maturité runtime/backpressure, correctifs audit, hôte VS Code async/workers, cache/async `GlobalContext`/`.continueignore`, affichage CLI façon opencode (cartes bordées, thinking `+ Thought`, tools, scrollbar, navigation), protocole texte strict avec `attempt_completion`, historique fiable, repo map sans index, diff `EditFile`, header tâche, CLI tail-first/grouping, et parité GUI/CLI (carte Completed, citations, aperçus images, mentions commit/problèmes/terminal, erreurs typées, recherche groupée, find-in-session, thèmes CLI, GFM, deps pure JS mises à jour) |
| 2 | `02-continue-thinking-markdown-fixes.patch` | **Patch incrémental correctif** à appliquer après le patch 01 : restaure le rendu Markdown de `StyledMarkdownPreview` en migrant de `react-remark` (incompatible `remark-gfm`) vers `react-markdown` 10 (résultat final et thinking à nouveau visibles, GFM fonctionnel), retire les masques dégradés qui cachaient le contenu du thinking, et corrige le thinking bloqué (fermeture possible pendant le stream, animation arrêtée dès que la réponse est terminée via abonnement au store + clôture des `reasoning.active` dans `setInactive`) |

⚠️ L’ancien empilement 01→13 a été fusionné dans le seul
`01-continue-improvements.patch` ; les fichiers 02→12 et 13 ne sont plus distribués.
Pour une **installation neuve** : appliquer 01 puis 02. Pour un dépôt qui a
**déjà l’état parité/deps appliqué** (arbre `178f359d`, HEAD `45c99b0a4`) :
appliquer seulement le nouveau 02 correctif.

⚠️ **Base exacte obligatoire** : les patchs sont générés sur l'état final de
`main` (commit `5522c6f` — « docs: remove Sign in link… »). **Ne pas utiliser le
tag `v2.1.0-vscode`** : il pointe quelques commits plus tôt et certains hunks ne
s'appliquent pas. Test décisif après checkout :

```cmd
git log -1
:: doit afficher : 5522c6f docs: remove Sign in link (login flow retired) (#13005)
```

### Correctifs du patch 07 (vérifiés)

- **Aucune incohérence de mode** : en mode texte, la requête ne contient ni
  `tools`, ni `assistant.tool_calls`, ni `role:"tool"`; les résultats partent
  en messages `user` avec `<tool_result>`. Les rappels d’erreur utilisent la
  syntaxe du mode courant (`TOOL_NAME/BEGIN_ARG` en texte GUI, JSON en CLI,
  arguments JSON en natif) au lieu d’imposer un format contradictoire.
- **Sélection d’outils explicite dans les prompts** : Read/ReadRange/
  ReadManyFiles, Search/Glob/List, ApplyPatch/Edit/MultiEdit/Write,
  Bash/ChangeDirectory, AskQuestion et les tools de symboles sont décrits avec
  leur usage respectif ; les prompts plan mode ne proposent plus d’outil
  d’écriture.
- **Recherche réparée** : `Search` reste déclaré même sans ripgrep (fallback
  `grep`/`findstr`), le fallback est insensible à la casse par défaut, gère les
  fichiers ciblés et les contextes, et les lignes longues sont tronquées au
  lieu de faire croire à zéro résultat. Les motifs invalides renvoient une
  erreur explicite (`fixedStrings` pour du texte littéral).
- **Boucles d’agent** : la limite passe de 25 à **100 tours** (configurable,
  `0` désactive côté GUI), et le garde-fou « même appel répété » ne bloque plus
  un fichier relu après une édition : seuls 5 appels identiques **consécutifs**
  arrêtent la boucle.
- **Écritures sûres** : les appels read-only peuvent tourner en parallèle ;
  dès qu’un lot contient une écriture/édition, tous les appels du lot
  s’exécutent dans l’ordre du modèle.
- **MCP** : attente bornée une seule fois par initialisation (pas 8 s ajoutées
  à chaque requête), rejet des promesses géré, noms `serveur_outil` et
  readiness corrigés.
- **GUI** : virtualisation sans dépendance (>100 messages), scroll ancré,
  `content-visibility` conservé pour les petites sessions, et plus de
  débordement horizontal avec un texte sans espaces/un long message (le bouton
  d’envoi et les boutons accepter/refuser restent visibles). Vérifié en Chrome
  headless : `main.scrollWidth == main.clientWidth`, bouton Envoyer dans la
  fenêtre.
- **CLI** : `/cd` met à jour le cwd, l’index et les hooks, puis le system
  message suivant affiche le nouveau répertoire et le nouveau git status.

## 1. Clone + patchs

```cmd
git clone https://github.com/continuedev/continue continue
cd continue
git checkout main

:: télécharger les 2 patchs depuis ce repo (navigateur OK) :
::   raw.githubusercontent.com/samskinov/csharp-examples/main/<fichier>.patch
git am 01-continue-improvements.patch
git am 02-continue-thinking-markdown-fixes.patch
:: (secours si git am échoue : git apply -3 <fichier>)
```

Si l’ancien état 01→13+protocole strict est déjà appliqué sur le dépôt (arbre
`483fd8ac`, HEAD `de1fd9fc7`), ne relancez pas le patch 01 consolidé : appliquez
uniquement :

```cmd
git am 02-continue-thinking-markdown-fixes.patch
```

Si un état plus ancien est appliqué (arbre `22e25ab` / `712906ab2` ou
`0e8eee737`), repartez de la base propre et appliquez le patch 01 consolidé puis
le nouveau patch 02 :

```cmd
git reset --hard 5522c6f44
git am 01-continue-improvements.patch
git am 02-continue-thinking-markdown-fixes.patch
```

Si un `git am` a été interrompu auparavant, purger l'état résiduel :
```cmd
git am --abort 2>nul
rmdir /s /q .git\rebase-apply 2>nul
git reset --hard refs/remotes/origin/main
```

## 2. Installs + builds (registry npm uniquement)

⚠️ `scripts\build-packages.js` ne construit **que** `packages\*` — il ne touche
ni `core`, ni `gui`, ni les extensions. Après un `git clean -xfd` (qui supprime
tous les `node_modules`), `core` doit donc être **réinstallé et recompilé
explicitement**. Sans ça, le `tsc` de `gui` échoue avec des dizaines de
« Cannot find module ... » qui pointent vers `..\core\...` : gui résout les
types de `core` via `core\index.d.ts`, qui a besoin des dépendances de core.

```cmd
:: 1) packages internes (config-types, terminal-security, fetch, ...)
node .\scripts\build-packages.js

:: 2) core — OBLIGATOIRE avant gui
::    --include=dev force les devDependencies (shiki, typescript, ...)
::    --ignore-scripts évite les téléchargements hors registry npm
::    (sharp/libvips et Chrome de puppeteer, inutiles au build) :
cd core && npm ci --include=dev --ignore-scripts --no-audit --no-fund && npm run build && cd ..

:: 3) gui et extensions : installation sans lifecycle scripts
::    --ignore-scripts conserve une installation strictement registry npm
::    même si le poste bloque les téléchargements de binaires hors npm.
cd gui && npm ci --ignore-scripts --no-audit --no-fund && cd ..
cd extensions\vscode && npm ci --ignore-scripts --no-audit --no-fund && cd ..\..
cd extensions\cli && npm ci --ignore-scripts --no-audit --no-fund && cd ..\..
```

`npm ci` installe **exactement** les `package-lock.json` du patch et repart d'un
`node_modules` propre. Pour ajouter ou modifier une dépendance, faites un
`npm install` une fois (pour mettre à jour le lock), puis revenez à `npm ci`.

⚠️ En CMD, `&` **continue après un échec** ; `&&` s'arrête au premier échec.
Chaque ligne ci-dessus est une étape : si elle renvoie un code ≠ 0
(`echo %ERRORLEVEL%`), corrigez-la avant de passer à la suivante.

Aucun module natif à compiler pour le build : sqlite3 est remplacé par
`node-sqlite3-wasm` (WASM depuis le registry), la recherche par une
implémentation intégrée. Le provider `@database` (déprécié) est désactivé : il
tirait `dbinfoz`, donc `sqlite3` et son binding natif.

### Si `npm ci` a déjà été exécuté correctement

Après l'application du patch 06 ou de toute autre modification source, il n'est
pas nécessaire de refaire `npm ci` si les fichiers `package.json`,
`package-lock.json` et l'arbre `node_modules` n'ont pas changé.

Les dépendances déjà installées restent utilisables. Reconstruire seulement les
couches dont le code source a été modifié:

```cmd
:: Depuis la racine continue\
cd core
npm run build
cd ..

cd gui
npm run build
cd ..

cd extensions\cli
npm run build
cd ..\..

cd extensions\vscode
set SKIP_INSTALLS=true
npm run prepackage -- --target win32-x64
npm run package -- --target win32-x64
```

Avec le VS Code GUI patché, `gui` doit être construit avant
`extensions\vscode`, sinon le VSIX peut embarquer une ancienne version du GUI.

⚠️ **Cas du patch parité/deps (désormais intégré dans `01`)** : il modifie
`package.json`/`package-lock.json` de `core`, `gui` et `extensions/cli` (pas
`extensions/vscode`). Il faut donc refaire `npm ci` dans ces **3 paquets**
(`core` avec `--include=dev`, puis `gui`, puis `extensions/cli`) et reconstruire
`core` → `gui` → `cli` → `extensions/vscode` (prepackage/package). Le
`node_modules` de `extensions/vscode` peut être conservé, mais son bundle et le
VSIX doivent être reconstruits car ils embarquent `core` et `gui`.

⚠️ **Cas du patch correctif 02 (`02-continue-thinking-markdown-fixes.patch`)** :
seul `gui/package.json` et `gui/package-lock.json` changent (simple retrait de
`react-remark`, remplacé par `react-markdown` 10 déjà installé par le patch
précédent — aucune nouvelle dépendance). Sur un dépôt déjà à l’état parité/deps
avec `node_modules` à jour, **`npm ci` n’est pas nécessaire** : un simple
`npm run build` dans `gui` suffit (l’ancien dossier `node_modules/react-remark`
restant est inoffensif ; faire `npm ci` uniquement pour une arborescence
strictement conforme au lockfile). Puis recompiler l’extension VS Code :

```cmd
cd gui
npm run build
cd ..\extensions\vscode
set SKIP_INSTALLS=true
npm run prepackage -- --target win32-x64
npm run package -- --target win32-x64
```

Relancer `npm ci` uniquement dans ces cas:

```text
- package.json ou package-lock.json ont été modifiés;
- node_modules est incomplet ou une erreur Cannot find module apparaît;
- l'installation précédente a été interrompue;
- core/gui/cli/vscode doivent repartir d'une arborescence propre.
```

### Réinstallation propre (node_modules incomplet)

Symptômes : `Cannot find module 'shiki'`, `'safer-buffer'`, `'symbol-tree'`, ...
alors que le dossier semble présent dans `node_modules`. `npm install` est
incrémental et peut laisser un arbre partiel après une installation
interrompue ; `npm ci` repart de zéro et échoue franchement si un paquet ne peut
pas être téléchargé.

```cmd
:: (si les packages internes ne sont pas construits :)
node .\scripts\build-packages.js

cd core
rmdir /s /q node_modules
npm ci --include=dev --ignore-scripts --no-audit --no-fund
echo CORE_INSTALL=%ERRORLEVEL%
npm run build

cd ..\gui
rmdir /s /q node_modules
npm ci --ignore-scripts --no-audit --no-fund
npm run build

cd ..\extensions\vscode
rmdir /s /q node_modules
npm ci --ignore-scripts --no-audit --no-fund
echo VSCODE_INSTALL=%ERRORLEVEL%
npm run prepackage -- --target win32-x64
npm run package -- --target win32-x64
```

Vérification rapide côté core :

```cmd
cd core
node -p "require.resolve('shiki/package.json')"
node -p "require.resolve('safer-buffer/package.json')"
node -p "require.resolve('symbol-tree/package.json')"
```

Si `npm ci` échoue avec `EINTEGRITY` : `npm cache verify`, puis si besoin
`npm cache clean --force`, et relancer. Si l'échec est un 407/403 sur un
tarball, c'est ce paquet qu'il faut autoriser sur le proxy.

## 3. Build de l'extension VS Code (VSIX)

```cmd
cd gui && npm run build && cd ..
::   tsc + vite -> gui\dist

cd extensions\vscode
:: dépendances déjà installées par npm ci : évite un npm install réseau
set SKIP_INSTALLS=true
npm run prepackage -- --target win32-x64
npm run package -- --target win32-x64
cd ..\..
::   -> extensions\vscode\build\continue-<version>.vsix

:: installation :
code --install-extension extensions\vscode\build\continue-<version>.vsix
```

Le VSIX embarque `config-yaml-schema.json` et les schémas : **aucune
compilation supplémentaire de la config n'est nécessaire**. Si VS Code affiche
`Unable to write to User Settings because yaml.schemas is not a registered
configuration`, c'est seulement l'extension YAML (redhat.vscode-yaml) qui n'est
pas installée ; Continue continue de s'activer normalement.

### Voir l'erreur d'activation (Windows)

Le bouton « View Logs » de l'ancien VSIX ne faisait rien : il appelait
`continue.viewLogs`, une commande enregistrée seulement après une activation
réussie. Avec le patch #5 :

1. Le message d'erreur affiche maintenant le texte réel.
2. Un canal **Continue Activation** contient la stack complète.
3. Le fichier `%USERPROFILE%\.continue\logs\activation-error.log` est écrit.

Pour voir l'erreur dans VS Code, quelle que soit la version :

```text
Ctrl+Shift+P → Developer: Show Logs... → Extension Host
```

ou :

```text
Help → Toggle Developer Tools → Console (chercher "Continue")
```

ou : `Ctrl+Shift+P` → `Developer: Open Extension Logs Folder`, puis ouvrir
`exthost.log` / `window1\exthost\exthost.log` et chercher `Continue`.
Le log « Continue » de la barre latérale n'est pas le log d'activation.

Un VSIX Windows x64 déjà compilé avec ces correctifs est disponible ici :
`github.com/samskinov/csharp-examples/releases/tag/continue-vscode-1.3.40-win32`.

## 4. Build du CLI (`cn`)

```cmd
cd extensions\cli
npm run build                      :: -> dist\cn.js (bundle autonome)

node dist\cn.js --help             :: vérif : flags --mode / --tool-mode
node dist\cn.js --mode chat
node dist\cn.js --mode plan --tool-mode text
npm link                           :: (optionnel) commande `cn` globale
```

Modes de permission (qui décident quels tools sont proposés/exécutés) :

| Mode | Comportement |
|---|---|
| `normal` (défaut) | agent, demande confirmation avant les tools/actions |
| `plan` | lecture seule (`--readonly`), aucune modification |
| `auto` | tous les tools autorisés sans confirmation (`--auto`) |
| `chat` | conversation simple, **aucun tool natif déclaré** |

Bascule en session avec **Shift+Tab**, ou au lancement avec `--mode <mode>`.
`--tool-mode native|text` est indépendant : `native` utilise le paramètre
`tools` d'OpenAI, `text` décrit les tools dans le system message et lit les
appels dans la réponse (utile quand le function calling du serveur est
instable). En session, `/tool-mode` (visible dans la liste `/`) bascule entre
les deux ; en mode `chat`, aucun tool n'est envoyé, même avec `native`.

En headless (`-p`), il n'y a pas de confirmation interactive : les tools en
politique `ask` ne sont pas proposés. Utiliser `--allow Read` (etc.) pour en
autoriser un précis, ou `--auto`.

### OpenAI-compatible : mode texte obligatoire

Si le proxy refuse toute requête contenant `tools`, utiliser le protocole
texte (c'est le défaut du CLI) :

```cmd
node dist\cn.js --tool-mode text ...
```

Le CLI n'envoie alors **ni `tools`, ni `tool_calls` dans l'historique, ni
messages `role: tool`** : les appels sont dans des blocs Markdown et les
résultats sont renvoyés dans des blocs `tool_result` en rôle `user`.

Côté extension VS Code, le mode texte est sélectionné automatiquement pour
`ollama` et pour les endpoints OpenAI personnalisés (`apiBase` ou
`onPremProxyUrl`). Pour forcer globalement :

```yaml
experimental:
  onlyUseSystemMessageTools: true
```

Le modèle reçoit alors les définitions et exemples de tools dans le system
message, avec les paramètres requis et un exemple concret par outil. Si un
appel est invalide, Continue renvoie le schéma et un exemple corrigé au lieu
d'exécuter l'appel ; le modèle doit corriger ses arguments au lieu de répéter
la même erreur.

`ApplyPatch` est l'outil d'édition privilégié pour les fichiers existants ;
`AskQuestion` est l'outil à utiliser pour toute clarification ; `ChangeDirectory`
change réellement le répertoire de travail persistant (un `cd` dans Bash ne
dure qu'une commande).

### Déclarer le raisonnement / thinking effort dans `config.yaml`

Certains serveurs OpenAI-compatibles (proxy d'entreprise, vLLM, llama.cpp, LM
Studio, endpoint custom) ne renvoient pas les capacités de raisonnement ou la
liste des `reasoning_effort` acceptés. Le CLI et l'interface VS Code ne
dépendent plus de cette métadonnée pour afficher le contrôle du mode
raisonnement, et vous pouvez déclarer le contrat au niveau du modèle/provider
dans `config.yaml` :

```yaml
models:
  - name: Modele interne (raisonnement)
    provider: openai
    apiBase: https://llm.interne.local/v1
    model: mon-modele
    capabilities:
      - tool_use
      - reasoning          # active le raisonnement même sans autodétection
    # Liste des efforts réellement acceptés par le serveur (fallback si le
    # serveur ne publie pas ses capacités). Le cycle CLI/GUI s'y limite :
    # auto est toujours ajouté ; none => off, minimal/low => low,
    # medium => medium, high/max => high.
    reasoningEffortOptions:
      - none
      - low
      - medium
      - high
    roles:
      - chat
      - edit
    defaultCompletionOptions:
      reasoning: true            # demande explicitement le thinking
      reasoningEffort: medium    # effort par défaut (auto = ne rien forcer)
      reasoningBudgetTokens: 4096 # budget pour Anthropic/Bedrock/Cohere/Ollama
      maxTokens: 64000           # marge suffisante : reasoning + réponse
```

- **Sans `reasoningEffortOptions`**, le contrôle propose le cycle par défaut
  `auto → off → low → medium → high`. Avec la liste ci-dessus, il se limite aux
  modes déclarés (plus `auto`) et `/think` refuse un mode non supporté.
- **`capabilities: [reasoning]`** force `modelSupportsReasoning` à vrai pour un
  endpoint custom que Continue ne reconnaît pas.
- **`defaultCompletionOptions.reasoning` / `reasoningEffort` /
  `reasoningBudgetTokens`** configurent la requête provider : `reasoning: false`
  désactive, `reasoningEffort` est envoyé explicitement (`reasoning_effort`)
  quand vous choisissez un mode autre que `auto`, et le budget sert aux
  providers à budget (Anthropic, Bedrock, Cohere, Ollama, etc.).
- **Contrôles utilisateur** : en CLI, `/think [auto|off|low|medium|high]` (ou
  `/reasoning`), `/thinking [on|off]` pour afficher/masquer les blocs de
  raisonnement, et la variable `CONTINUE_CLI_REASONING_MODE=high` au démarrage.
  Dans VS Code, l'ampoule de la barre d'outils cycle les modes disponibles et
  est mémorisée par modèle. Le mode choisi n'est **jamais** dégradé
  automatiquement par les retries ou « continue » : si le raisonnement a été
  interrompu, un message actionnable propose de changer de mode via `/think`
  ou le contrôle GUI.
- **Mode texte** : la requête ne contient alors ni `tools` ni champ
  `reasoning_content` (les endpoints stricts ne les acceptent pas) ; le champ
  `reasoningEffort` n'est envoyé que lorsque vous avez quitté `auto`.

## 5. Notes

- **MCP jaune / tools MCP invisibles au premier message** : le handshake MCP
  est asynchrone. Continue attend maintenant jusqu'à 8 s avant la première
  requête et recharge la config quand les tools arrivent. Si le serveur reste
  jaune, le problème est côté serveur MCP (commande, proxy, npx) : le stderr
  est dans l'erreur du panneau MCP et dans le log Extension Host.
- **Freeze VS Code pendant « generating »** : la webview ne rend plus tout
  l'historique à chaque token. Les messages hors écran utilisent
  `content-visibility`, seuls les 80 derniers sont montés par défaut (bouton
  « Show earlier messages »), et un stream silencieux est maintenant retenté
  au bout de 60 s avec un message visible au lieu de laisser « generating »
  indéfiniment.
- **`/cd` dans le CLI** : le répertoire change réellement (`process.chdir`),
  et la session, l'index de fichiers et les hooks sont mis à jour. Le tool
  `ChangeDirectory` fait la même chose pour le modèle ; un `cd` dans Bash ne
  dure qu'une commande.

- **« Tool ... not found » avec un nom terminé par `</arg_value>`** : certains
  serveurs OpenAI-compatibles (GLM via litellm/Ollama) laissent fuiter la
  syntaxe XML native du modèle dans `tool_calls`. Le patch #4 nettoie le nom
  (`Read</arg_value>` → `Read`), enlève le tag après le JSON, parse les paires
  `<arg_key>/<arg_value>` et corrige les alias d'arguments courants
  (`file_path` → `filepath`). Côté VS Code, le même nettoyage est appliqué au
  streaming, à l'historique et aux tools client.
- **`400 litellm.BadRequestError: ... system message must be at the beginning`**
  : le patch #4 supprime les system messages ajoutés en cours d'historique
  (erreurs, annulation de tool, compaction) et n'envoie qu'un seul system
  message, en première position. Vérifié contre un proxy strict et Ollama.
- **« Could not locate the bindings file » / `node_sqlite3.node` à l'ouverture
  de VS Code** : ce correctif historique (ex-patch #3) est désormais inclus
  dans le patch consolidé `01-continue-improvements.patch` (retrait de
  `dbinfoz`/`sqlite3`, `node-sqlite3-wasm`, recherche intégrée). Sur un dépôt
  neuf, appliquez 01 puis 13 ; sur un dépôt déjà à `0e8eee737`, appliquez 13.

- **Node 24** validé de bout en bout (v24.22.3) : `engines` >= 20.20.1 ✓.
- Le **tag nommé `main`** du repo rend `main..branche` ambigu : utiliser
  `refs/heads/main..` dans les comparaisons git.
- **« Cannot find module 'lru-cache' / 'web-tree-sitter' / ... »** dans le build
  de `gui`, avec des chemins `..\core\...` : les dépendances de `core` ne sont
  pas installées. Refaire l'étape 2 (`cd core && npm install ...`). C'est le
  symptôme typique d'un `git clean -xfd` suivi de `build-packages.js` seul.
- **« Cannot find module 'shiki' »** dans `core` : `shiki` est une
  devDependency de core, importée par `core/codeRenderer/CodeRenderer.ts` et
  `core/nextEdit/diff/diff.ts` — tsc les compile même s'ils ne sont pas
  utilisés au runtime. Si elle manque, l'install de core n'a pas abouti ou les
  devDependencies ont été omises (`NODE_ENV=production`, `--omit=dev`).
  Relancer `npm ci --include=dev --ignore-scripts` puis vérifier
  `dir node_modules\shiki`. Si elle reste absente, forcer :
  `npm install shiki@3.23.0 --save-dev --ignore-scripts --no-audit --no-fund`
  puis vérifier `node -p "require('./node_modules/shiki/package.json').version"`.
  Si cette install échoue, la vraie cause est dans son log (chemin de clone
  trop long sous Windows, tarball bloqué par le proxy, disque plein) — shiki
  n'est que le premier module manquant.
- Le `--ignore-scripts` de l'étape 2 évite deux téléchargements hors registry
  npm faits par des dépendances de `core` : le libvips de `sharp` (GitHub) et
  le Chrome de `puppeteer` (Google). Ils ne servent pas au build : le code
  Transformers.js vendoré n'importe pas `sharp`, et l'indexation de docs avec
  puppeteer est optionnelle.
- L'esbuild embarqué du VSIX vient du **bucket S3 AWS**
  (`continue-server-binaries.s3.us-west-1.amazonaws.com`) — souvent autorisé
  par les proxies corporate. Si bloqué : le VSIX fonctionne, seule la
  compilation de `config.ts` custom à l'exécution est absente.
- Télémétrie : **strictement opt-in** (`CONTINUE_CLI_ENABLE_TELEMETRY=1` +
  endpoint OTel) — rien ne part par défaut.

## Validation finale patch 02 (correctifs thinking + rendu Markdown)

Validation Node **24.15.0** (`/tmp/opencode/node24.15/bin` en PATH local uniquement, Node système inchangé) sur `continue/` après les changements :

- `git am` vérifié sur base propre `5522c6f44` : `01-continue-improvements.patch`
  (consolidé : anciens 01→13 + audit fixes + parité/deps, arbre
  `178f359dd6b7b21080479bb6f3e112c4a42ce99d`) puis
  `02-continue-thinking-markdown-fixes.patch` (arbre final
  `15e94ca06b21f5b2c679e3faa96e10ddae7d1cfd`) ;
- `tsc --noEmit` core, CLI, GUI et VS Code : OK ;
- tests CLI complets : **1801 passés**, 27 ignorés (179 fichiers) ;
- tests GUI complets : **419 passés** (46 fichiers) ;
- tests VS Code complets : **99 passés** (9 fichiers) ;
- tests core `vitest` complets : **1719 passés**, 16 ignorés, 1 todo + les **3 échecs préexistants** connus (`doLoadConfig` ×2, timeout terminal streaming) ;
- tests core Jest ciblés `GlobalContext` + `openaiTypeConverters` : **49 passés** ;
- builds core, GUI (`vite build`), CLI (`esbuild`, bundle 9.38 MB), extension VS Code (`esbuild`) : OK ;
- dépendances : retrait de `react-remark` (incompatible `remark-gfm`), `StyledMarkdownPreview` migré sur `react-markdown` 10 ; aucun paquet natif ni script d’installation.

## 6. Node 24

Node 24.15.0 est le runtime de validation recommandé pour l'empilement 01→02:

```cmd
node --version
:: v24.15.0
npm --version
```

Toutes les étapes de build doivent utiliser le même Node 24.15.0 pour core, gui,
CLI et VSIX. Aucun binding natif SQLite/ripgrep n'est requis:

- SQLite utilise `node-sqlite3-wasm`;
- les recherches intégrées n'utilisent pas un binaire ripgrep obligatoire;
- LanceDB VSIX Windows est limité à win32-x64;
- les scripts `--ignore-scripts` évitent les téléchargements Sharp/Puppeteer
  sans bloquer le build.

Validation finale du patch 11 sur l’empilement 01→11 (39 commits) avec Node
24.22.3 :

- `git am` du patch 11 sur le commit du patch 10 : OK, arbre propre ;
- `tsc --noEmit` : core, CLI, GUI et VS Code OK ;
- builds : `packages/config-yaml`, `packages/fetch`, core, CLI (`esbuild`),
  GUI (`vite build`), extension VS Code (`esbuild`) OK ;
- tests CLI complets : **1764 passés**, 27 ignorés ;
- tests GUI complets : **399 passés** ;
- tests VS Code complets : **99 passés** (dont `nativeSearch.vitest.ts` et
  `webviewProtocol.vitest.ts` avec rafale de 2 000 deltas thinking) ;
- tests `packages/fetch` : **97 passés** (keepalive SSE et JSON corrompu) ;
- tests `packages/terminal-security` : **241 passés** ;
- tests core `vitest` complets : **1699 passés**, 16 ignorés, 1 todo ;
  les **3 échecs préexistants** restent inchangés (`doLoadConfig.vitest.ts`
  ×2 et `runTerminalCommand.timeout.vitest.ts` ×1) ;
- tests core Jest ciblés `openaiTypeConverters.test.ts` : **29 passés** (dont
  `fromChatCompletionChunkAll` raisonnement/contenu/tool_calls) ;
- aucun changement de `package.json`/lockfile de dépendances ;
- fallback `config.yaml` raisonnement/efforts documenté ci-dessus
  (`capabilities: [reasoning]`, `reasoningEffortOptions`,
  `defaultCompletionOptions.reasoning/reasoningEffort/reasoningBudgetTokens`).

Validation du patch 12 (correctif build core) avec Node 24.22.3 :

- reproduction du type `reasoningEffortOptions` absent du dist `config-yaml` :
  typecheck `core` (`tsc --noEmit`) OK avec types `config-yaml` anciens
  simulés, puis `npm run build` core OK après restauration/rebuild ;
- `tsc --noEmit` CLI OK après correctif ;
- `git am` du patch 12 sur le commit du patch 11 : OK.

Validation finale des patchs 01→10 sur un clone neuf, base `5522c6f`, avec
Node **24.15.0** et npm 11 :

- `git am` des 10 patchs : OK, **38 commits**, arbre propre ;
- `npm ci --ignore-scripts` : OK pour core, GUI, CLI et VS Code ;
- aucun `sqlite3`, `dbinfoz` ou `@vscode/ripgrep` dans les locks ;
- build packages internes, core, GUI et CLI : OK ;
- tests CLI complets : **1758 passés**, 27 ignorés ;
- tests GUI complets : **397 passés** ;
- tests VS Code complets : **93 passés** ;
- tests core ciblés du protocole tools : **79 passés** ;
- typecheck core/GUI/CLI/VS Code : OK ;
- VSIX `continue-win32-x64-1.3.40.vsix` : construit avec succès ;
- le packaging appelle le binaire local `node_modules/@vscode/vsce/vsce`,
  sans `npx` ni résolution réseau supplémentaire.

Validation finale des patchs 07+08 sur un worktree propre (les 8 patchs réappliqués,
29 commits, `git status` vide) avec Node 24.22.3 :

- `git am` des 8 patchs : OK, **29 commits** ;
- build packages + core + CLI + GUI : OK ;
- tests CLI complets : **1737 passés**, 29 ignorés ;
- tests core ciblés (tools, messages, MCP, grep) : **147 passés**, 2 ignorés ;
- tests MCP CLI : **20 passés** ;
- tests GUI (chat, tools, virtualisation, mode de déclaration) : **50 passés** ;
- `tsc` core/CLI/GUI : OK ;
- contrôle Chrome headless du composer : aucun débordement horizontal, bouton
  Envoyer visible ;
- contrôle Windows via GitHub Actions (`windows-latest`) : **run réussi**
  (45387486547), application des 8 patchs, build du VSIX, chargement des
  bindings natifs Windows (LanceDB, onnxruntime, certificats système),
  installation et lancement de VS Code, activation réelle de
  `Continue.continue`, absence de `activation-error.log` ;
- aucune modification de `package.json`/`package-lock.json`.

Validation du patch 09 sur l’empilement 01→09 (30 commits) avec Node 24.22.3 :

- `git am` du patch 09 sur le commit du patch 08 : OK, arbre propre ;
- outils web supprimés de core, CLI, GUI, permissions et docs ; `search_web`,
  `fetch_url_content`, `@web`, `@url`, Google et HTTP ne sont plus exposés ;
- terminal-security : **241 tests passés**, dont le blocage de `curl`, `wget`,
  `nc`, `ssh`, `scp`, `rsync`, `Invoke-WebRequest`, `Invoke-RestMethod`,
  `Start-BitsTransfer` et `Test-NetConnection` ; `git fetch`, `git pull` et
  `npm install` restent autorisés ;
- tests CLI complets : **1736 passés**, 27 ignorés (dont les nouveaux tests
  plein écran, scroll interne et chatbox épinglée en bas) ;
- tests core complets : **1695 passés**, 16 ignorés ; les 3 échecs restants
  (`doLoadConfig` mock MCP et timeout streaming) sont préexistants sur le
  commit du patch 08 ;
- tests GUI complets : **381 passés** ;
- builds `packages/terminal-security`, core, CLI et esbuild VS Code : OK ;
- `tsc` core/CLI/GUI : OK ; aucun changement de `package.json`/lockfile ;
- CI Windows (`windows-latest`, run **45440621810**) : succès, patch 09
  appliqué, VSIX Windows construit et installé, activation de
  `Continue.continue` vérifiée sans `activation-error.log` ; l’asset de release
  `continue-win32-x64-1.3.40.vsix` (70 255 980 octets) a été remplacé par ce
  build et ne contient plus `search_web`/`fetch_url_content`.

