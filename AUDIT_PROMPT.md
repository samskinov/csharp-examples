# Full Audit Prompt — Continue Fork (CLI + VS Code GUI)

**Role:** You are a read-only auditor. Do NOT modify any code, do NOT add or remove dependencies, do NOT run installs that mutate `package.json`/lockfiles. You may run tests, typechecks, builds, and read anything. Deliver findings only.

**Context:**
- Repo under audit: `continue/` (fork of continuedev/continue). Baseline upstream commit: `5522c6f44`. Current HEAD: `de1fd9fc7`, with two distribution patches applied on top: `01-continue-improvements.patch` and `02-continue-cline-gui-agent-protocol.patch`.
- Components: `core/` (shared), `extensions/cli/` (TUI), `gui/` (webview React app), `extensions/vscode/` (VS Code extension host).
- **Hard constraint — text tool mode only:** the enterprise LLM does not support native tool calling. Everything must work with the text-based tool protocol (```tool blocks parsed from assistant prose). Never evaluate or require native `tools`/`tool_choice` paths; if a feature only works with native tools, flag it as a defect for this deployment.

## Audit checklist

### 1. Text agent protocol (all surfaces)
- [ ] Strict classification: in agent/plan mode with tools, a prose-only response is ALWAYS a protocol violation, never turn completion. Verify in `core/util/agentStreamRecovery.ts`, `extensions/cli/src/stream/streamChatResponse.ts`, `gui/src/redux/thunks/streamNormalInput.ts`.
- [ ] `attempt_completion` terminal tool exists in core, CLI and GUI; is always offered in agent/plan modes; ends the turn with its `result` as the assistant answer.
- [ ] In-turn recovery: announced-but-unexecuted text is kept in context, `[ERROR] You did not use a tool…` correction injected, max 2 recoveries (`MAX_PROTOCOL_RECOVERIES`), escalation on 2nd attempt.
- [ ] `continue` resumes an in-progress recovery without creating a new user message and without re-planning (GUI `pendingProtocolRecovery`, CLI equivalent).
- [ ] Anti-loop: repeated identical announcements detected (hash), identical tool calls warned at 3 and stopped at 5.
- [ ] Canonical text tool format is a single ```tool block with `{"name":...,"arguments":{...}}`; legacy `TOOL_NAME/BEGIN_ARG` only as parser fallback. Verify prompts in CLI, GUI and text-mode prompt builders all state the same format.
- [ ] No regression: arbitrary prose with no announcement keywords still recovers (test exists?).

### 2. CLI display — must match opencode level
- [ ] Side-by-side visual/behavioral comparison against the real opencode TUI: user message cards with left border, assistant text without bullets, 2-column tool gutter, 1-cell braille spinner, live thinking in transcript, collapsed `+ Thought` after finish (click / `Ctrl+T` to expand), inline tool cards, overlay scrollbar, PageUp/PageDown/Home/End/wheel/touchpad navigation, full-screen TUI.
- [ ] Verify each item in code and by running the CLI against a text-mode endpoint; note any gap vs opencode with file:line evidence.

### 3. VS Code GUI display — must match Cline level
- [ ] Last line always mounted during streaming; finished lines memoized (zero re-render/re-parse of completed messages during deltas); no flicker.
- [ ] Sticky user message + scroll-to-message on a virtualized list.
- [ ] Persistent per-id disclosure state (thinking, code blocks, tool groups, tool outputs) via `usePersistentDisclosure`.
- [ ] Thinking auto-expanded while streaming, collapsed at end, inner scrollbar hidden, max ~150px.
- [ ] Overlay scrollbars (VS Code style), `overflow-anchor: none`, TipTap composer scrollbar hidden.
- [ ] Streaming markdown rendered as plain text during stream, parsed once at the end.
- [ ] Main thread never blocked: verify workers/async for history JSON (`core/util/sessionJson.ts`), native search, repo map/tree-sitter, GlobalContext, `.continueignore`.

### 4. Dependencies — audit, no additions
- [ ] Inventory every dependency added by patches 01+02 across `core/`, `extensions/cli/`, `gui/`, `extensions/vscode/`, `packages/openai-adapters/`. Expected: **zero** new runtime deps and zero lockfile churn beyond what upstream already had.
- [ ] For each new import in patched code, confirm it resolves to an existing dependency (node_modules) — no new download needed. Flag anything that would require a new npm package, a compiled native module, or a WASM binary download, since the corporate proxy may block downloads. State explicitly whether the current dependency set is sufficient; if a feature seems to need a new dep, propose a solution using existing deps only.

### 5. VS Code chat history missing (user-reported)
- [ ] Reproduce: sessions live in `~/.continue/sessions/` (`sessions.json` + per-session JSON). On the audit machine `sessions.json` is `[]`. Determine why history disappeared: check `HistoryManager.list` filtering (`typeof session.session_id !== "string"` drops old-format entries), workspace-directory filtering, `cleanSlate`, migration code, and any patch that changed save/load.
- [ ] Check `history/list`, `history/load`, `history/save` handlers in `core/core.ts` and the GUI thunks in `gui/src/redux/thunks/session.ts`; verify a save actually persists after a turn in the VSIX build.
- [ ] Identify root cause with evidence and propose the minimal fix (audit only — do not implement).

### 6. Repository Map tool requires code indexing (user-reported)
- [ ] `view_repo_map` → `generateRepoMap` → `CodeSnippetsCodebaseIndex.getPathsAndSignatures` reads the SQLite `code_snippets` table, which is only populated by the codebase indexer. Confirm that with indexing disabled the tool returns empty/broken output.
- [ ] Audit whether the map can be generated without the embeddings index (e.g., tree-sitter signatures on demand from workspace files, no vector DB), and whether the text-mode tool flow works with indexing off. Propose the minimal approach using existing deps only (web-tree-sitter is already present).

### 7. Streaming resilience & parity
- [ ] 429/rate-limit retry with backoff, idle watchdog, mid-stream disconnect resume — CLI and GUI behave identically (single shared implementation in core preferred; note any divergence).
- [ ] `finish_reason` handling and synthetic tool_call IDs on fragments without `index`.
- [ ] OpenAI-compatible converter does not drop `tool_calls` when a chunk carries both `content` and `tool_calls`.

### 8. Build & test verification (run, do not fix)
- [ ] `tsc --noEmit` for core, CLI, GUI, VS Code.
- [ ] Test suites: CLI (expect ~1794 pass / 27 skip), GUI (~406), VS Code (~99), core vitest (~1711 pass + the 3 known pre-existing failures: `doLoadConfig` ×2, terminal streaming timeout), core Jest targeted `GlobalContext` + `openaiTypeConverters` (~49).
- [ ] Builds: core tsc, GUI vite, CLI esbuild, VS Code esbuild.
- [ ] `git am` chain check: base `5522c6f44` + `01` + `02` reproduces tree `483fd8acc626d5a4a88bc2708204657fb03fe59e` (= HEAD `de1fd9fc7`).
- [ ] Confirm no `package.json`/lockfile modifications beyond the documented ones.

## Output format
For every finding: severity (P0/P1/P2), component, file:line, current behavior, expected behavior, evidence (test output or code), minimal fix proposal using existing deps only. End with a summary table and an explicit verdict per checklist section: OK / GAP / BROKEN.
