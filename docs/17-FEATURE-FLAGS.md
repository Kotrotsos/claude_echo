# Feature Flags and Configuration

## Feature Flag System

Claude Desktop uses **GrowthBook** for remote feature flags. From logs: "30 GrowthBook feature flags loaded."

## YukonSilver Config (Remote VM Config)

Server-pushed configuration for Cowork VM behavior:

| Flag | Type | Purpose |
|------|------|---------|
| `autoDownloadInBackground` | boolean | Pre-download VM bundle |
| `autoStartOnUserIntent` | boolean | Start VM on user intent |
| `memoryGB` | number | Base VM memory allocation |
| `mcpToolTimeoutMs` | number | MCP tool timeout in ms |
| `defaultSubagentModel` | string | Default model for sub-agents |
| `maxThinkingTokens` | number | Max thinking tokens |
| `useCoworkOauth` | boolean | Use Cowork OAuth flow |
| `enableAdditionalDirectoriesClaudeMd` | boolean | Extra CLAUDE.md directories |
| `effort` | string | Effort level setting |
| `memoryBalloon.enabled` | boolean | Dynamic VM memory |
| `memoryBalloon.overrides.maxGB` | number | Max memory |
| `memoryBalloon.overrides.baselineGB` | number | Baseline memory |
| `memoryBalloon.overrides.minGB` | number | Minimum memory |

## Local App Features (v9 Schema)

Persisted in `config.json` under `features`:

| Feature | Default | Purpose |
|---------|---------|---------|
| `menuBarEnabled` | true | System tray/menu bar icon |
| `legacyQuickEntryEnabled` | true | Quick entry overlay |
| `chromeExtensionEnabled` | true | Browser extension |
| `quickEntryShortcut` | Alt+Space / Ctrl+Alt+Space | Quick entry hotkey |
| `sparkleHedgehogAppearance` | - | Easter egg appearance |
| `sparkleHedgehogScale` | - | Easter egg scale |
| `chillingSlothLocation` | - | Easter egg location |
| `ccBranchPrefix` | - | Claude Code branch prefix |
| `secureVmFeaturesEnabled` | - | Secure VM features |
| `launchEnabled` | - | Launch/preview feature |
| `launchPreviewPersistSession` | - | Persist preview sessions |
| `localAgentModeTrustedFolders` | [] | Trusted folder paths |
| `coworkScheduledTasksEnabled` | false | Scheduled tasks |
| `sidebarMode` | "chat" | Sidebar display mode |
| `bypassPermissionsModeEnabled` | - | Bypass tool permissions |

## App Settings Schema (bYe)

Top-level configuration options:

| Setting | Purpose |
|---------|---------|
| `claudeAiUrl` | Custom Claude.ai deployment URL |
| `globalShortcut` | Quick entry keyboard shortcut |
| `mcpServers` | MCP server configurations |
| `features` | Feature flag overrides |
| `isHardwareAccelerationDisabled` | Disable GPU acceleration |
| `isUsingBuiltInNodeForMcp` | Use bundled Node.js for MCP |
| `isDxtAutoUpdatesEnabled` | Auto-update desktop extensions |
| `dxtMaxTotalSizeMB` | Max total extension size |
| `preferences` | User preferences object |

## Build-Time Flags

| Flag | Value | Purpose |
|------|-------|---------|
| `IS_DEV` | false | Development mode |
| `IS_NEST_BUILD` | false | Nest (enterprise) build variant |
| Build types | production, staging, custom | Build target |

## OAuth Feature Flags

| Flag | Gate ID | Purpose |
|------|---------|---------|
| `disableOauthRefresh` | 1978029737 | Disable OAuth token refresh |

## GrowthBook Feature Flags

30 flags loaded at startup. Specific flag names not fully enumerable from static analysis, but the system is used for:
- Feature rollouts
- A/B testing
- Remote configuration
- Gradual feature enablement

## Desktop Boot Features

Passed to renderers via command-line argument:
```
--desktop-features=<JSON>
```

Exposed as `window.desktopBootFeatures` in the BrowserView.

## Pubsec Banner

Government/public sector compliance banner:
```
--desktop-pubsec-banner=1
```
Exposed as `window.desktopPubsecBannerEnabled`.

## User Preferences

Stored in `claude_desktop_config.json` under `preferences`:

| Preference | Type | Purpose |
|-----------|------|---------|
| `chromeExtensionEnabled` | boolean | Browser extension toggle |
| `localAgentModeTrustedFolders` | string[] | Trusted folder paths |
| `coworkScheduledTasksEnabled` | boolean | Scheduled tasks toggle |
| `sidebarMode` | string | Sidebar UI mode |
| `bypassPermissionsModeEnabled` | boolean | Skip tool permission prompts |

## Developer Settings

File: `developer_settings.json`

| Setting | Type | Purpose |
|---------|------|---------|
| `allowDevTools` | boolean | Enable Chrome DevTools |

## Debug/Diagnostic Flags

| Flag | Trigger | Purpose |
|------|---------|---------|
| `COWORK_VM_DEBUG` | env var | Verbose VM debug logging |
| `CLAUDE_ENABLE_LOGGING` | env var | Enable Swift logging |
| `CLAUDE_SWIFT_DEBUG` | env var | Swift debug mode |
| `CLAUDE_LOG_LEVEL` | env var | General log verbosity |
| Enable Cowork VM Debug Logging | menu item | VM debug logs |
| Record Net Log (30s) | menu item | Network capture |

## Menu Items for Features

| Menu Item | Feature |
|-----------|---------|
| "Load Remote Claude.ai" | Use production claude.ai |
| "Load Local Claude.ai" | Use local development server |
| "App Features" | Feature management |
| "Prototypes" | Experimental features |
| "Enable Developer Mode" | DevTools access |
| "Disable Hardware Acceleration" | GPU toggle |

## Easter Eggs

From feature flag names:
- `sparkleHedgehogAppearance` / `sparkleHedgehogScale` - "Sparkle Hedgehog" visual feature
- `chillingSlothLocation` - "Chilling Sloth" visual feature

These appear to be fun animated characters that can appear in the UI.
