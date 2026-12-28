> **Statut (2026-12-28)** : implémenté et validé dans `02-continue-parity-deps.patch` (01 inchangé). CLI 1801 / 27 ignorés, GUI 417, VS Code 99, core vitest 1719 + 3 échecs préexistants, Jest ciblés 49, builds/tsc OK. Arbre final `178f359dd6b7b21080479bb6f3e112c4a42ce99d`.

# Plan patch suivant — parité Cline/opencode + dépendances (proposition)

Base : `continue/` HEAD `539d2b52a` (arbre `db1273267`, contient déjà le patch `02-continue-audit-fixes.patch`).
Node de validation : **24.15.0** via `/tmp/opencode/node24.15/bin` uniquement (Node système inchangé).
Aucune réécriture TUI OpenTUI/Solid, aucun paquet natif/compilé/avec install script.

## Phase 0 — Audit dépendances avant modification
- Lister `npm outdated` dans `core`, `gui`, `extensions/cli`, `extensions/vscode`.
- Pour chaque paquet candidat : vérifier `npm view <p> scripts.install scripts.postinstall` (doit être vide) et absence de `optionalDependencies` par plateforme.
- Verrouiller le périmètre : mises à jour **pure JS** uniquement + 3-4 ajouts pure JS ciblés.

## Phase 1 — Dépendances
### Mises à jour existantes (purement JS, vérifiées)
- `dompurify` 3.0.6 → 3.5.2 (sécurité)
- `react-markdown` 9.0.1 → 10.1.0
- `react-redux` 8.0.5 → 9.3.3 (aligné RTK 2.11)
- `minisearch` 7.0.2 → 7.3.0
- `mermaid` 11.10.0 → tester 13.0.0 (latest) ; repli 11.16.1 (version Cline) si régression/bundle excessif, avec justification
- `diff` 8.0.2 → 10.0.1 (uniquement si l’API `diffLines` reste compatible et tests verts)
- Ne pas sauter de majeure sur React (rester 18, Cline y est) ni TipTap 2 → 3.

### Nouveaux paquets pure JS (aucun binaire, aucun install script)
- `remark-gfm` 4.0.1 — tables/listes de tâches/strikethrough dans le markdown GUI (parité Cline)
- `string-width` 7.x + `strip-ansi` 7.x — largeur réelle/ANSI du CLI
- `fuzzysort` (latest) — recherche floue CLI (find-in-session, mentions/slash)
- **Non retenu** : `react-virtuoso` (notre virtualiseur maison couvre déjà Cline, aucune valeur ajoutée), HeroUI/Radix/framer-motion (poids), `@opentui/core`/`@opentui/solid` (binaires par plateforme), tout paquet natif.

## Phase 2 — Parité GUI (Cline)
1. `CompletionCard` : carte verte « Completed » + copie / récap du résultat final après `attempt_completion` ou fin de tour.
2. `QuoteButton` + `QuotedMessagePreview` : citer un passage d’un message, prévisualisation au-dessus de l’input, insertion dans le message envoyé.
3. Aperçus images/médias : rendu des parties image de l’assistant + vignettes/lightbox (composants existants).
4. Mentions `@` supplémentaires : git commits et problèmes (via `ide.getProblems`, git root/commits), en plus des providers existants.
5. Lignes d’erreur typées : rate-limit / quota / auth / contexte / réseau, avec bouton Retry, intégrées au transcript (réutiliser `analyzeError`).
6. Résultats de recherche groupés : `SearchResultsDisplay` pour `grep_search` / `file_glob_search` (groupé par fichier + comptes, dépliable).
7. Badge working-dir dans le `TaskHeader` (dossier courant + alerte si hors workspace).
8. Contrôles compaction dans le `TaskHeader` (bouton « Compact conversation » + jauge contexte persistante).

## Phase 3 — Parité CLI (opencode)
1. Find-in-session : overlay de recherche (fuzzy via `fuzzysort`), navigation entre occurrences, scroll vers la ligne.
2. Navigation entre messages : raccourcis précédent/suivant message utilisateur (aligné opencode).
3. Config scroll : vitesse + accélération progressive (burst molette/touchpad).
4. Thèmes CLI : palettes sélectionnables via commande/env (socle Ink/SyntaxHighlighter existant, pas de nouvelle lib).
5. Todo-list : vérifier/étendre `ChecklistDisplay` pour le rendu des tâches (`todo_write` si présent).
6. `string-width`/`strip-ansi` dans `terminalCellWidth`/sanitization pour un rendu largeur/ANSI exact.

## Phase 4 — Architecture partagée
- Déplacer dans `core/` les derniers helpers dupliqués CLI/GUI (messages d’erreur/retry/diagnostics) et supprimer les variantes locales.
- Tests unitaires core pour ces helpers ; pas de refonte risquée de la boucle agent.

## Phase 5 — Validation finale (une passe, Node 24.15)
- `tsc --noEmit` core / CLI / GUI / VS Code.
- Tests CLI / GUI / VS Code / core vitest + Jest ciblés (mêmes règles : les 3 échecs core préexistants connus).
- Builds core / GUI / CLI / VS Code ; noter la taille des bundles.
- Vérifier absence de scripts d’installation dans les paquets ajoutés/mis à jour.
- Vérifier le diff `package.json`/lockfiles limité aux paquets listés.

## Phase 6 — Patchs
1. Commit des nouveaux changements sur `continue/` → nouveau HEAD (arbre `NEW`).
2. **01 inchangé** : `01-continue-improvements.patch` reste la base `5522c6f44` → `483fd8acc` (état déjà appliqué côté travail).
3. **02 unique incrémental** : `02-continue-parity-deps.patch` = `483fd8acc` (commit `de1fd9fc7`) → `NEW`, contenant à la fois :
   - les correctifs d'audit déjà dans l'actuel `02-continue-audit-fixes.patch` (`483fd8acc` → `db1273267`), non appliqués côté travail ;
   - tous les nouveaux changements A/B/C (parité Cline/opencode + dépendances).
   L'ancien `02-continue-audit-fixes.patch` est remplacé par ce nouveau 02 combiné.
4. Vérifier `git am` sur base propre `5522c6f44` : 01 (inchangé) → arbre `483fd8acc`, puis nouveau 02 → arbre `NEW`.
5. Mettre à jour `.github/workflows/windows-vsix.yml`, `continue-vsix-build.md`, `AUDIT_CONTINUE_REMAINING_ISSUES.md` ; commit + push `examples/`.
6. Installation côté travail (dépôt déjà à l'état 01 = `483fd8acc` / `de1fd9fc7`) : appliquer uniquement le nouveau `02-continue-parity-deps.patch`. Rien à refaire sur 01.
