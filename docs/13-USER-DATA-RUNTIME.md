# User Data and Runtime

## Data Directory

**Location:** `~/Library/Application Support/Claude/`
**Total size:** ~10 GB

### Directory Layout

| Path | Size | Purpose |
|------|------|---------|
| `vm_bundles/` | 8.4 GB | VM bundles for Cowork (claudevm.bundle + warm/) |
| `Cache/Cache_Data/` | 958 MB | Chromium HTTP cache (~18,766 entries) |
| `Code Cache/` | 287 MB | V8 compiled code cache |
| `claude-code-vm/` | 225 MB | Claude Code VM runtime (v2.1.49) |
| `claude-code/` | 176 MB | Claude Code binaries (v2.1.49) |
| `local-agent-mode-sessions/` | 135 MB | Agent mode session data |
| `GPUCache/` | 5.6 MB | GPU shader cache |
| `WebStorage/` | 2.9 MB | QuotaManager database |
| `Local Storage/leveldb/` | 2.6 MB | LevelDB local storage |
| `sentry/` | 24 KB | Sentry error tracking state |
| `Crashpad/` | ~1 KB | Chromium crash reporter |
| `Session Storage/` | 156 KB | LevelDB session storage |
| `IndexedDB/` | 476 KB | IndexedDB for https://claude.ai |
| `Service Worker/` | 172 KB | Service worker cache |
| `Shared Dictionary/` | 52 KB | Shared dictionary data |
| `blob_storage/` | Variable | Binary blob storage |
| `pending-uploads/` | Variable | Queued file uploads |
| `DawnGraphiteCache/` | Variable | Dawn GPU cache |
| `DawnWebGPUCache/` | Variable | WebGPU cache |
| `VideoDecodeStats/` | Variable | Video decoder statistics |
| `shared_proto_db/` | Variable | Shared protobuf database |

## Configuration Files

### claude_desktop_config.json (Primary Config)

```json
{
  "mcpServers": {},
  "preferences": {
    "chromeExtensionEnabled": true,
    "localAgentModeTrustedFolders": ["path1", "path2", ...],
    "coworkScheduledTasksEnabled": false,
    "sidebarMode": "chat",
    "bypassPermissionsModeEnabled": true
  }
}
```

### config.json (App Settings)

```json
{
  "darkMode": "light",
  "scale": 2,
  "locale": "en-US",
  "quickWindowPosition": {
    // Display metadata: name, resolution, refresh rate, scale, color depth
  },
  "userThemeMode": "light",
  "dxt:allowlistEnabled": false,
  "hasTrackedInitialActivation": true,
  "oauth:tokenCache": "encrypted_string",
  // Per-org DXT allowlist/blocklist
}
```

### developer_settings.json

```json
{
  "allowDevTools": true
}
```

### extensions-blocklist.json

```json
{
  "orgId": "333fbb07-2524-4f02-a176-53802d12c102",
  "entries": [],
  "lastUpdated": "2026-02-24T20:11:39.788Z"
}
```

### window-state.json

```json
{
  "width": 3524,
  "height": 1589,
  "x": -761,
  "y": -1884,
  "isMaximized": false,
  "isFullScreen": false
}
```

### git-worktrees.json

```json
{
  "worktrees": {}
}
```

### ant-did (Device Identity)

Base64-encoded UUID: `c1225bea-8936-4c7b-b939-e73d981c2d4b`

### Preferences (Electron Internal)

- `migrated_user_scripts_toggle`: true
- Per-host zoom level for `claude.ai`: 4.0
- Spellcheck dictionaries: `["en-US"]`

## Log Files

**Location:** `~/Library/Logs/Claude/` (~30 MB total)

| File | Size | Purpose |
|------|------|---------|
| `main.log` | 7.8 MB | Main Electron process |
| `claude.ai-web.log` | 2.3 MB | Web renderer |
| `claude.ai-web1.log` | 5.2 MB | Rotated web log |
| `unknown-window.log` | 2.2 MB | Unknown window |
| `unknown-window1.log` | 5.2 MB | Rotated |
| `coworkd.log` | 747 KB | Cowork daemon (Ubuntu VM) |
| `cowork_vm_node.log` | 441 KB | Cowork VM Node.js |
| `cowork_vm_swift.log` | 106 KB | Cowork VM Swift |
| `mcp-server-*.log` | Variable | Per-MCP-server logs |
| `mcp.log` | 1.4 MB | MCP framework |
| `sdk_daemon.log` | 524 KB | SDK daemon |
| `chrome-native-host.log` | 29 KB | Browser extension |
| `claude_vm_node.log` | 196 KB | Claude VM Node.js |
| `claude_vm_swift.log` | 38 KB | Claude VM Swift |
| `swift.log` | 10 KB | Swift components |
| `window.log` | 464 KB | Window management |

### Key Log Insights

**main.log:**
- App version: 1.1.4088, commit 7e63fdb935ef758b2356a3d040ccd9176414cac7
- Platform: darwin/arm64, Apple M2 Pro, 16 GB RAM
- 30 GrowthBook feature flags loaded
- 95 detected projects (26 VS Code, 1 Zed, 75 scanned)
- SkillsPlugin syncs every 10 minutes, managing 15 enabled skills

**swift.log:**
- Notifications disabled (UNErrorDomain errors)
- Accessibility permissions granted
- 4 custom fonts loaded

**coworkd.log:**
- Ubuntu 22.04.5 LTS VM
- 36 sandboxed users recovered
- Ephemeral CA cert (expires 2027-02-24)
- Static IP: 192.168.64.11/24
- vsock RPC: CID=2, port=51234

## macOS Preferences Domain

**Domain:** `com.anthropic.claudefordesktop`

| Key | Value |
|-----|-------|
| `AppleTextDirection` | 1 |
| `ClaudeSwiftScreenCaptureRequested` | 1 |
| `NSFullScreenMenuItemEverywhere` | 0 |
| `NSTreatUnknownArgumentsAsOpen` | NO |

## Keychain Entries

| Entry | Account | Created | Purpose |
|-------|---------|---------|---------|
| "Claude Safe Storage" | "Claude Key" | 2025-02-16 | Electron safeStorage encryption key |
| "Claude Code-credentials" | "marcokotrotsos" | 2026-02-07 | CLI authentication |

No internet passwords for `claude.ai` (auth handled via Cookies DB + OAuth token cache).

## Auto-Update Cache

**Location:** `~/Library/Caches/com.anthropic.claudefordesktop.ShipIt/` (~564 MB)

- `ShipItState.plist` - Update state
- `update.XupPG4R/Claude.app/` - Staged update (v1.1.4173)
- `ShipIt_stderr.log` - Update installer logs (145 KB)

**Update URL:** `https://downloads.claude.ai/releases/darwin/universal/RELEASES.json`

## Browser Extension Native Messaging

Manifests installed for all major Chromium browsers:
- Google Chrome
- Chromium
- Brave Browser
- Arc
- Microsoft Edge

**Manifest:** `com.anthropic.claude_browser_extension.json`
```json
{
  "name": "com.anthropic.claude_browser_extension",
  "description": "Claude Browser Extension Native Host",
  "path": "/Applications/Claude.app/Contents/Helpers/chrome-native-host",
  "type": "stdio",
  "allowed_origins": [
    "chrome-extension://dihbgbndebgnbjfmelmegjepbnkhlgni/",
    "chrome-extension://fcoeoabgfenejglbffodgkkbkcdhcgfn/",
    "chrome-extension://dngcpimnedloihjnnfngkgjoidhnaolf/"
  ]
}
```

Socket: `/tmp/claude-mcp-browser-bridge-{user}/{pid}.sock`

## Cookies and Credentials

| File | Purpose |
|------|---------|
| `Cookies` (32 KB SQLite) | Electron cookie database |
| `DIPS` (37 KB + 239 KB WAL) | Detect Incidental Party State |
| `Trust Tokens` (37 KB) | Privacy Pass tokens |
| `Network Persistent State` (7.2 KB) | HSTS, connection state |
| `TransportSecurity` (4.3 KB) | Certificate pinning |

OAuth tokens encrypted via `electron.safeStorage` using the "Claude Safe Storage" keychain key.

## Crash Reporting

- **Crashpad**: `~/Library/Application Support/Claude/Crashpad/` (empty, no recent crashes)
- **Sentry**: `~/Library/Application Support/Claude/sentry/` (24 KB, active)
- **macOS DiagnosticReports**: None found

## No Persistent Background Services

- No LaunchAgents or LaunchDaemons
- No formal login items
- App requires being actively running
