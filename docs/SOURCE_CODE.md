# Source Code Documentation

## Architecture Overview

The vscode-keep-sorted extension provides intelligent code sorting and linting for VS Code, powered
by Google's [Keep Sorted](https://github.com/google/keep-sorted) binary formatter. It detects
keep-sorted blocks in any file type and provides real-time diagnostics, quick fixes, and code
actions to maintain sorted content.

```
┌─────────────────────────────────────────────────────────┐
│             VS Code Extension Host                      │
├─────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────┐   │
│  │  extension.ts (Activation & Core Lifecycle)     │   │
│  └──────────────────────────────────────────────────┘   │
│     │                                                     │
│     ├─> commands.ts (Command Handlers)                 │
│     ├─> actions.ts (Code Actions)                      │
│     ├─> completion.ts (Autocomplete)                   │
│     ├─> hover.ts (Option Hover Documentation)          │
│     ├─> configuration.ts (Settings Management)         │
│     ├─> scheduler.ts (Debounced Linting)               │
│     └─> workspace.ts (Editor Operations)               │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  keepsorted.ts (Binary Interface)                │   │
│  │  ├─> Spawn keep-sorted binary                    │   │
│  │  ├─> Lint & fix documents                        │   │
│  │  └─> Parse options                               │   │
│  └──────────────────────────────────────────────────┘   │
│     │                                                     │
│     └─> keepsortedopt.ts (Option Parsing)              │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  instrumentation.ts (Logging & Diagnostics)      │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
│  Keep-Sorted Binary (native, platform-specific)        │
└─────────────────────────────────────────────────────────┘
```

---

## File Structure

### Repository Layout

```
.husky/          — Git hooks enabled by husky on npm install; pre-commit runs npm run check,
                   commit-msg runs commitlint
bin/             — Bundled keep-sorted binaries and checksums
docs/            — Architecture (this file), AI development guidelines, and the user guides the
                   README links to (advanced usage, CI, language-specific sorters); docs/ai/
                   holds the user-facing agent docs that ship in the VSIX
images/          — Extension icon (logo.png, from logo.svg) and README media
scripts/         — Development, binary build, release, and label sync scripts (own tsconfig.json)
src/             — Extension source and tests (own tsconfig.json); src/ai/ holds the AI agent
                   features
test-workspace/  — Fixture workspace for tests and npm run dev
tsconfig.json    — Build entry point referencing src/ and scripts/
tsconfig.base.json — Compiler options shared by both projects
```

Prettier settings live under the `prettier` key in `package.json`. Root-level `AGENTS.md` and
`CLAUDE.md` stay at the root because agent tools discover them there.

### Manual Extension Development Host

[scripts/dev.ts](../scripts/dev.ts) launches a stable VS Code, cached outside the repository so its
built-in themes are not treated as the extension's own, with the locally compiled extension and test
workspace, without an extension-test entry point. `npm run dev` compiles first; the launcher
verifies build output and removes `ELECTRON_RUN_AS_NODE` from the child environment. Separate
profile/extension directories isolate it from the normal editor.
[scripts/test/dev.test.ts](../scripts/test/dev.test.ts) tests launch arguments and failure handling
without opening an editor or downloading VS Code. `dev.ts` also provides `check` (cross-file
consistency, run by the pre-commit hook and CI) and `setup` (fresh-clone setup); see
[scripts/README.md](../scripts/README.md#devts).

### Bundled Binary Generation

[scripts/create-binaries.ts](../scripts/create-binaries.ts) cross-compiles upstream keep-sorted
v0.10.0 using explicit `GOOS`, `GOARCH`, and `CGO_ENABLED=0` environment values. Both the source and
compiled JavaScript entry points resolve outputs to the repository's `bin/` directory. It also
writes `bin/keep-sorted.version.json`, which records the upstream release, its commit and its source
URL, so the committed binaries name the Google keep-sorted version they were built from. Each binary
is assigned mode `0755`, including the Windows executable, before its SHA256 is written. The script
also assigns checksums mode `0644`. The binary workflow transfers a tar archive to preserve these
modes after artifact download without a separate chmod step. Regression tests check exact modes
under a restrictive umask, archive permission preservation, checksum contents, and target executable
headers.

### Release Operations

[scripts/ops.ts](../scripts/ops.ts) lists and publishes versions on Open VSX and the Visual Studio
Marketplace, and prints deprecation requests, since neither registry has a deprecation API. Each
registry sits behind a small `Registry` interface: Open VSX uses its REST API directly with a
trusted publishing token exchanged for the GitHub Actions OIDC ID token, and the Marketplace uses
the public gallery query and `vsce publish --oidc`. Publishing uses trusted publishing only, so it
refuses to run outside a job with `id-token: write` unless it is a dry run. `publish` packages one
VSIX, or takes a packaged one with `--vsix`, and skips registries that already have the version, so
it can finish a release that failed partway. The Publish Extension workflow tags releases with
semantic-release, whose tools are locked in `.github/actions/semantic-release/` (not in
`package.json`, since semantic-release bundles an npm CLI that the audit flags), configured by
`release.config.cjs`, with [scripts/release-version.ts](../scripts/release-version.ts) in place of
the commit analyzer so releases stay on even minor versions and pre-releases on odd ones. A separate
job in the `release` environment then publishes the GitHub release's VSIX with
`HaaLeo/publish-vscode-extension`. [scripts/test/ops.test.ts](../scripts/test/ops.test.ts) covers
the operations with fake registries and the registry adapters with stubbed HTTP.

### Agent Configuration

- [AGENTS.md](../AGENTS.md): Shared agent policy, including the required concise, code-verified
  README review before task completion.
- [.github/copilot-instructions.md](../.github/copilot-instructions.md): Copilot entry point that
  references the shared policy and development guidelines.
- [CLAUDE.md](../CLAUDE.md): Claude Code entry point; imports the shared policy with `@AGENTS.md`.
- [.rulesync/subagents](../.rulesync/subagents): The one source for every subagent role: five shared
  read-only roles and `docs-reviewer`, which checks the README against the code. The main agent
  applies findings and validates changes. [rulesync.jsonc](../rulesync.jsonc) configures
  `npx -y rulesync@43.4.1 generate`, which writes the per-tool files under `.claude/agents`,
  `.codex/agents`, `.github/agents` and `.agents/agents`; do not edit those. `.rulesync/TIERS.md`
  maps each role's model tier to each tool's settings.
- [.agents/skills](../.agents/skills): Skills (`delegate`, `progress-notes`), shared with Claude
  Code and Copilot through the `.claude/skills` and `.github/skills` symlinks. `.out-of-scope/`
  records rejected ideas, and `.gemini/settings.json` points Gemini CLI at `AGENTS.md`.
- [.github/workflows/agent-config.yml](../.github/workflows/agent-config.yml): Checks that the
  generated roles match `.rulesync/`, that the skill symlinks are intact, and that every skill
  passes `skills-ref validate`.
- None of this ships in the VSIX: `.vscodeignore` excludes it and
  [scripts/test/packaging.test.ts](../scripts/test/packaging.test.ts) checks that.

### Core Files

#### **extension.ts** — Extension Lifecycle & Activation

- **Purpose**: Main entry point, manages extension activation
- **Key Classes/Functions**:
  - `activate()`: Initialize extension on startup; subscriptions added to the context are disposed
    when the extension unloads
  - Event listeners for document changes, configuration updates
  - DiagnosticCollection management
- **Dependencies**:
  - `commands`, `actions`, `completion`, `hover`, `configuration`, `keepsorted`, `scheduler`,
    `workspace`, `instrumentation`
  - VS Code API: `vscode`, `ExtensionContext`
- **Key Responsibilities**:
  - Register the `keep-sorted.fixFile` and `keep-sorted.fixWorkspace` sorting commands (the former
    legacy alias is removed)
  - Scan the workspace in the background on activation, re-enable, and exclusion changes
    (`WorkspaceScanner`), and lint documents on open and save; edits go through `LintScheduler`
    ([scheduler.ts](../src/scheduler.ts)), which lints once edits pause for `LINT_DELAY_MS` (300 ms)
    per document instead of on every keystroke
  - Setup configuration change listeners
  - Manage extension subscriptions for proper cleanup
  - Initialize diagnostic collection

---

#### **commands.ts** — Command Handlers

- **Purpose**: Handles user-triggered commands (keyboard shortcuts, context menu)
- **Key Classes**:
  - `SortFileCommandHandler`: Sorts all keep-sorted blocks in current file
    - Implements fallback chain: provided document → activeTextEditor → visibleTextEditors
    - Returns `CreateEditResult` or null if no changes needed
  - `SortWorkspaceCommandHandler`: Sorts every in-scope file with keep-sorted diagnostics
    - `affectedUris()` reads files with findings from the diagnostic collection
    - Merges each file's `EditFactory.create()` result into one WorkspaceEdit
    - Skips and reports files that fail; refreshes diagnostics only after the edit is applied
  - `EditCommandHandler`: Base class for single-document edit command handlers
    - Manages command registration and execution
    - Handles edit application and post-edit diagnostic reevaluation
- **Key Methods**:
  - `handle()`: Execute command and apply edit
  - `createEdit()`: Generate workspace edit for sorting
  - `asCodeAction()`: Convert to VS Code CodeAction for quick fixes
- **Error Handling** (FIXED):
  - Now checks `document.uri` existence before using
  - Verifies editor not closed before applying edits
  - Graceful fallback through editor chain

---

#### **actions.ts** — Code Actions (Quick Fixes)

- **Purpose**: Provides quick fixes and the fix-all source action for unsorted blocks
- **Key Classes**:
  - `ActionProvider`: Implements `vscode.CodeActionProvider`
- **Key Methods**:
  - `provideCodeActions()`: Returns array of CodeAction objects
  - Quick fixes use the diagnostics that intersect the requested range: a preferred file-level sort
    action, so Auto Fix applies it, plus a workspace sort action when other files also have
    diagnostics (quick fixes only, never on save)
  - Quick fixes also include "Exclude this file", which runs `keep-sorted.excludeFile`
    (`ExcludeFileCommandHandler`). It is declared only in code, not in `package.json`, so it stays
    out of the Command Palette, and `configuration.addExcludePattern()` appends
    `exclusion.exactFilePattern()` to `keep-sorted.exclude` (workspace scope, or user scope without
    a folder); the resulting settings change clears the file's diagnostics
  - `source.fixAll.keepSorted` uses all of the document's diagnostics, so Source Action and Fix All
    offer it wherever the cursor is
- **Integration**: Connected via VS Code's codeActionProvider extension point
- **Debounced lints**: A `source.fixAll.keepSorted` request first runs any lint still waiting for
  the document, so saving right after typing sorts the latest content. Quick fix requests do not,
  since VS Code makes them as the cursor moves.
- **Sort on Save**: `ActionProvider` also advertises `source.fixAll.keepSorted` and returns a
  preferred file-level action when VS Code requests that kind. The action executes
  `keep-sorted.fixFile`; the save participant applies the changes before writing the file.

### Sorting Regression Coverage

[src/test/extension.test.ts](../src/test/extension.test.ts) runs `keep-sorted.fixFile` in the real
extension host and verifies that the removed legacy command is not registered, with an explicit
document and with no arguments (Command Palette behavior). Tests check all blocks, unchanged
surrounding text, cleared diagnostics, and idempotence. Save tests invoke the editor Save command
and verify both document and disk contents with `source.fixAll.keepSorted` set to `"explicit"` or
`"never"`.

Each regression uses a unique fixture URI and restores workspace settings. A temporary no-op
source-action provider probes VS Code's save-participant readiness before the fixture is populated,
avoiding startup timing failures without a fixed delay.

---

#### **completion.ts** — Autocomplete & IntelliSense

- **Purpose**: Provides intelligent suggestions for keep-sorted options on a block's start line
- **Key Classes**:
  - `KeepSortedCompletionProvider`: Implements `vscode.CompletionItemProvider`
    - Detects start marker lines
    - Offers option names with descriptions, omitting options already on the line and options that
      conflict with them (`by_regex`/`ignore_prefixes`, `group_start_regex`/`group_end_regex`)
    - Inserts `key=` with a choice of known values, non-default values first
    - After `=`, suggests known values (`yes`/`no`, `order`, `remove_duplicates` modes) and replaces
      the whole value; free-form values and YAML lists get no suggestions
    - Registers space, `=`, `_`, and letters as trigger characters because VS Code disables quick
      suggestions in comments by default
- **Key Methods**:
  - `provideCompletionItems()`: Returns option-name or value completions
  - `register()`: Register provider for in-scope URI schemes (all languages)
  - Supports multiple comment styles (C, Python, HTML, etc.)

---

#### **hover.ts** — Option Hover Documentation

- **Purpose**: Shows an option's documentation when hovering its key or value after `start` on a
  block's start line, using the same Markdown as completion items
- **Key Classes**:
  - `KeepSortedHoverProvider`: Implements `vscode.HoverProvider`; ignores unknown options and
    non-directive lines. Registered with the other providers, so it follows `keep-sorted.enabled`
    but not `keep-sorted.autoComplete`

---

#### **configuration.ts** — Settings & Configuration Management

- **Purpose**: Handles VS Code settings, file exclusion patterns, logging configuration
- **Key Functions**:
  - `getConfig()`: Retrieve current configuration object
  - `handleConfigurationChange()`: Reload settings and fire `onEnabledChange`,
    `onAutoCompleteChange`, `onExcludeChange`, or `onLogFilepathChange` for values that changed. On
    `onExcludeChange`, `extension.ts` clears diagnostics and pending lints for newly excluded files
    and rescans the workspace (`WorkspaceScanner.scan()`)
  - `excluded()`: Return the exclusion pattern a file matches, or null; `workspace.isInScope()`
    combines it with the URI scheme check
  - `scanExclude()`: Build the workspace scan's `findFiles` exclude glob from the editor-owned
    `files.exclude` and `search.exclude` (`scanExcludeGlob()`); conditional (`when`) patterns and
    patterns with nested or multiple brace groups are not applied
- **Settings access**: This is the only module that calls `getConfiguration()`; `npm run check`
  enforces it
- **Configuration Schema**:
  - `enabled`: boolean (default: true)
  - `autoComplete`: boolean (default: true)
  - `exclude`: string[] (glob/regex patterns)
  - `logFilepath`: string (optional file logging path)
- **Settings UI metadata**: The manifest uses ordered `markdownDescription` fields to explain
  save-action setup, autocomplete tooltips, regex-first exclusions, and logging paths. The
  configuration tests guard metadata/defaults and keep editor-owned save settings out of the
  extension's configuration properties. AGENTS.md defines the shared synchronization policy.
- **Exclusions**: `excluded()` matches the patterns compiled by [exclusion.ts](../src/exclusion.ts),
  which the MCP server shares
- **User-level mirror**: `userSettings()` returns user-scope values alone, and `onSettingsChange`
  fires after any Keep Sorted setting changes in any scope, so `mcpinstall.ts` can mirror them

---

#### **workspace.ts** — Document & Edit Operations

- **Purpose**: Manages document processing and workspace edit creation
- **Key Classes**:
  - `EditFactory`: Creates WorkspaceEdit objects for sorting
    - `create()`: Main method, lints document and returns edit
    - `refreshDiagnostics()`: Replaces file diagnostics from the current buffer, including an empty
      result to clear resolved problems. With `refreshFileDiagnostics()`, which the workspace scan
      uses for content read from disk, it produces every finding in the diagnostic collection;
      `extension.ts` only deletes entries, on disable and on exclusion changes. Document listeners
      call it on open/change/save, and commands call it before edit generation and after successful
      edits; failed edit application retains diagnostics instead of clearing them optimistically.
      `relevantDiagnostics()` is the matching reader, optionally filtered by range for code actions.
    - `applyToEdit()`: Add the whole-file fix to a WorkspaceEdit (private)
- **Key Methods**:
  - `WorkspaceScanner.scan()`: Lint the workspace without opening files as documents. Open documents
    are linted from their buffers; other in-scope files from `findFiles("**/*", scanExclude())` are
    read from disk when under `MAX_SCAN_BYTES` (1 MiB) and linted only when they contain directives
    and no NUL bytes (binary). The scan yields between files; a newer scan, `cancel()`, or disabling
    the extension stops it, and a disk result is dropped if the file was opened during the read, so
    document events own open files' diagnostics. There is no file watcher: files changed on disk
    outside VS Code are rechecked when opened or on the next scan.
  - `isInScope()`: Check if URI matches workspace scope
  - `rootPath()`: Get workspace root directory
- **Dependencies**: KeepSorted linter, configuration
- **Error Handling**:
  - Validates document URI before processing
  - Handles null/undefined results gracefully
  - Checks document not closed before applying edits

---

#### **keepsorted.ts** — Keep-Sorted Binary Interface

- **Purpose**: Spawns and communicates with native keep-sorted binary
- **Key Classes**:
  - `KeepSorted`: Wrapper around keep-sorted binary execution
    - Manages binary path resolution (platform-specific)
    - Handles stdin/stdout communication
    - Parses binary responses
- **Key Methods**:
  - `lintDocument()` / `lintText()`: Check a document, or content read from disk, for sorting
    violations
    - Returns diagnostics
    - Skips the binary when the text has no `keep-sorted` marker (`hasDirectives()` from
      `keepsortedopt.ts`)
    - Spawns binary with timeout (DEFAULT_COMMAND_TIMEOUT_MS = 30 seconds)
  - `fixDocument()`: Apply keep-sorted formatting
    - Returns `{ content, range }` (a single block or the whole file), or null when the document has
      no findings
  - Private helper methods for result parsing
- **Platform Support**: Detects and uses appropriate binary:
  - Windows: `keep-sorted.exe`
  - macOS ARM64: `keep-sorted-darwin-arm64`
  - macOS Intel: `keep-sorted-darwin-amd64`
  - Linux: `keep-sorted-linux-amd64`
- **Error Handling**:
  - Resolves the platform binary path (overridable with `KEEP_SORTED_BINARY`)
  - Handles spawn errors and timeouts
  - Parses binary error output (FIXED: timeout test gap remains)

---

#### **keepsortedbin.ts** — Binary Runner

- **Purpose**: Spawns the keep-sorted binary in lint or fix mode without importing `vscode`, so the
  extension (through `KeepSorted`) and the MCP server share one runner
- **Key Exports**: `KeepSortedBinary` (`lint()`, `fix()`, `run()`), `bundledBinaryPath()`,
  `BUNDLED_KEEP_SORTED_VERSION` (checked against `create-binaries.ts` by `npm run check`),
  `isLintableText()` and `MAX_SCAN_BYTES`, which the workspace scan and the MCP workspace sort
  share. The binary's fix mode exits 0 and echoes already-sorted input.

---

#### **common.ts** — Shared Helpers

- **Purpose**: Helpers without `vscode` imports: `isRecord()`, `errorMessage()`, `prettyJson()`,
  `readJsonc()`, `writeFileAtomic()` for files another process reads, and the `oneLine`/`dedent`
  template tags used instead of string concatenation

---

#### **exclusion.ts** — Exclude Patterns

- **Purpose**: `keep-sorted.exclude` matching without `vscode` imports, shared by `configuration.ts`
  and the MCP server
- **Key Exports**: `compileExcludePatterns()` (each pattern is a regex, or a glob through
  `glob-regex` when it is not a valid regex; invalid patterns warn and match nothing) and
  `matchingExclude()` (matches the workspace-relative path, full path, or file name)

---

#### **keepsortedopt.ts** — Option Parsing & Validation

- **Purpose**: Describes and parses keep-sorted directive options for autocomplete
- **Key Exports**:
  - `KEEP_SORTED_OPTS`: Option metadata matching the bundled binary's
    [options.go](https://github.com/google/keep-sorted/blob/v0.10.0/keepsorted/options.go): value
    type, upstream default, suggested values, conflicts, and examples. Update it whenever
    `KEEP_SORTED_VERSION` changes in `scripts/create-binaries.ts`.
  - `KeepSortedOption.parseValue()`: Mirrors the upstream parser (case-sensitive keywords, untrimmed
    comma lists, YAML lists, Go inline regex flags dropped before JavaScript validation)
  - `Directive`: Splits a block's start line into well-formed and malformed option tokens
  - `isValidCompletionPosition()`: Checks that the cursor follows `start`
- **Validation and formatting**: `validateOptions()` reports unknown keys, bad values (listing the
  valid ones), and conflicts; `formatOptions()` writes a start line's options in a stable order.
  `START_DIRECTIVE`, `END_DIRECTIVE`, and `BOOL_SPELLINGS` are the shared directive text.
- **No runtime `vscode` import**: the module imports `vscode` types only, because the MCP server
  bundles it. The editor diagnostics `getDirectiveAndErrors()` and `validateOptionsInFile()` live in
  [optiondiagnostics.ts](../src/optiondiagnostics.ts) and are not wired into linting; option
  warnings shown in the editor come from the keep-sorted binary.

---

#### **ai/** — AI Agent Features

Agents get guidance, preferences, and four tools (`keepSorted_getGuide`,
`keepSorted_getPreferences`, `keepSorted_wrapRange`, `keepSorted_run`) through two front ends that
share one implementation:

```
tools.ts (TOOL_SPECS, runTool, ToolHost)  ── no vscode ──┬─> lmtools.ts: VscodeToolHost + vscode.lm.registerTool
   ├─> wrap.ts: comment syntax table, markers,          │      (Copilot; editor buffers, WorkspaceEdit, sort commands)
   │     preferences schema and resolution               └─> mcp.ts: DiskToolHost + stdio MCP server
   └─> docs.ts: guide topics, generated docs/ai parts            (other agents; files on disk; bundled as dist/mcp.js)
```

- **tools.ts**: Tool definitions (mirrored by `contributes.languageModelTools`; a test keeps them
  equal), input validation, handlers, and confirmation text. `ToolInputError` messages are written
  for the model: the VS Code front end throws them, the MCP front end returns them as `isError`.
- **wrap.ts**: `LANGUAGES` (VS Code exposes no comment configuration), `wrapLines()` (refuses
  comment-less formats, partial overlaps with blocks, and files with unpaired markers, which sorting
  would delete), and `keep-sorted.wrap.preferences` parsing, merging, resolution, and its JSON
  schema. Globs use picomatch's `isMatch`, since a bundled namespace import cannot be called.
- **docs.ts**: Guide lookup, plus `docs/ai/options.md` and the comment syntax table generated from
  code.
- **manifest.ts**: Renders the AI parts of `package.json` from code: `languageModelTools` from
  `TOOL_SPECS`, and the `keep-sorted.wrap.preferences` schema. The option layer is written once,
  under `options`; `languages` and `files` refer to it with
  `$ref: "#/properties/keep-sorted.wrap.preferences/properties/options"`, which VS Code resolves
  against its settings schema in user and workspace `settings.json` files.
- **gencli.ts**: `npm run gen:ai` writes the generated docs and manifest parts; `--check` (part of
  `npm run check`) fails when any is stale. Kept apart because a `require.main` guard in a bundled
  module would run in the MCP server.
- **mcp.ts**: Resolves files under one root (`--root`, `CLAUDE_PROJECT_DIR`, or the working
  directory), reads the mirrored user settings and the workspace's `.vscode/settings.json` (merging
  wrap preferences key by key; a workspace `exclude` replaces the user one, as in VS Code), refuses
  excluded files and files a live VS Code window holds unsaved, and sorts the workspace through
  `git ls-files` or a directory walk.
- **mcpinstall.ts**: After the user opts in, copies the server, docs, and platform binary to global
  storage when the version changes, mirrors the user-level settings the server reads
  (`user-settings.json`), and writes this window's unsaved files (`dirty-<pid>.json`). State files
  are written atomically, since the server reads them from another process.
- **instructions.ts**: **Keep Sorted: Add AI Instructions to Workspace**. Workspace files hold only
  path-free content (AGENTS.md section, `.claude/skills/keep-sorted/SKILL.md`); MCP registration
  holds a machine path, so it goes to user-level configuration. Every write follows a diff and a
  modal confirmation; the UI is injected for tests.
- **Bundling**: one esbuild command builds `dist/extension.js` and `dist/mcp.js` with
  `--main-fields=module,main` (jsonc-parser's UMD build has dynamic requires). The packaging test
  checks that neither bundle requires sibling files, that `dist/mcp.js` never requires `vscode`, and
  that the bundled server answers `initialize`.

---

#### **instrumentation.ts** — Logging & Diagnostics

- **Purpose**: Centralized logging and diagnostic lookup
- **Key Classes**:
  - `LazyLogger`: Wrapper for winston logger with lazy initialization
  - `Benchmark`: Measures elapsed time for log messages
- **Key Functions**:
  - `logger`: Shared logger, created by the private `createLogger()`
  - `logAndGetError()`: Log error and return for handling (FIXED: now handles primitive strings
    correctly)
  - `setFileLogging()`: Enable/disable file logging
  - `contextualizeLogger()`: Create scoped logger for document/range
  - `relevantDiagnostics()`: Filter diagnostics by URI and range
- **Logger Configuration**:
  - `OutputChannelTransport` writing to the Keep Sorted Output channel
  - Optional file transport (configurable)
  - Winston leveledLog method generation
- **Error Handling** (FIXED):
  - Now correctly handles primitive strings vs String objects
  - Proper type checking with `typeof` instead of `instanceof`

---

## Data Flow Diagrams

### Document Open/Change Flow

```
VS Code Document Event                       Activation / Re-enable / Exclusion Change
        │                                            │
        ├─> extension.ts: onDidOpenTextDocument /    └─> workspace.ts: WorkspaceScanner.scan()
        │   onDidSaveTextDocument /                      ├─> open documents: refreshDiagnostics()
        │   onDidChangeTextDocument                      └─> other files read from disk:
        │                                                    refreshFileDiagnostics()
        ├─> workspace.ts: isInScope()                        └─> keepsorted.ts: lintText()
        │   └─> configuration.ts: excluded()
        │
        ├─> scheduler.ts: lint now (open/save) or after edits pause (change)
        │
        ├─> workspace.ts: EditFactory.refreshDiagnostics()
        │
        ├─> keepsorted.ts: lintDocument() creates diagnostics
        │   └─> Binary process (keep-sorted), skipped without directives
        │
        └─> workspace.ts: EditFactory writes the DiagnosticCollection
```

### Sort Command Flow

```
User Command (Keyboard/Context Menu)
        │
        ├─> commands.ts: SortFileCommandHandler.handle()
        │
        ├─> workspace.ts: EditFactory.create()
        │   └─> refreshDiagnostics(): Lint current buffer before creating edits
        │
        ├─> keepsorted.ts: fixDocument()
        │   └─> Binary process (keep-sorted)
        │
        ├─> workspace.ts: Create WorkspaceEdit
        │
        ├─> VS Code API: applyEdit()
        │
        ├─> Rejected edit: Retain current diagnostics and report failure
        │
        └─> Successful edit: Reopen updated document and refreshDiagnostics()

Sort All Files with Problems
        │
        └─> commands.ts: SortWorkspaceCommandHandler.handle()
            ├─> affectedUris(): Files with diagnostics in the collection
            ├─> EditFactory.create() per file, merged into one WorkspaceEdit
            └─> applyEdit(), then refreshDiagnostics() for each sorted file
```

### Code Action Flow

```
Lightbulb / Quick Fix / Source Action / Fix All / Save
        │
        ├─> actions.ts: ActionProvider.provideCodeActions()
        │
        ├─> Quick fix: diagnostics in the range
        │   └─> Preferred file action (+ workspace action when other files have diagnostics)
        │
        ├─> source.fixAll.keepSorted: flush any waiting lint, then all document diagnostics
        │   └─> Preferred file action
        │
        └─> VS Code executes the file (or workspace) sort command
```

---

## Testing Structure

### Test Files Organization

```
src/test/
├── actions.test.ts          — ActionProvider tests
├── commands.test.ts         — Command handler tests (FIXED: race condition checks)
├── completion.test.ts       — Autocomplete provider tests
├── hover.test.ts            — Hover provider tests
├── configuration.test.ts    — Configuration parsing tests (FIXED: graceful error handling)
├── extension.test.ts        — Extension lifecycle tests (HIGH: disposal test gap)
├── instrumentation.test.ts  — Logging & diagnostics tests (FIXED: string type checking)
├── keepsorted.test.ts       — Binary interface tests (MEDIUM: timeout test gap)
├── keepsortedopt.test.ts    — Option parsing tests (EXCELLENT: comprehensive)
├── scheduler.test.ts        — Debounced lint scheduling tests
├── workspace.test.ts        — Document & edit tests
├── runTest.ts              — Test runner entry point
├── testing.ts              — Test utilities and mocks
└── suite/
    └── index.ts            — Mocha test suite configuration
```

### Framework & Tools

- **Framework**: Mocha + Chai + Sinon
- **Mocks**: Sinon stubs for VS Code API calls

---

## Key Patterns & Conventions

### Error Handling Pattern

```typescript
try {
  // Risky operation
  await riskyOperation();
} catch (err: Error | unknown) {
  throw logAndGetError(logger, err);
}
```

### Async Command Pattern

```typescript
async handle(args?: unknown): Promise<void> {
  try {
    const edit = await this.createEdit(...);
    if (edit) {
      await vscode.workspace.applyEdit(edit.edit);
    }
  } catch (err: Error | unknown) {
    throw logAndGetError(logger, err);
  }
}
```

### Lazy Initialization Pattern

```typescript
const lazyLogger = contextualizeLogger(uri, range);
// Logger created and scoped only when needed
```

---

## Configuration Extension Points

### VS Code Extension Manifest

- **Commands**: `keep-sorted.fixFile` and `keep-sorted.fixWorkspace` (Command Palette); the legacy
  sort alias has been removed
- **Code Actions**: Diagnostic-based for unsorted blocks
- **Completion**: Inline suggestions for keep-sorted options
- **Configuration**: Settings namespace `keep-sorted`
- **Activation**: `onStartupFinished` (non-blocking)

---

## Dependencies & External Libraries

The reusable CI and publishing workflows pin Ubuntu 24.04 and Node 24-based actions. CI installs
Node.js 24 for development tooling and runs extension tests through the runner's `xvfb-run` instead
of a separate JavaScript wrapper action. These build-time requirements do not change the extension's
VS Code engine requirement. CI's `npm audit` fails on any advisory in runtime dependencies, which
ship in the bundle, and on high or critical advisories in any dependency; lower-severity advisories
in development tools are reported in a GitHub issue without failing the build.

`npm run compile` type-checks and emits `out/` with `tsc` (used by tests and scripts), then
`npm run bundle` uses esbuild to write `dist/extension.js`, the manifest's `main`. The bundle
inlines the runtime packages (`glob-regex`, `winston`, `winston-transport`, `triple-beam`), leaving
only `vscode` and Node built-ins external, so `.vscodeignore` excludes `node_modules/`, `out/`, and
the source map. Extension tests activate the bundle, not `out/extension.js`. Versions 1.0.0 and
1.0.1 shipped without their runtime packages and could not activate;
[scripts/test/packaging.test.ts](../scripts/test/packaging.test.ts) checks that the bundle requires
no other package and that the `vsce ls` file list includes the bundle and excludes development
directories such as `src/`, `out/`, `node_modules/`, and `.husky/`.

- **winston**, **winston-transport**, **triple-beam**: Structured logging
- **glob-regex**: Convert glob patterns to regex
- **Sinon**: Test mocking framework (testing only)
- **Chai**: Assertion library (testing only)
- **Mocha**: Test runner (testing only)
- **VS Code API**: Extension host communication
- **@vscode/test-cli**: Loads the development test configuration; version 0.0.15 or newer avoids the
  older chokidar/braces dependency chain and requires Node.js 22+.
- **@vscode/vsce**: Packaging and Marketplace publishing for `scripts/ops.ts`, which calls the Open
  VSX REST API directly instead of installing `ovsx`.

---

## Development Guidelines

### Adding New Features

1. Create feature in appropriate module (commands, actions, etc.)
2. Create corresponding `.test.ts` file
3. Add comprehensive tests (error paths, edge cases)
4. Update configuration.ts if settings needed
5. Add logging via instrumentation.ts
6. Update this SOURCE_CODE.md document
7. Update README.md if user-facing
8. Update AI_GUIDELINES.md if process changes

### Code Quality Standards

- TypeScript with strict null checks enabled
- No `any` types without justification
- Comprehensive error handling with try-catch
- Explicit return types on all functions
- Logging for diagnostics and error tracking

### Testing Standards

- Test coverage for all exported functions
- Error path and edge case testing
- Integration tests for command flows
- 100+ test cases per major feature

---

## Performance Considerations

- **Lazy initialization**: Loggers created only when needed
- **Debouncing**: Document changes debounced to avoid excessive linting
- **Directive pre-check**: Text without `keep-sorted` never runs the binary (`hasDirectives()`)
- **Background scan**: The workspace scan reads files from disk instead of opening documents and
  yields between files
- **Binary timeouts**: 30-second timeout on keep-sorted binary execution
- **File exclusion**: Early exit for out-of-scope files

---

## Future Enhancements

- [ ] KeepSortedCompletionProvider.register() test
- [ ] Extension deactivation cleanup tests
- [ ] Keep-sorted binary timeout scenario tests
- [ ] Performance optimization for large files
- [ ] Incremental linting for changed ranges
