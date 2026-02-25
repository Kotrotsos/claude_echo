# Claude Desktop App - Reverse Engineering Overview

## App Identity

| Property | Value |
|----------|-------|
| **Name** | Claude |
| **Internal Package** | `@ant/desktop` |
| **Bundle ID** | `com.anthropic.claudefordesktop` |
| **Version** | 1.1.4088 |
| **Commit** | `7e63fdb935ef758b2356a3d040ccd9176414cac7` |
| **Build Date** | 2026-02-23T21:25:53.000Z |
| **Build Type** | Production |
| **Author** | Anthropic PBC |
| **Copyright** | 2025 Anthropic PBC |
| **Category** | Developer Tools |
| **Min macOS** | 12.0 |
| **SDK** | macOS 15.5 (Xcode 16.4.0, build 16F6) |
| **Architecture** | Universal (x86_64 + arm64) |
| **Framework** | Electron 40.4.1 (Chromium 144.0.7559.173) |
| **Node.js** | >= 22.0.0 |
| **React** | 18.3.1 |
| **Code Signing** | Developer ID Application: Anthropic PBC (Q6L2SF6YDW) |
| **Notarization** | Stapled |

## Architecture Summary

Claude Desktop is an **Electron application** with heavy native integration via Rust (NAPI-RS) and Swift (node-gyp) addons. The main conversational UI is **not rendered locally**, it is loaded from `https://claude.ai` in a BrowserView. Local renderers only handle the title bar, error states, quick entry overlay, about window, and find-in-page.

```
+------------------------------------------------------------------+
|  Claude.app (Electron Shell)                                      |
|                                                                   |
|  +--------------------+  +------------------------------------+  |
|  | Title Bar (React)  |  | BrowserView: https://claude.ai     |  |
|  +--------------------+  | (remote web content)               |  |
|  | Quick Entry (Lit)  |  |                                    |  |
|  +--------------------+  +------------------------------------+  |
|                                                                   |
|  Main Process (index.js - 4.2MB)                                 |
|  +------+  +--------+  +------+  +-------+  +------+  +------+  |
|  | Auth |  | MCP    |  | IPC  |  | Echo  |  | VM   |  | SSH  |  |
|  | OAuth|  | Runtime|  | Hub  |  | Screen|  |Cowork|  |Remote|  |
|  +------+  +--------+  +------+  +-------+  +------+  +------+  |
|                                                                   |
|  Native Modules                                                   |
|  +------------------+  +-------------------+  +---------+        |
|  | claude-native    |  | claude-swift      |  | node-pty|        |
|  | (Rust/NAPI-RS)   |  | (Swift/SwiftUI)   |  | (C++)   |        |
|  | 1.8MB            |  | 35MB              |  | 100KB   |        |
|  | Window mgmt      |  | Quick Entry UI    |  | PTY     |        |
|  | Auth (ASWeb)     |  | Screenshots       |  | mgmt    |        |
|  | Accessibility    |  | Speech/Dictation  |  |         |        |
|  | Plist/Registry   |  | VM Management     |  |         |        |
|  +------------------+  | Hotkeys           |  +---------+        |
|                         | Markdown render   |                     |
|                         | Notifications     |                     |
|                         +-------------------+                     |
|                                                                   |
|  External Helpers                                                 |
|  +--------------------+  +------------+  +-----------+           |
|  | chrome-native-host |  | disclaimer |  | claude-ssh|           |
|  | (Rust, 2.1MB)      |  | (C, 136KB) |  | (Go, 6MB) |           |
|  | Browser extension   |  | Disclaim   |  | Remote    |           |
|  | bridge (stdio)      |  | entitle.   |  | daemon    |           |
|  +--------------------+  +------------+  +-----------+           |
|                                                                   |
|  VM Subsystem (Cowork)                                           |
|  +----------------------------------------------------------+   |
|  | macOS Virtualization.framework                             |   |
|  | smol-bin.arm64.img / smol-bin.x64.img (exFAT boot images)|   |
|  | Ubuntu 22.04.5 LTS guest                                  |   |
|  | gVisor networking + MITM proxy (domain allowlisting)       |   |
|  | vsock RPC (CID=2, port=51234)                             |   |
|  +----------------------------------------------------------+   |
+------------------------------------------------------------------+
```

## Key Subsystems

| Subsystem | Description |
|-----------|-------------|
| **Core Chat** | Remote claude.ai BrowserView with typed IPC bridge to desktop features |
| **Claude Code** | Local agent mode sessions with PTY, git integration, SSH remote support |
| **Cowork VM** | Full Linux VM sandbox for agent mode (Apple Virtualization.framework) |
| **Echo** | Ambient screen monitoring AI with activity tracking, knowledge base, notifications |
| **MCP** | Model Context Protocol server hosting (stdio and in-process Node.js workers) |
| **DXT Extensions** | Desktop extension package format with marketplace, signatures, auto-updates |
| **Quick Entry** | Spotlight-like overlay (Alt+Space) for quick prompts |
| **Browser Integration** | Chrome/Edge/Brave/Arc native messaging host for extension bridge |
| **Office Add-in** | Excel/Office integration via `pivot.claude.ai` |
| **Auto-Update** | Squirrel.framework with ShipIt installer |
| **Sentry** | Error tracking and performance monitoring |

## Languages Used

| Language | Components |
|----------|-----------|
| **TypeScript/JavaScript** | Main process, renderers, MCP runtime, preloads |
| **Rust** | claude-native-binding.node, chrome-native-host |
| **Swift** | swift_addon.node (Quick Entry, screenshots, VM, speech, hotkeys) |
| **Go** | claude-ssh (remote daemon, 4 platform variants) |
| **C** | disclaimer helper (entitlement disclaiming) |
| **C++** | node-pty (PTY management) |

## Documentation Index

| Doc | Contents |
|-----|----------|
| [01 - App Bundle Structure](01-APP-BUNDLE-STRUCTURE.md) | Complete file tree and component map |
| [02 - Binary Analysis](02-BINARY-ANALYSIS.md) | Code signing, entitlements, Mach-O details |
| [03 - Main Process](03-ELECTRON-MAIN-PROCESS.md) | Main process JS analysis |
| [04 - Renderers](04-ELECTRON-RENDERER.md) | Frontend window analysis |
| [05 - IPC Channels](05-IPC-CHANNELS.md) | Complete IPC channel catalog (300+ channels) |
| [06 - API Endpoints](06-API-ENDPOINTS.md) | All URLs, endpoints, OAuth flows |
| [07 - Native Modules](07-NATIVE-MODULES.md) | Rust, Swift, C++ native addon analysis |
| [08 - Cowork VM](08-COWORK-VM-SYSTEM.md) | VM architecture and sandboxing |
| [09 - Echo Feature](09-ECHO-FEATURE.md) | Ambient intelligence screen monitor |
| [10 - MCP Integration](10-MCP-INTEGRATION.md) | Model Context Protocol system |
| [11 - Extensions](11-EXTENSIONS-PLUGINS.md) | DXT extensions and plugin marketplace |
| [12 - Localization](12-LOCALIZATION.md) | i18n, all UI strings, pseudo-locales |
| [13 - User Data](13-USER-DATA-RUNTIME.md) | User data dirs, configs, logs, caches |
| [14 - Security](14-SECURITY-ANALYSIS.md) | Security mechanisms, permissions, auth |
| [15 - Update System](15-UPDATE-SYSTEM.md) | Auto-update via Squirrel/ShipIt |
| [16 - Browser Integration](16-BROWSER-INTEGRATION.md) | Chrome extension native messaging |
| [17 - Feature Flags](17-FEATURE-FLAGS.md) | All feature flags and config options |
| [18 - Internal Codenames](18-INTERNAL-CODENAMES.md) | Codenames, easter eggs, notable findings |
