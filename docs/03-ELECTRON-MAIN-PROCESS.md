# Electron Main Process Analysis

## Entry Points

| File | Size | Purpose |
|------|------|---------|
| `index.pre.js` | 578 KB | Pre-initialization: Sentry SDK, Winston logger |
| `index.js` | 4.2 MB | Main process: all business logic, IPC, sessions, VM, MCP |

The `package.json` specifies `main: ".vite/build/index.pre.js"` which bootstraps Sentry error tracking before the main process loads.

## Pre-Init (index.pre.js)

### Sentry Configuration

| Property | Value |
|----------|-------|
| Release | `7e63fdb935ef758b2356a3d040ccd9176414cac7` |
| DSN | `https://2f98127cbffe4740b1f767a2de77d23b@o1158394.ingest.us.sentry.io/4507368973008896` |
| Organization ID | `o1158394` |
| Project ID | `4507368973008896` |
| SDK | `sentry.javascript.electron` |
| Debug ID | `484c24a8-7bb0-4a4b-a423-ee91faeb1156` |

Features enabled:
- Error tracking with stack traces
- Performance tracing (OpenTelemetry)
- Breadcrumbs (user actions, console, network)
- Session tracking
- Local variables capture
- Screenshot attachments
- Minidump uploads
- Context lines
- Renderer event loop blocking detection

Uses Winston logger integration and OpenTelemetry `@sentry/instrumentation-node-fetch`.

## Main Process (index.js)

### Core Managers

| Manager | Purpose |
|---------|---------|
| `LocalSessionManager` | Claude Code sessions (local agent mode) |
| `LocalAgentModeSessionManager` | Cowork/background agent sessions with VM |
| `ClaudeCodeManager` | Downloads and manages Claude Code binaries |
| `CoworkVMProcess` | macOS Virtualization.framework VM management |
| `ScheduledTasksManager` | Cron-based scheduled tasks for Cowork |
| `SpacesManager` | Cowork Spaces folder management |
| Plugin Manager | DXT extensions, marketplaces, remote plugins |
| Chrome Extension MCP Bridge | Browser extension communication |
| SSH Remote Server Controller | SSH connection management |
| Auto-updater Module | Squirrel-based updates |

### IPC Architecture

All IPC uses a typed framework with UUIDs:
```
$eipc_message$_5daa3dfc-035e-4d92-b5fe-070076639f62_$_{namespace}_$_{class}_$_{method}
```

Namespaces:
- `claude.web` - Web-facing APIs (sessions, auth, VM, plugins, files)
- `claude.settings` - Settings APIs (extensions, MCP, shortcuts, SSH)
- `claude.hybrid` - Shared renderer/main APIs (i18n)
- `claude.internal.ui` - UI control (title bar, quick window, about)
- `claude.officeAddin` - Office add-in integration
- `claude.skills` - Skills system

### Security Validation

Every IPC handler validates the sender:
- `l4t(r.senderFrame)` checks the sender frame's origin
- Top-frame verification prevents iframe attacks
- Origin whitelist enforced for `claude.settings` and `claude.web` bridges

### Session Management

**Local Sessions** (Claude Code):
- `start(config)` - Start a new coding session
- `stop(session)` - Stop a session
- `sendMessage(session, msg)` - Send user message
- `setModel(session, model)` - Change model
- `setPermissionMode(session, mode)` - Set tool permission level
- `respondToToolPermission(session, response)` - Grant/deny tool access
- `getGitInfo(session)` / `getGitDiff(session)` - Git integration
- `createLocalPr(session, pr)` - Create pull request
- `startPty(session)` / `writePty(session, data)` / `resizePty(session, cols, rows)` - Terminal
- `teleportToCloud(session, config)` - Migrate session to cloud
- `importCliSession(session)` - Import from CLI

**Agent Mode Sessions** (Cowork):
- Same core API as local sessions plus:
- `mcpCallTool(session, tool, args)` - Call MCP tools
- `mcpListResources(session)` / `mcpReadResource(session, uri)` - MCP resources
- `addTrustedFolder(path)` / `removeTrustedFolder(path)` - Folder trust
- `shareSession(session)` - Share a session
- `syncSkills(session)` - Sync skill files

### Deep Link Routes

| Route | Purpose |
|-------|---------|
| `New` | New conversation |
| `OpenConversation` | Open specific conversation |
| `LocalSessions` | Local agent mode sessions |
| `ClaudeCodeDesktop` | Claude Code desktop view |
| `Code` | Code view |
| `Customize` | Customization |
| `Settings` | Settings |
| `MagicLink` | Magic link authentication |
| `McpAuthCallback` | MCP OAuth callback |
| `SSOCallback` | SSO callback |
| `Tasks` | Scheduled tasks |
| `Resume` | Resume session |
| `OpenProject` | Open project |

### Model Identifiers

```
claude-1.3, claude-1.3-100k
claude-2.0, claude-2.1
claude-3-sonnet-20240229, claude-3-opus-20240229
claude-3-7-sonnet-20250219, claude-3-7-sonnet-latest
claude-4-opus-20250514, claude-opus-4-20250514, claude-opus-4@20250514
claude-opus-4-0
claude-opus-4-1-20250805, claude-opus-4-1@20250805
claude-sonnet-4-5-20250929
claude-haiku-4-5-20251001
claude-instant-1.1, claude-instant-1.1-100k, claude-instant-1.2
```

Hardcoded constants:
- `DIFF_REVIEW_MODEL = "claude-sonnet-4-5-20250929"`
- `PR_GENERATION_MODEL = "claude-haiku-4-5-20251001"`

### HTTP Headers

| Header | Purpose |
|--------|---------|
| `anthropic-client-app` | Client app identifier |
| `anthropic-client-feature` | Feature identifier |
| `anthropic-client-os-platform` | OS platform |
| `anthropic-client-os-version` | OS version |
| `anthropic-client-platform` | Platform identifier |
| `anthropic-client-version` | Client version |
| `anthropic-dangerous-direct-browser-access` | Direct browser access flag |
| `x-api-key` | API key |
| `x-organization-uuid` | Organization ID |
| `x-mcpb-manifest-version` | MCP bundle manifest version |

### Workspace Trust

Before starting sessions, the app checks workspace trust:
- `checkWorkspaceTrust(path)` - Verify folder is trusted
- `saveWorkspaceTrust(path)` - Save trust for a folder
- Trusted folders stored in `preferences.localAgentModeTrustedFolders`

### Shell Path Worker

A separate worker thread (`shellPathWorker.js`) extracts the user's shell PATH:
- Spawns user's shell with `-l -i -c` flags
- Uses sentinel marker `___CLAUDE_PATH_EXTRACT___`
- Shell detection: `$SHELL` -> `/bin/zsh` -> `/bin/bash` -> `/bin/sh`
- 4-second timeout
- On macOS, commands go through the `disclaimer` binary
- Suppresses auto-update prompts: `DISABLE_AUTO_UPDATE=true`, `ZSH_DISABLE_COMPFIX=true`

### MCP Node Host

Worker thread (`mcp-runtime/nodeHost.js`) for hosting MCP servers in-process:
- Receives `MessagePort` from parent thread
- Redirects stdout/stderr through the port
- Creates synthetic stdin from port messages
- Dynamically imports the MCP server entry point
- Handles SIGTERM/SIGINT for clean shutdown
