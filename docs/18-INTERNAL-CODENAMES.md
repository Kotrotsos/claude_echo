# Internal Codenames and Notable Findings

## Codenames

| Codename | Feature | Evidence |
|----------|---------|----------|
| **Cowork** | VM-based sandboxed agent execution | CoworkVMManager, CoworkVMRPCClient, coworkd.log, "Cowork Spaces", "Cowork Scheduled Tasks" |
| **Echo** | Ambient screen monitoring AI | echoWindows.js (78 IPC channels), EchoTrayActive/EchoTrayTemplate icons, activity tracking, knowledge base |
| **Yukon Silver** | VM configuration system | `setYukonSilverConfig(config)`, `YukonSilverConfig` remote config schema |
| **Clod** | Minimal AI personality | `default.clod` file: "You are Clod, a minimalist AI assistant", also leaked into screenshot permission string |
| **Midnight Owl** | Unknown (night mode/scheduling?) | `this.midnightOwl` API surface in Swift bridge |
| **Nest** | Enterprise/internal build variant | `IS_NEST_BUILD`, `isNestBuild`, "Claude Nest has been restricted from accessing the microphone by a system administrator" |
| **Sparkle Hedgehog** | Easter egg character | `sparkleHedgehogAppearance`, `sparkleHedgehogScale` feature flags |
| **Chilling Sloth** | Easter egg character | `chillingSlothLocation` feature flag |
| **Skooch** | Quick window resize | `requestSkooch(width, height)` IPC method |
| **Teleport** | Session cloud migration | `teleportToCloud(session, config)`, `getTeleportReadiness(session)` |
| **Launch** | Web preview/sandbox | Launch API with preview window, viewport, element selection, color scheme |
| **FedStart** | Government deployment | `claude.fedstart.com`, `claude-staging.fedstart.com` (Palantir FedRAMP) |
| **Pivot** | Office add-in host | `pivot.claude.ai/manifest.xml` |
| **smol-bin** | Minimal VM boot image | `smol-bin.arm64.img`, `smol-bin.x64.img` |

## Internal Package Namespace

All Anthropic-internal packages use the `@ant/` scope:
- `@ant/desktop` - Main desktop app
- `@ant/claude-native` - Rust native module
- `@ant/claude-swift` - Swift native module
- `@ant/claude-swift-ant` - Swift Anthropic integration
- `@ant/chrome-native-host` - Browser extension bridge
- `@ant/claude-ssh` - SSH daemon
- `@ant/claude-for-chrome-mcp` - Chrome MCP server
- `@ant/claude-screen-app` - Screen capture app
- `@ant/cowork-win32-service` - Windows Cowork service
- `@ant/disclaimer` - Entitlement disclaiming
- `@ant/dxt-registry` - Extension registry

## Notable Findings

### 1. "Clod" Typo/Easter Egg

The string "To capture screenshots, Clod needs permission to record your screen." appears in all 11 translations. The `default.clod` personality file contains: "You are Clod, a minimalist AI assistant. You're straightforward, helpful, and get straight to the point without unnecessary flourishes."

This suggests "Clod" is a deliberate mini-personality, and its name accidentally leaked into the main Claude permission strings.

### 2. Echo: Unreleased Ambient AI

Echo is a fully-architected screen monitoring system with 78 IPC channels covering:
- Periodic screen capture with configurable intervals
- Activity tracking and indexing
- Knowledge base construction
- Behavioral goal tracking
- Proactive AI notifications
- Slack integration ("Slack Pulse")
- Macro-level reflections
- Floating bubble widget
- Quiet hours and weekend mode
- Its own separate API key

### 3. Office Add-in

Claude has an Office/Excel integration via `pivot.claude.ai/manifest.xml`:
- WebSocket-based connection to Office add-ins
- `connectWithOAuth` authentication
- File reading/writing between Claude and Excel
- Conversation summaries sent to the add-in

### 4. Full Linux VMs

The Cowork system runs complete Ubuntu 22.04.5 LTS VMs (8.4 GB on disk) with:
- Apple Virtualization.framework
- gVisor networking
- MITM proxy for network control
- Ephemeral user accounts per session
- Up to 36 concurrent sandboxed users observed

### 5. Four Programming Languages

The app uses four languages for native code:
- **Rust** (claude-native-binding, chrome-native-host)
- **Swift** (swift_addon, Quick Entry UI, VM management)
- **Go** (claude-ssh daemon, 4 platform variants)
- **C** (disclaimer utility)

### 6. Model History

All Claude model IDs from v1 to v4 are present in the codebase:
```
claude-1.3, claude-1.3-100k
claude-2.0, claude-2.1
claude-3-sonnet, claude-3-opus
claude-3-7-sonnet
claude-4-opus, claude-opus-4-0, claude-opus-4-1
claude-sonnet-4-5
claude-haiku-4-5
claude-instant-1.1, claude-instant-1.2
```

### 7. TypeScript Native Preview

Dev dependency: `@typescript/native-preview: 7.0.0-dev.20260127.1`

This is the experimental native TypeScript compiler (written in Go/Rust), suggesting Anthropic is an early adopter of TypeScript's native compilation effort.

### 8. Playwright Integration

Package: `playwright-core: 1.57.0`

Used for the "Launch" web preview system, enabling:
- Element selection mode
- Viewport control
- Screenshot capture
- Color scheme simulation
- Page navigation

### 9. Agent SDK Integration

Packages:
- `@anthropic-ai/claude-agent-sdk: 0.2.49`
- `@anthropic-ai/claude-agent-sdk-future: npm:@anthropic-ai/claude-agent-sdk@0.2.49-dev.20260220.t004632.shadbe79d6`

The desktop app uses the Agent SDK directly, with a "future" version pinned to a specific dev build for upcoming features.

### 10. GrowthBook Feature Flags

30 remote feature flags loaded at startup via GrowthBook, used for:
- Feature rollouts
- A/B testing
- Remote configuration
- Gradual enablement

### 11. Electron Fuses

Package: `@electron/fuses: ^1.8.0`

Electron fuses are compile-time flags that permanently enable/disable Electron features. The presence of this package means Anthropic customizes Electron's security model at build time.

### 12. Build on GitHub Actions

Swift source paths reference `/Users/runner/work/apps/apps/packages/desktop/claude-swift/`, confirming builds run on GitHub Actions macOS runners.

### 13. Anthropic Custom Typography

Two proprietary typeface families:
- **Anthropic Sans** (variable, weights 300-800, Roman + Italic)
- **Anthropic Serif** (variable, weights 300-800, Roman + Italic)

The "25x258" in filenames likely refers to design axis ranges.

### 14. Internal Domain Pattern

All Anthropic internal/staging domains use `.ant.dev`:
- `beacon.claude-ai.staging.ant.dev`
- The origin whitelist allows any `*.ant.dev` domain

### 15. Three Chrome Extension IDs

Three extension IDs are whitelisted for native messaging:
- `dihbgbndebgnbjfmelmegjepbnkhlgni` (primary)
- `fcoeoabgfenejglbffodgkkbkcdhcgfn` (secondary)
- `dngcpimnedloihjnnfngkgjoidhnaolf` (tertiary)

Likely represents production, beta/dev, and testing variants.

### 16. SSH Remote Architecture

Cross-platform SSH daemon written in Go (`github.com/anthropics/claude-ssh`):
- darwin-amd64, darwin-arm64, linux-amd64, linux-arm64
- JSON-RPC over Unix sockets and vsock
- Process management, file operations, web fetching
- Both runs natively on macOS and inside Linux VMs

### 17. Windows Cowork Service

Package `@ant/cowork-win32-service` and named pipe `\\.\pipe\cowork-vm-service` indicate Windows VM support is in development or available.

### 18. Sensitive Environment Variables

The following env vars control important behavior:
- `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` - API credentials
- `CLAUDE_RPC_TOKEN` - VM RPC authentication
- `CLAUDE_CODE_IS_COWORK` - Identifies Cowork VM context
- `DISABLE_AUTOUPDATER` - Stops auto-updates

### 19. CI Monitoring

`setCiMonitorEnabled(session, enabled)` - Sessions can monitor CI/CD pipelines, suggesting integration with GitHub Actions or similar.

### 20. PR Generation

Hardcoded model assignments:
- Diff review: `claude-sonnet-4-5-20250929`
- PR generation: `claude-haiku-4-5-20251001`

Dedicated lighter model for PR content generation, heavier model for code review.
