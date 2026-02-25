# Native Modules Analysis

## Overview

| Module | Language | Size | Binding | Purpose |
|--------|----------|------|---------|---------|
| claude-native-binding.node | Rust | 1.8 MB | NAPI-RS v2.16.17 | OS integration, auth, accessibility |
| swift_addon.node | Swift + SwiftUI | 36.8 MB | node-gyp | UI overlays, screenshots, speech, VM, hotkeys |
| pty.node | C++ | 203 KB | N-API | Pseudo-terminal management |
| spawn-helper | C | 120 KB | standalone | Process spawning |

## claude-native (Rust/NAPI-RS)

**Package:** `@ant/claude-native` v0.0.0
**Build:** NAPI-RS with internal name `claude-native`
**Platforms:** aarch64-apple-darwin, aarch64-unknown-linux-gnu, aarch64-pc-windows-msvc, universal-apple-darwin

### Exported Functions

#### Window Management
| Function | Purpose |
|----------|---------|
| `focus_window` | Bring window to front |
| `get_window_above` | Get window layering info |
| `move_window_behind` | Z-order manipulation |
| `get_active_window_handle` | Get handle of active window |
| `get_frontmost_app_info` | Info about frontmost app |

#### macOS Integration
| Function | Purpose |
|----------|---------|
| `read_plist_value` | Read macOS plist files |
| `read_cf_pref_value` | Read CoreFoundation preferences |
| `get_app_info_for_file` | Get app association for file |
| `is_process_running` | Check process status |
| `is_hardware_virt_enabled` | Check virtualization support |

#### Windows Integration
| Function | Purpose |
|----------|---------|
| `read_registry_values` | Read Windows registry |
| `write_registry_dword` | Write registry DWORD |
| `write_registry_value` | Write registry string |
| `get_windows_elevation_type` | UAC elevation level |
| `enable_windows_optional_feature` | Enable Windows features |
| `get_current_package_family_name` | UWP package info |

#### Office Integration
| Function | Purpose |
|----------|---------|
| `close_office_document` | Close Office documents |
| `focus_office_document` | Focus Office documents |

### Authentication (ASWebAuthenticationSession)

Uses macOS `ASWebAuthenticationSession` for OAuth:
- `AuthRequest` struct with callback URL
- `presentationAnchorForWebAuthenticationSession:` ObjC delegate
- Error states: timeout, cancelled, invalid URL, already in progress, failed to start

### Accessibility API

Uses macOS Accessibility framework:
- `AXFrontmostApp`, `AXMain`, `AXWindows`, `AXFocusedWindow`
- `AXUIElementRef` references
- `kCGWindowNumber`, `kCGWindowOwnerPID` for window identification

## claude-swift (Swift + SwiftUI)

**Package:** `@ant/claude-swift` v1.0.0
**Author:** Felix Rieseberg (felix@felixrieseberg.com)
**Build source:** `/Users/runner/work/apps/apps/packages/desktop/claude-swift/`
**Build:** node-gyp + Swift

### System Frameworks Linked (25+)

AVFAudio, AppKit, ApplicationServices, CFNetwork, Combine, CoreGraphics, CoreText, Foundation, ImageIO, ScreenCaptureKit (weak), Security, Speech, SwiftUI, UserNotifications, Virtualization, vmnet (weak), libClaudeSwift

### JavaScript Bridge

The `js/index.js` wrapper:
- macOS-only (throws on other platforms)
- Extends `EventEmitter`
- Sets up event forwarding from Swift to Node.js
- Exposes API surfaces:

```javascript
this.quickAccess    // Quick access overlay/popup
this.notifications  // Native notification system
this.desktop        // Desktop integration
this.api            // General API bridge
this.midnightOwl    // Night/dark mode or scheduling
this.vm             // Virtual machine management
this.hotkey         // Global hotkey registration
```

VM methods wrapped as async Promises (`isRunning()`, `isGuestConnected()`).

### Feature: Quick Entry

- `QuickEntryCoordinator` - Manages quick entry lifecycle
- `QuickEntryPresenter` - Presents the overlay
- `QuickEntrySessionTracker` - Tracks sessions
- Feature flag: `desktop_quick_entry_v3_mini_to_main_window`
- Strings: "Keep chatting with Claude about...", "Speak to Claude, then press...", "Not currently connected to claude.ai"

### Feature: Screenshot Capture

- `captureWindowScreenshot(windowId:)` - Capture specific window
- `captureScreenshot(of:)` - Capture display region
- `captureScreenshot(from:)` - Capture from source
- `desktopCaptureScreenshot` - Desktop capture
- Uses `ScreenCaptureKit` framework
- Permission: "Claude needs Screen Capture access so you can share screenshots"
- System settings deep link: `x-apple.systempreferences:com.apple.preference.security?Privacy_ScreenCapture`
- Notification: `ClaudeSwiftScreenCaptureRequested`

### Feature: Speech/Dictation

- `ClaudeAiSpeechSession` - Speech session manager
- `LiveSpeechRecognizer` - Real-time speech recognition
- `AudioLevelProcessor` - Audio level monitoring
- WebSocket endpoint: `api/ws/speech_to_text/voice_stream?encoding=linear16&sample_rate=`
- IPC channels: `com.claude.dictation.audioSend`, `com.claude.dictation.audioBuffer`

### Feature: Virtual Machine (Cowork)

- `CoworkVMManager` - VM lifecycle management
- `CoworkVMRPCClient` - RPC communication with VM
- `CoworkVMConnectionDelegate` - Connection handling
- `GvisorNetworkAttachment` - gVisor sandboxed networking
- Uses Apple `Virtualization.framework` and `vmnet.framework`
- Log: `cowork_vm_swift.log`
- Debug windows: `vmHideDebugWindow`, `vmShowDebugWindow`
- API reachability monitoring: `vmOnApiReachability`

### Feature: Hotkey Listener

- `HotkeyListener` - Global hotkey detection
- With accessibility permissions: "Accessibility permissions detected, enhancing hotkey detection to filter common shortcuts"
- Without: "No accessibility permissions, using basic hotkey detection"
- Permission: "Claude needs Accessibility access so you can attach files"
- `_hasAccessibilityPermission`, `_hasScreenshotPermission` properties

### Feature: Overlay Window

- `OverlayWindowController` - Floating overlay management
- `screenshotTrackingArea` - Screenshot region tracking
- `MouseMoveTracker`, `MouseTrackingView` - Mouse tracking
- `InputTextField`, `CustomTextView` - Input components

### Feature: Markdown Rendering

Full `MarkdownUI` SwiftUI library embedded. Supports:
- Headings, code blocks, tables, lists
- Images, links, emphasis, strikethrough
- LaTeX/math rendering
- Syntax highlighting

### Feature: Notifications

- Uses `UNUserNotificationCenter`
- Bundle ID: `com.anthropic.claudefordesktop`
- `PERMISSION_REQUEST` type

### Logging

- Logger: `com.anthropic.claude.logger`
- Environment: `CLAUDE_ENABLE_LOGGING`, `CLAUDE_SWIFT_DEBUG`
- Log file: `cowork_vm_swift.log`

## node-pty (C++)

**Package:** `node-pty` v1.1.0-beta34
**Functions:**
- `fork(file, args, env, cwd, cols, rows, uid, gid, utf8, helperPath, onexit)` - Spawn process in PTY
- `open(cols, rows)` - Open new PTY
- `resize(fd, cols, rows)` - Resize PTY
- `process(pid)` - Get process info

Uses `posix_spawnp`, `openpty`, `ioctl` for terminal resize, non-blocking I/O.

The `spawn-helper` binary assists with process spawning in the PTY context.

## Notable Discovery: "Clod" Typo

In the Swift native UI strings for screenshot permissions, "Claude" is misspelled as "Clod":
> "To capture screenshots, Clod needs permission to record your screen."

This typo is present across **all 11 translations**.

Additionally, the `default.clod` personality file reads:
> "You are Clod, a minimalist AI assistant. You're straightforward, helpful, and get straight to the point without unnecessary flourishes."

This suggests "Clod" is a deliberate internal codename for a minimal/default personality, and the typo in the screenshot string may actually be the Clod personality leaking into the main Claude strings.
