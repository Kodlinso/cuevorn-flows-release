# Changelog

All notable changes to **Cuevorn Flows** (_"From cue to shipped"_) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.17.2] - 2026-12-16

### Changed

- **agent:** convert Open in Browser and Copy URL to icon buttons (b819929)

## [0.17.1] - 2026-12-16

### Changed

- **agent:** convert Open in Browser and Copy URL toolbar buttons to icon-only buttons with `aria-label` and `title` alt text

## [0.17.0] - 2026-12-16

### Added

- **agent:** add cuevorn-flows skill and pre-summon MCP readiness (ca4cb67)

### Fixed

- **test:** use nested temp configDir in harness-mcp-connect test (a4d5555)

## [0.16.0] - 2026-12-16

### Added

- **video:** add creator publish pack and upload-ready MP4 export for YT, Shorts, IG, and FB (8591e84)
- **video:** add active page media capture and inline asset previews (8d12102)
- **video:** allow choosing provider in catalog UI and MCP (986f4b9)
- **video:** add template catalog, scrum integration, and MCP tools (e8192ed)
- **video:** add 3-studio video generator and UGC brief workspace (893948a)

### Fixed

- **video:** auto-capture downloads, add asset import, and expand prompt view (3e5dfbc)

## [0.15.0] - 2026-12-16

### Added

- **video:** add 1-click upload-ready MP4 export (`ffmpeg`/`ffprobe` H.264/AAC faststart) and Publish Pack generator (Title, Caption, Hashtags, `.txt`/`.json` export, upload studio links) for YouTube, YouTube Shorts, Facebook Reels, Instagram Reels, and IG/FB 4:5 Feed
- **video:** add active page media capture (`Capture`), local media `+ Import`, inline video/image previews, and 4-step Creator Guide bar
- **mcp:** add `video_catalog_list` and `video_create_from_template` MCP tools with optional `createScrumStory` support
- **video:** add 3-studio generator categorization (`Cinematic & Text/Image-to-Video`, `AI Avatar & Business Presenter`, `Ads, UGC & Social Media Content`) with expanded AI providers (`Luma`, `Pika`, `Hailuo`, `HeyGen`, `Synthesia`, `D-ID`, `Hedra`, `Creatify`, `Arcads`, `MakeUGC`)
- **video:** add Cohley-style UGC & Video Brief Builder (`Hook -> Body -> CTA`, UGC formats, aspect ratios `9:16`/`4:5`/`1:1`/`16:9`, Non-Negotiables, FTC `#ad` disclosure, usage rights, quick templates, and 1-click prompt compilation)
- **video:** add Asset QA Review & Non-Negotiables scoring (`cuevorn:video:review-asset`)

## [0.14.2] - 2026-12-15

### Fixed

- **core:** add real-Chrome login with CDP cookie sync and normalize webview headers (1d4add1)

### Fixed

- **Google Sign-In in Embedded Webviews (`main/index.ts`, `core/view-manager.ts`, `core/external-browser-auth.ts`):**
  - Disabled Blink `AutomationControlled` switch in `src/main/index.ts` and normalized `User-Agent`, `Sec-CH-UA`, `Sec-CH-UA-Full-Version`, and `Sec-CH-UA-Full-Version-List` consistently in `ViewManager` (`applyBrowserHeaders`) without splitting User-Agents across Google domains.
  - Added `src/main/core/external-browser-auth.ts` (`launchExternalBrowserAuth`, `cdpSendCommand`, `cdpCookieToElectronCookie`, `findInstalledChromeExecutable`) using a pure `node:net` CDP WebSocket client and wired `WEBVIEW_SIGN_IN_EXTERNAL` + a **🔑 Login** button in Video Studio (`src/renderer/modules/video/video-sidebar.ts`), Code Workspace (`src/renderer/modules/code/code-sidebar.ts`), and webview context menu (**Sign in via Real Chrome (Sync Session)**) so users can sign in with a real desktop Chrome/Chromium window and sync cookies into the active Profile partition on close.
  - Added `accounts.youtube.com`, `consent.google.com`, `myaccount.google.com`, and `ogs.google.com` to `ALLOWED_POPUP_HOSTS` in `ViewManager`.
  - Added unit tests in `tests/unit/view-manager-headers.test.ts`.

## [0.14.1] - 2026-12-14

### Fixed

- **release:** unset empty CSC_LINK before electron-builder so unsigned macOS builds succeed (199a25f)

## [0.14.0] - 2026-12-14

### Added

- **release:** add tag-triggered 3-platform artifact release workflow and fix release-notes artifact path (e6880a2)

## [0.13.0] - 2026-12-14

### Added

- **perf:** support real and cloned user profiles in benchmark (7a506bd)
- **perf:** add resource usage and memory leak benchmark script (18bfcf5)
- **workflow:** add Workflow Generation workspace and Product & Engineering Docs catalog (29fc700)
- **shell:** enlarge command palette and add feature shortcuts (d2b28ba)
- **integrations:** add typing indicators, markdown rendering, live room refresh, and scrum links (731178e)
- **integrations:** add event-driven webhooks with HMAC signing and test delivery (d8b86b8)
- **scrum:** display and link Jira, ClickUp, and Trello integrations on stories (0557352)
- **integrations:** polish Room Chat UI, slash formatting, and clean <<<REPLY>>> extraction (98e63ed)
- **integrations:** support @all, parallel multi-bot dispatch, and bot-to-bot chaining (44facf9)
- **integrations:** wire live Telegram polling, slash commands, and bound agent replies (4275a55)
- **integrations:** use dropdown for Bound ACP Message Bus in RoomBridge form (9b391a1)
- **agent:** support --room/--channel bus routing in ACP HTTP server and CLI (4d61ea4)
- **integrations:** bind ACP message bus ID on RoomBridge (dddda47)
- **agent:** add @bot and /command autosuggestion in Room Chat (7ad7edb)
- **agent,integrations:** add per-room ACP bus isolation and JSONL log rotation (d05869e)
- **integrations:** store room chat in JSONL with live sync and scroll pagination (d1518a3)
- **agent:** add Room Chat view for multi-bot collaboration (d0d988d)
- **integrations:** add MCP-backed slash command dispatcher (e38797e)
- **integrations:** support bounded bot-to-bot room communication (a72f282)
- **integrations:** add loading state to test bot button (40e540f)
- **integrations:** support optional room/channel ping in test bot (809914a)
- **integrations:** add test bot action and verification (5e22354)
- **integrations:** wire sidebar fold, rooms, agent accounts, and pm mappings in main.ts (5fa2d01)
- **integrations:** complete bot form, agent room bridges, and changelog (e163098)
- **integrations:** add pm two-way sync engine and attachment proxy (d55d8aa)
- **integrations:** add telegram and discord chat gateways with auto-summon (f03b608)
- **integrations:** add sprint roster balancing (9118d84)
- **integrations:** scaffold integrations workspace module and contracts (a6f0170)
- **agent:** group account cards by harness tool in sidebar (063aa2a)
- **agent:** default auto-dispatch tasks to enabled (591e540)

### Fixed

- **release:** avoid skipping non-version chore(release) commits and scope untagged log range (5b9348d)
- **main:** quit on window close on Linux when tray is not opted in (2b66893)
- **main:** add bounded timeout and signal handlers to gracefulShutdown (431eed9)
- **perf:** surface Electron startup stderr and password-store hint on timeout (d92347b)
- **integrations:** deduplicate Telegram group updates and match positive/negative IDs (c84fba9)
- **integrations:** remove noisy dispatch bubble and deduplicate Telegram group updates (1d55fe3)
- **integrations:** strip ANSI before marker extraction and auto-resolve Telegram group IDs (c6039da)
- **integrations:** skip echoed prompt marker and strip Working/CLI banner noise (70f564f)
- **integrations:** filter Generating spinner frames and send Telegram typing action (c286de0)
- **integrations:** clean ANSI, TUI spinners, and echoed prompts from harness replies (5f0f773)
- **integrations:** clear Telegram webhook before getUpdates polling (2b06b36)
- **agent:** ensure Room Chat slash suggestions and message send always work (82b7dcd)
- **agent:** render Room Chat dropdown synchronously with compact height (474502b)
- **integrations:** fill resizable sidebar container width cleanly (568697e)
- **integrations:** clarify all MCP slash commands allowed by default (ebfa901)
- **agent:** separate Terminal View and Room Chat View in Agent Workspace (998d78f)
- **integrations:** add sidebar fold, room bridges, agent dropdown, and PM editor (41f80e0)
- **agent:** pass native effort and max context flags for agy, claude, and omp (0ccc69d)

### Added

- **Integrations Workspace (`shared/`, `core/`, `modules/integrations/`, `renderer/`):**
  - Added top-level **Integrations Workspace** (`integrations`) mode to `WorkspaceMode`, Mode Rail (`Ctrl+6`), Command Palette, and `ConfigStore.isWorkspaceMode`.
  - Created `src/main/modules/integrations/` (`integrations-manager.ts`, `integrations-ipc.ts`, `chat-gateways.ts`, `pm-sync-engine.ts`, `sprint-roster.ts`) and `src/renderer/modules/integrations/` (`integrations-sidebar.ts`, `integrations-viewport.ts`) with profile-scoped persistence for **Chat Bot Bindings** (Telegram, Discord + auto-summon), **Multi-Bot RoomBridges** (with Agent Workspace view), **PM Platform Bindings** (Jira, ClickUp, Trello) with field mapping, two-way sync, authenticated lazy attachment proxy, **Sprint Roster** balancing, and **Sync Conflict** resolution.
  - Added unit tests (`tests/unit/integrations.test.ts`, `tests/unit/chat-gateways.test.ts`, `tests/unit/pm-sync-engine.test.ts`, `tests/unit/sprint-roster.test.ts`), E2E tests (`tests/e2e/integrations.spec.ts`), and design documentation (`docs/design-integrations-workspace.md`).

### Changed

- **Release Packaging & Documentation (`electron-builder.yml`, `build/`, `docs/`, `README.md`):**
  - Updated `electron-builder.yml` with Windows `portable` (`x64`, `arm64`) alongside `nsis`, explicit Linux `deb` maintainer metadata, macOS `hardenedRuntime` + `build/entitlements.mac.plist` for `dmg`/`zip` (`x64`, `arm64`), and explicit GitHub Releases publish configuration (`mqnoy/cuevorn-flows`) for `electron-updater`.
  - Added `docs/release-guide.md` with Mermaid release/auto-update lifecycle diagram, 3-platform target matrix, local build commands, and code signing/notarization secret reference, and linked it from `README.md`.

## [0.12.0] - 2026-12-14

### Added

- **Agent Workspace Orchestration, Project Chooser & Account Execution Budgets (`shared/`, `core/`, `modules/agent/`, `renderer/`):**
  - Added per-account `defaultEffort` (`low` / `medium` / `high` / `max`, default `medium`), `maxContextWindow` (default `400000` / `400k` tokens), and `autoDispatchTasks` (`Auto-dispatch tasks (agent-to-agent)` checkbox under YOLO mode, checked by default) to `HarnessAccount`, `ConfigStore`, `cuevorn-flows` MCP (`harness_account_create`, `harness_account_update`, `harness_terminal_summon`), and `AgentSidebar`.
  - Added a **Project Chooser** dropdown (`[data-testid="harness-project-select"]`) in the first position of Summon Controls (listing profile `CodeProject`s plus `Custom Path...`).
  - Enhanced `HarnessManager` system prompts for all summoned agents (in both `pty` and `acp` modes) with `cuevorn-flows` MCP-first + Agile Scrum Workspace integration prompting, ACP peer bus collaboration, and conflict-aware sync/async task dispatch instructions.
  - Enhanced `syncPersonaToProject` to discover and merge the selected project's Workflow Roster (`.cuevorn/workflow-roster.md`, `.cuevorn/roster.md`, `.agents/roster.md`, or roster sections in `.cuevorn/scrum.md` / `AGENTS.md`) when **Sync Persona on Summon** is checked.
  - Added unit tests (`tests/unit/harness-manager.test.ts`), E2E tests (`tests/e2e/agent-workspace.spec.ts`), and updated `docs/agent-workspace.md`.

## [0.11.0] - 2026-12-12

### Changed

- **Project-Scoped Web Automation (`shared/`, `core/`, `modules/automation/`, `renderer/`):**
  - Scoped `AutomationFlow` under `CodeProject` via `AutomationFlow.projectId` and `AppConfig.activeAutomationProjectId`, with automatic migration on load for legacy unassigned flows when `CodeProject`s exist in the same profile, and clean unassignment on `deleteCodeProject`.
  - Added `AUTOMATION_SELECT_PROJECT` IPC channel, `window.api.selectAutomationProject(projectId?)`, `projectId` filtering on `listAutomationFlows(profileId?, projectId?)`, and `automation_select_project` / `projectId` support in the built-in `cuevorn-flows` MCP server.
  - Added a **Project** selector dropdown to `AutomationSidebar` (`[data-testid="automation-project-select"]`) and a **Project** assignment dropdown to `AutomationModal` (`[data-testid="automation-modal-project-select"]`).

## [0.10.0] - 2026-12-12

### Added

- **Oh My Pi (`omp`) Harness Support & ACP Peer Communication:**
  - Added `omp` (`Oh My Pi (omp)`) to `HarnessToolId`, `HARNESS_TOOLS` (`PI_CODING_AGENT_DIR` isolation, `--yolo`, `acp` subcommand, `--append-system-prompt`, `--continue` / `--resume`), and the `harness_account_create` MCP tool schema.
  - Added `omp` global skills (`~/.omp/agent/skills`), extensions (`~/.omp/agent/extensions`), `mcp.json` MCP server registration/merging, `APPEND_SYSTEM.md` instruction sync, and bidirectional `cuevorn-acp` peer communication with other harness terminals in Agent Workspace.
  - Added unit tests (`tests/unit/harness-manager.test.ts`, `tests/unit/harness-mcp-connect.test.ts`), E2E coverage (`tests/e2e/cuevorn-flows.spec.ts`), and updated `docs/agent-workspace.md`.

## [0.9.0] - 2026-12-12

### Added

- **Dedicated Agent Workspace (`modules/agent/`, `core/`, `shared/`, `renderer/`):**
  - Added top-level **Agent Workspace** (`agent`) mode to `WorkspaceMode`, Mode Rail (`Ctrl+5`), Command Palette (`Switch to Agent Workspace`), `ConfigStore.isWorkspaceMode`, and `app_set_mode` MCP tool.
  - Created `src/main/modules/agent/` (`harness-manager.ts`, `agent-ipc.ts`, `index.ts`) and `src/renderer/modules/agent/` (`agent-store.ts`, `agent-sidebar.ts`, `agent-viewport.ts`, `persona-editor.ts`) with persistent `xterm.js` terminal hosts across sidebar folds and full-viewport account, terminal, ACP bus, and persona management.
  - Added unit tests (`tests/unit/agent-ipc.test.ts`), E2E tests (`tests/e2e/agent-workspace.spec.ts`), and documentation (`docs/agent-workspace.md`).

### Changed

- **Harness Terminals & Unread Badges:**
  - Moved `HarnessManager` and all `HARNESS_*` / `EVENT_HARNESS_*` IPC registrations out of `src/main/modules/code/` into `src/main/modules/agent/agent-ipc.ts` while preserving all `window.cuevorn` method signatures for backward compatibility (including Agile Scrum Workspace dispatch).
  - Moved the unread agent notification badge from the Code Mode Rail button to `mode-rail-agent-unread` and updated notification click-to-focus routing to switch to Agent Workspace.

### Removed

- Removed the slide-up Harness Drawer (`src/renderer/modules/code/harness-drawer.ts`), `src/renderer/modules/code/persona-editor.ts`, and local harness drawer controls from `code-sidebar.ts`.

## [0.8.0] - 2026-12-12

### Added

- **Agile Scrum Workspace (`modules/scrum/`, `core/`, `shared/`, `preload/`):**
  - Added top-level **Agile Scrum Workspace** (`scrum`) mode to the Mode Rail (`Ctrl+4`) alongside Code, Video, and Automation, scoped by Profile and **Project** (`activeScrumProjectId`) with automatic `<project.rootPath>/.cuevorn/scrum.md` Markdown checkpoint sync (auto-write on every epic/sprint/story mutation, auto-load with epics/sprints/stories & checkpoint metadata when re-selecting/assigning a project).
  - Added Product Backlog & Epics/User Stories with `As a / I want / So that`, **Markdown WYSIWYG description editor** (Quill + `marked` + `turndown` with WYSIWYG/Markdown toggle), **INVEST** checklist, **Given/When/Then** acceptance criteria, sub-tasks, auto-generated keys (`CF-1`, `CF-2`, ...), search, and Epic/Project/Priority filtering.
  - Added Sprint Planning & drag-and-drop **Scrum Board** (`To Do`, `In Progress`, `In Review`, `Done`) with story point totals, configurable WIP limits with warning badges, and Start/Complete sprint lifecycle.
  - Added Harness Account selection on stories with one-click **Send to Terminal** dispatch that always summons a **fresh, isolated terminal session per story** (`resume: false`, titled `<KEY>: <title>`, with `initialPrompt` containing story context and `cuevorn-flows` MCP auto-update instructions), auto-updates the story (`assignedTerminalId`, `assignedPersona`, `lastRunAt`, auto-moves `backlog`/`todo` stories to `in_progress`), and opens a floating, resizable bottom-right **xterm.js Terminal Preview** widget (live streaming output with backend PTY resize sync, quick input box, minimize to floating pill bar, and close).
  - Added **Sprint Metrics & Retrospective** view with inline SVG burndown & velocity charts, KPI stats, and persisted retrospective notes (`Went Well`, `Needs Improvement`, `Action Items`).
  - Added **JSON & Markdown Import/Export** serializer/parser (`src/main/modules/scrum/serializer.ts`) and modal.
  - Added `scrum_*` MCP tools (`scrum_list_epics`, `scrum_create_epic`, `scrum_list_stories`, `scrum_create_story`, `scrum_update_story`, `scrum_move_story`, `scrum_delete_story`, `scrum_list_sprints`, `scrum_create_sprint`, `scrum_start_sprint`, `scrum_complete_sprint`, `scrum_get_metrics`, `scrum_export`) and `cuevorn://scrum` resource on the built-in `cuevorn-flows` MCP server.
  - Added unit tests (`tests/unit/scrum.test.ts`), E2E test (`tests/e2e/scrum.spec.ts`), and documentation (`docs/agile-scrum-workspace.md`).

## [0.7.1] - 2026-12-12

### Fixed

- **Live MCP-to-UI Config Sync (`core/`, `preload/`, `shared/`, `renderer/`):**
  - Tracked `ConfigStore` persistence revisions (`getRevision()`) and emitted `CuevornMcpServer.onConfigChange` snapshots whenever a mutating MCP tool modifies persisted state (without firing on read-only tools or duplicating UI-initiated IPC renders).
  - Added `EVENT_CONFIG_CHANGED` (`cuevorn:event:config-changed`) IPC broadcast and `window.api.onConfigChanged` preload subscription, wired in `src/renderer/main.ts` so flows, projects, profiles, modes, and themes mutated via MCP update the UI immediately without requiring a window reload.
  - Added unit test in `tests/unit/mcp-server.test.ts`.

## [0.7.0] - 2026-12-12

### Added

- **MCP-First Routing Instructions for Harness Terminals (`modules/code/`, `AGENTS.md`, `.agents/rules/`):**
  - Added `CUEVORN_MCP_MARKERS`, `buildCuevornMcpSystemPrompt`, and `syncAccountCuevornMcpInstruction` in `HarnessManager` so every summoned harness terminal (`claude` via `--append-system-prompt`, `agy` via `.gemini/GEMINI.md`, `codex`/`custom` via `AGENTS.md`) is instructed to look up the `cuevorn-flows` MCP server first and execute Cuevorn Flows-related prompts through MCP tools when enabled (and cleanly stripped when disabled).
  - Added workspace agent rule in `AGENTS.md` and `.agents/rules/cuevorn-mcp-first.md`.
  - Added unit tests in `tests/unit/harness-mcp-connect.test.ts`.

## [0.6.0] - 2026-12-12

### Added

- **Agent Task Completion & Attention Notifications (`shared/`, `preload/`, `modules/code/`, `core/`):**
  - Added typed `AgentNotificationStatus` (`'completed' | 'error' | 'exited'`), `AgentNotificationEvent`, and IPC event channels (`EVENT_HARNESS_NOTIFICATION`, `EVENT_HARNESS_FOCUS_TERMINAL`) with `onHarnessNotification` / `onHarnessFocusTerminal` exposed via `window.api`.
  - Added explicit agent notification triggers via `cuevorn-acp notify "<summary>"` and the built-in `harness_notify` MCP tool, alongside automatic notifications on harness terminal exit/error and ACP loop completion/stop.
  - Added native Electron OS desktop `Notification` delivery (with graceful fallback when unsupported) and click-to-focus navigation that brings the main window forward, opens the Harness Drawer, and focuses the originating terminal.
  - Added in-app notification toast alerts and unread notification badges on the Mode Rail `Code` button and Harness Drawer.

## [0.5.0] - 2026-12-12

### Added

- **Auto-Injected ACP Peers System Prompt (`modules/code/`, `core/store.ts`, `shared/types.ts`):**
  - Added persisted `autoSharePeers?: boolean` on `HarnessAccount` (`CreateHarnessAccountInput`, `UpdateHarnessAccountInput`, defaulting to enabled when omitted) in `ConfigStore`, plus optional `shareAcpPeers?: boolean` override on `SummonHarnessTerminalInput`.
  - Added `buildAcpPeersSystemPrompt()` and `syncAccountAcpPeersConfig()` in `HarnessManager` to inject `cuevorn-acp` CLI instructions and a summon-time live peer snapshot across both fresh summon and `resume: true` session resume in `pty` mode.
  - Injects via native `--append-system-prompt` for `claude` (while stripping any stale `cuevorn:acp-peers` block from `configDir/CLAUDE.md`) and via idempotent `<!-- cuevorn:acp-peers:start/end -->` fenced blocks in isolated `configDir/AGENTS.md` (`codex`, `custom`) or `configDir/.gemini/GEMINI.md` (`agy`), cleanly stripping the fenced block when disabled without disturbing `<!-- cuevorn:persona:start/end -->` or user-authored content.

### Changed

- **Harness Drawer ACP Peers Toggle (`renderer/modules/code/harness-drawer.ts`):**
  - Replaced the in-memory `autoSharePeers` map with persisted `HarnessAccount.autoSharePeers` backed by `window.api.updateHarnessAccount`, and updated the checkbox label to `Auto-share ACP peers (system prompt)`.
  - Stopped passing ACP peer hints via `initialPrompt` on single summon, bulk summon, and resume so tools no longer receive an unwanted first user turn, while keeping the manual **Share Peers** button for mid-session announcements.

## [0.4.0] - 2026-12-12

### Added

- **Per-Account Unique Agent Persona (`modules/code/`, `core/store.ts`):**
  - Added optional `persona` field on `HarnessAccount` (`CreateHarnessAccountInput`, `UpdateHarnessAccountInput`) persisted in `ConfigStore`.
  - Added `syncAccountPersonaConfig()` to write an account's unique persona inside `<!-- cuevorn:persona:start -->` / `<!-- cuevorn:persona:end -->` markers in its isolated config directory (`AGENTS.md` for `codex`/`custom`, `CLAUDE.md` for `claude`, `.gemini/GEMINI.md` for `agy`), and preferred it over `defaultPersona` when syncing to project files on summon.
  - Added an account scope selector (`Default (Global)` or any harness account) in the Harness Drawer Persona panel and a per-account `P` shortcut button on each account card.
- **Last Opened Harness Terminals Persistence & Session Resume (`modules/code/`, `core/store.ts`, `shared/harness-tools.ts`):**
  - Added `SavedHarnessTerminal`, `SavedHarnessSession`, IPC channels (`HARNESS_SESSION_GET`, `HARNESS_SESSION_SAVE`, `HARNESS_SESSION_CLEAR`), and `ConfigStore` persistence with automatic pruning on profile/account deletion.
  - Captured ACP `sessionId` onto `HarnessTerminalSession.acpSessionId` and broadcast state updates when received from `session/new`.
  - Added `buildResumeArgs()` (`agy --continue`/`--resume <id>`, `codex resume --last`/`resume <id>`, `claude --continue`/`--resume <id>`) and `resume`/`resumeSessionId` support on `HarnessManager.summonTerminal()`.
  - Added a **Resume Last Session** banner in the empty Harness Drawer viewport with **Resume All**, per-terminal **Resume**, and **Clear** actions, restoring the last active tab.

## [0.3.0] - 2026-12-12

### Added

- **Built-in Cuevorn Flows MCP Server (`core/mcp-server.ts`, `core/mcp-tools.ts`):**
  - Added a zero-dependency Streamable HTTP JSON-RPC 2.0 MCP server (`127.0.0.1:3847/mcp` by default) that starts automatically on application launch when enabled and auto-start is active.
  - Exposes full Cuevorn Flows features and actions as MCP tools (`app_*`, `settings_*`, `mcp_server_status`, `profile_*`, `code_*`, `tailscale_status`, `video_*`, `automation_*`, `harness_account_*`, `harness_terminal_*`, `acp_*`, `persona_*`) and resources (`cuevorn://*`).
  - Supports configurable host, port, endpoint path, server name/version, CORS origins, and optional encrypted Bearer token authentication (`cfm_` prefix via `safeStorage`), plus live start/stop/restart lifecycle controls and state broadcast events.
- **Settings Page & Separate Supergateway Configuration (`renderer/core/settings-page.ts`):**
  - Added a dedicated **Settings** page accessible from the Mode Rail gear icon and Command Palette (`Open Settings`).
  - **MCP Server tab:** live status badge, Start/Stop/Restart controls, endpoint URL copy, registered tool/resource counts, auth token show/hide/regenerate, CORS controls, and a ready-to-copy MCP client JSON snippet.
  - **Supergateway tab:** dedicated configuration for the external `supergateway` stdio-to-HTTP bridge used by Code Projects (command, package name, default output transport, stateful flag, port range, OAuth proxy port, stop timeout, log level, CORS, health endpoint, extra CLI args), explicitly separated from the built-in MCP server.
  - Wired `SupergatewaySettings` into `CodeOrchestrator` and `ProjectWorker` (`WorkerMessage` `'start'`) with backwards-compatible defaults.
  - Added unit tests (`tests/unit/mcp-server.test.ts`, `tests/unit/store-settings.test.ts`, `tests/unit/project-worker-supergateway.test.ts`) and Playwright E2E coverage (`tests/e2e/settings-mcp.spec.ts`).

- **Inline Harness Account Label Renaming (`modules/code/`):**
  - Added an inline rename button (`✎`), form (`Enter` to save, `Escape` to cancel), and empty-label validation on each account card in `harness-drawer.ts`, persisting via `window.api.updateHarnessAccount(id, { name })` without changing `configDir` or running terminals.
- **Global Plugins/MCP Sync & Quill Default Persona (`modules/code/`):**
  - `HarnessManager.summonTerminal()` now symlinks installed host global plugin and MCP directories (`~/.agents/plugins`, `~/.gemini/antigravity-cli/{plugins,plugin_data,mcp}` for `agy`; `~/.codex/plugins` for `codex`; `~/.claude/plugins` for `claude`; `~/.agents/plugins` for `custom`) into isolated account directories via shared `linkGlobalDirectories()`, preserving real directories and repairing broken symlinks.
  - Safely extracts and merges non-secret MCP server configurations without copying auth/OAuth keys: `codex` `[mcp_servers.*]` TOML tables inside `# cuevorn:mcp:start` / `# cuevorn:mcp:end` markers in `config.toml`, and `claude` top-level `mcpServers` JSON in `.claude.json`.
  - Added `createPersonaEditor()` (`src/renderer/modules/code/persona-editor.ts`) using **Quill**, `marked`, and `TurndownService` for Markdown WYSIWYG editing of the persisted default persona (`ConfigStore.defaultPersona`), with DaisyUI light/dark theme styling.
  - Added collapsible Default Persona panel, target checkboxes (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`), **Save Persona** / **Sync to Project** actions, and an optional **Sync persona to project on summon** toggle in `harness-drawer.ts`.
  - Implemented idempotent `HarnessManager.syncPersonaToProject()` updating only the `<!-- cuevorn:persona:start -->` ... `<!-- cuevorn:persona:end -->` fenced block without clobbering surrounding project instructions.
- **One-Click Bulk Summon Terminals (`modules/code/`):**
  - Added per-account bulk-selection checkboxes (defaulting to checked), a master select-all checkbox with indeterminate state and selected counter, and a one-click `Summon All (<n>)` / `Summon Selected (<n>)` toolbar button in the Harness drawer Accounts panel (`harness-drawer.ts`).
  - Summons checked accounts sequentially using each account's `autoSharePeers` and `yolo` settings, validates `cwd` once up front, refreshes running terminals between calls so peer hints and unique titles stay deterministic, reports partial failures cleanly via toast, and preserves the per-account `Summon Terminal` button.
- **Multi-account Global Skills & Native Project `AGENTS.md` Support (`modules/code/`):**
  - `HarnessManager.summonTerminal()` now automatically symlinks installed host global skill directories (`.agents/skills`, `.gemini/skills`, `.gemini/antigravity-cli/skills` for `agy`; `.codex/skills` for `codex`; `.claude/skills` for `claude`; `.agents/skills` for `custom`) into each isolated account directory without sharing credentials, tokens, or conversation history.
  - Preserves existing real directories, recovers broken symlinks, and resolves relative symlinks cleanly.
  - Detects project-level `AGENTS.md` / `AGENT.md` / `agent.md` in `cwd` and prepends a read-first instruction to `initialPrompt` in PTY mode while keeping project skills (e.g., `.agents/skills`) loaded natively from `cwd`.

## [0.2.0] - 2026-12-12

### Added

- **Local Harness Terminals & ACP Bus (`modules/code/`):**
  - Multi-account `HarnessAccount` persistence in `ConfigStore` with isolated per-account config directories (`CODEX_HOME` for `codex`, `CLAUDE_CONFIG_DIR` for `claude`, isolated `HOME`/`XDG_*` for `agy` and `custom`) so multiple accounts of the same CLI tool can run concurrently.
  - `HarnessManager` supporting interactive PTY terminals (`python3` `pty.openpty()` bridge with resize control pipe + `child_process` fallback) and native ACP JSON-RPC 2.0 `stdio` mode (e.g., `agy acp`).
  - Inter-terminal **ACP Message Bus** (`sendAcpMessage`, local HTTP JSON-RPC 2.0 hub at `CUEVORN_ACP_ENDPOINT` `/acp/peers` & `/acp/send`, plus PTY bridge for interactive terminals).
  - Code Mode **Harness Terminals & ACP Bus** drawer (`harness-drawer.ts`) with `@xterm/xterm` + `@xterm/addon-fit` multi-tab terminal viewport, account manager, and live ACP message inspector.
  - Unit tests (`tests/unit/harness-manager.test.ts`) and Playwright E2E coverage in `tests/e2e/cuevorn-flows.spec.ts`.

### Changed

- **Desktop Workbench Redesign & Color System Audit (`Drafting Vellum`):**
  - Replaced DaisyUI's default purple/pink themes and Neumorphism (`neu-*`) soft drop shadows with custom `light` (Drafting Vellum) and `dark` (Deep Graphite) DaisyUI themes in `tailwind.config.js` and 1px-ruled workbench primitives (`.wb-panel`, `.wb-inset`, `.wb-row`, `.wb-resizer`, `.wb-kbd`) in `src/renderer/styles.css`.
  - Added desktop workbench chrome in `src/renderer/main.ts`: `28px` top breadcrumb header bar, `24px` bottom status bar with active profile/partition/theme telemetry, and keyboard shortcuts (`Ctrl/Cmd+K` Command Palette, `Ctrl/Cmd+1/2/3` mode switching, `Ctrl/Cmd+B` sidebar fold).
  - Added native Electron right-click context menus (`src/main/core/context-menu.ts`) for both the workbench shell and embedded `WebContentsView` surfaces (Undo/Redo/Cut/Copy/Paste, link actions, Back/Forward/Reload, Copy Page URL, Inspect Element).
  - Updated `ModeRail`, `ProfileModal`, `CodeSidebar`, `LogDrawer`, `ProjectModal`, `VideoSidebar`, `VideoModal`, `AutomationSidebar`, `AutomationModal`, and `AutomationViewport` to use compact 1px-bordered desktop geometry while preserving all existing `data-testid` selectors and `WebContentsView` bounds behavior.
- Documented product truth in `PRODUCT.md` and visual design tokens in `DESIGN.md`.

## [0.1.0] - 2026-12-12

### Added

- **Cuevorn Flows All-in-One Workspace Shell (`core/`):**
  - Global `Profile` management with isolated Electron session partitions (`persist:profile-<id>`).
  - Permanent `56px` **Mode Rail** for switching between `Code`, `Video`, and `Automation` workspaces, managing Profiles, toggling themes, and checking for updates.
  - Resizable (`220px`–`480px`) and foldable (`52px`) module sidebar container.
  - `ViewManager` with LRU-cached `WebContentsView` management (max 5 active views), `computeViewportBounds()`, popup allowlists, and `spaceUrl` auto-capture.
  - DaisyUI `light` and `dark` theme support paired with Neumorphism (Soft UI) utility classes (`neu-raised`, `neu-inset`, `neu-card`, `neu-btn`).
- **Video Generation Workspace MVP (`modules/video/`):**
  - `VideoProject` CRUD and selection with provider registry (`runway`, `sora`, `kling`, `veo`, `capcut`, `gemini`, `chatgpt`, `claude`, `custom`) and isolated `WebContentsView` sessions.
  - Full Prompt Vault lifecycle (`cue` → `generating` → `shipped`) with aspect ratio & duration metadata, status cycling, and one-click **Send** prompt injection into the active `WebContentsView` (with clipboard fallback).
  - Download Asset Capture via Electron `will-download` hook in `ViewManager`, routing downloads into the project's `outputDir` with collision-safe filenames (`resolveUniqueSavePath`) and emitting `cuevorn:event:video-asset-captured`.
  - **Prompts | Assets** sub-tabs in `VideoSidebar` with `outputDir` media scanning (`collectProjectAssets`), **Open**, **Show in Folder**, and **Remove** actions.
- **Web Automation Workspace MVP (`modules/automation/`):**
  - `AutomationFlow` CRUD, selection, and lazy-loaded Playwright execution engine (`runAutomationFlowWithPlaywright` in `automation-runner.ts`) with `AbortController` stop support.
  - Pure TypeScript Gherkin BDD parser (`parseBddScript`) and bidirectional Visual Flow sync (`automationStepsToBddScript`) supporting `Feature`, `Scenario`, and `Given`/`When`/`Then`/`And`/`But` steps.
  - Live Browser 50/50 split view (`ViewManager.setAutomationPanelOpen` + `syncWebViewBounds` measuring `automationViewportRoot` for right-half bounds), drag-and-drop Visual Flow step reordering, inline step editing, step preset examples, active/completed step indicators, and Visual Flow DOM Recorder (`click`, `fill`, `select`, `scroll`, `goto`) in `ViewManager` + `AutomationViewport`.
  - AI Browser Agent (`automation-ai-service.ts`) per-flow AI provider (`gemini`, `chatgpt`, `claude`), requiring Profile session login (`checkProviderAuth` / `openProviderLoginWindow`) before generating Gherkin BDD scripts & `AutomationStep[]` with optional Live Browser DOM snapshot context.
- **Tooling, Packaging, NixOS & Auto-Updates:**
  - Prettier formatting configuration (`.prettierrc`, `.prettierignore`, `pnpm format`, `pnpm format:check`).
  - Cross-platform `electron-builder.yml` (`com.cuevorn.flows`) targeting Windows (`nsis`), Linux (`AppImage`, `deb`), and macOS (`dmg`, `zip`).
  - Lazy-loaded `electron-updater` integration with graceful worker/Funnel shutdown before `quitAndInstall()`.
  - NixOS `flake.nix` (`nix develop`) providing `nodejs_22`, `pnpm`, `electron`, `tailscale`, and Playwright environment exports (`ELECTRON_EXEC_PATH`, `PLAYWRIGHT_ELECTRON_EXECUTABLE`), along with `pnpm-workspace.yaml` (`minimumReleaseAge: 0`, `verifyDepsBeforeRun: false`, `allowBuilds`).
- **Tests:**
  - Unit tests for `ConfigStore` (`profiles`, `codeProjects`, `videoProjects`, `automationFlows`, `activeMode`, `theme`), `parseBddScript`, `video-assets`, `OAuthProxyServer`, `providers`, and `utils`.
  - Playwright E2E test suite (`tests/e2e/cuevorn-flows.spec.ts`) covering app launch, Mode Rail switching, Profile creation, DaisyUI `light`/`dark` theme toggle, Code Project creation, and Video Generation Workspace MVP.

### Changed

- Rebranded application, package (`cuevorn-flows`), documentation, `CUEVORN_*` environment variables, and `cf_`/`cfs_` OAuth2 credential prefixes from legacy naming to **Cuevorn Flows**.
- Refactored monolithic main and renderer structure into isolated `core/` and `modules/{code,video,automation}/` boundaries while preserving full Code Workspace parity (`CodeOrchestrator`, `ProjectWorker`, `OAuthProxyServer`, Tailscale Funnel, and `STREAMING` log drawer).
