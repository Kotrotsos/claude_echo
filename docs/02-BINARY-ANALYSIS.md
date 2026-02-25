# Binary Analysis

## Code Signing

```
Executable=/Applications/Claude.app/Contents/MacOS/Claude
Identifier=com.anthropic.claudefordesktop
Format=app bundle with Mach-O universal (x86_64 arm64)
CodeDirectory v=20500 size=458 flags=0x10000(runtime) hashes=3+7 location=embedded
Hash type=sha256 size=32
CDHash=54257c73a38e57aecbc0c32f18fa12b8acc7fab1
Signature size=9046
Authority=Developer ID Application: Anthropic PBC (Q6L2SF6YDW)
Authority=Developer ID Certification Authority
Authority=Apple Root CA
Timestamp=23 Feb 2026 at 22:38:33
Notarization Ticket=stapled
TeamIdentifier=Q6L2SF6YDW
Runtime Version=26.1.0
Sealed Resources version=2 rules=13 files=72
```

Key observations:
- Hardened Runtime enabled (`flags=0x10000`)
- Notarization ticket stapled (can run without network check)
- 72 sealed resource files
- Team ID: Q6L2SF6YDW (Anthropic PBC)

## Entitlements

| Entitlement | Value | Purpose |
|-------------|-------|---------|
| `com.apple.security.cs.allow-jit` | true | JIT compilation (V8 engine) |
| `com.apple.security.device.audio-input` | true | Microphone (voice dictation) |
| `com.apple.security.device.bluetooth` | true | Bluetooth device access |
| `com.apple.security.device.camera` | true | Camera access |
| `com.apple.security.device.print` | true | Printing |
| `com.apple.security.device.usb` | true | USB device access |
| `com.apple.security.personal-information.location` | true | Location services |
| `com.apple.security.personal-information.photos-library` | true | Photos library |
| `com.apple.security.virtualization` | true | macOS Virtualization.framework (Cowork VMs) |

## App Transport Security

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <false/>                          <!-- Strict TLS by default -->
    <key>NSAllowsLocalNetworking</key>
    <true/>                           <!-- Local networking allowed (MCP, dev) -->
</dict>
```

Note: The main app enforces TLS, but helper apps have `NSAllowsArbitraryLoads: true`.

## Privacy Usage Descriptions

| Key | Description |
|-----|-------------|
| `NSMicrophoneUsageDescription` | "Claude needs access to your microphone for voice dictation." |
| `NSSpeechRecognitionUsageDescription` | "Claude needs access to speech recognition for voice dictation." |
| `NSCameraUsageDescription` | "This app needs access to the camera" |
| `NSBluetoothAlwaysUsageDescription` | "This app needs access to Bluetooth" |
| `NSBluetoothPeripheralUsageDescription` | "This app needs access to Bluetooth" |

## ASAR Integrity

```xml
<key>ElectronAsarIntegrity</key>
<dict>
    <key>Resources/app.asar</key>
    <dict>
        <key>algorithm</key>
        <string>SHA256</string>
        <key>hash</key>
        <string>b1b6318419cef7759ae1525649535962ddbc3ae44f7e2f7d97b46b9bd5d7ee5f</string>
    </dict>
</dict>
```

## Main Binary

```
/Applications/Claude.app/Contents/MacOS/Claude
Type: Mach-O universal binary (x86_64 + arm64)
Linked libraries:
  - Electron Framework.framework/Electron Framework
  - /usr/lib/libSystem.B.dylib
```

This is a **thin Electron launcher stub**. Its only job is to bootstrap the Electron Framework. No application logic lives here, only the standard `ELECTRON_RUN_AS_NODE` mechanism.

## Helper Binaries

### chrome-native-host (Rust)

```
File: /Applications/Claude.app/Contents/Helpers/chrome-native-host
Type: Mach-O universal (x86_64 + arm64)
Size: 2.1 MB
Language: Rust
Version: 0.1.0

Linked libraries:
  - libiconv.2.dylib
  - CoreFoundation.framework
  - libSystem.B.dylib
```

Purpose: Chrome Native Messaging host for browser extension communication. Uses Chrome's length-prefixed JSON protocol over stdin/stdout. Listens on Unix domain sockets for IPC with the desktop app.

Key strings:
- `Socket server listening for connections`
- `Entering main message loop`
- `Chrome disconnected (EOF received)`
- `Shutting down chrome native host`
- Environment: `CLAUDE_LOG_LEVEL`
- Logger: `log4rs` with file output to `Library/Logs`

### disclaimer (C)

```
File: /Applications/Claude.app/Contents/Helpers/disclaimer
Type: Mach-O universal (x86_64 + arm64)
Size: 136 KB
Language: C

Linked libraries:
  - libSystem.B.dylib (only)
```

Purpose: Spawns child processes with "disclaimed" responsibility using `posix_spawnattr_setflags`. This strips the parent's entitlements, TCC permissions, and sandbox restrictions from the child. Used to launch `claude-ssh` and other subprocesses in a clean security context.

Complete strings:
```
Usage: disclaimer <command> [args...]
Failed to initialize spawn attributes: %s
Failed to set disclaim attribute: %s
Failed to spawn process: %s
```

### claude-ssh (Go)

```
Files: claude-ssh-darwin-{amd64,arm64}, claude-ssh-linux-{amd64,arm64}
Type: Go compiled binary
Size: ~6 MB each
Source: github.com/anthropics/claude-ssh
Version: 7e63fdb935ef758b2356a3d040ccd9176414cac7
```

Purpose: Claude Code remote server daemon. Provides JSON-RPC interface over Unix sockets or vsock. Handles process spawning, stdin/stdout streaming, web fetching. Runs both natively (for SSH connections) and inside Linux VMs (as sandbox daemon).

Internal packages:
- `cmd/claude-ssh` - main entry point
- `internal/rpc` - JSON-RPC handler
- `internal/server` - server logic
- `internal/process` - process spawning/management
- `internal/handlers` - RPC method handlers
- `internal/fetch` - FetchAndDecompress

Key features:
- Token-based auth (`CLAUDE_RPC_TOKEN`)
- Bridge mode (Unix socket stdio bridging)
- User session isolation (`useradd`, `userdel`, `groupadd`)
- MITM proxy (`Coworkd MITM Proxy`) with domain allowlisting
- vsock and socks5 proxy support

## Native Node.js Modules

### claude-native-binding.node (Rust/NAPI-RS)

```
Size: 1.8 MB
Language: Rust (via NAPI-RS v2.16.17)
Export: _napi_register_module_v1
```

Registered functions:
- `focus_window` / `get_window_above` / `move_window_behind` / `get_active_window_handle`
- `read_plist_value` / `read_cf_pref_value`
- `is_process_running` / `get_frontmost_app_info` / `get_app_info_for_file`
- `read_registry_values` / `write_registry_dword` / `write_registry_value`
- `close_office_document` / `focus_office_document`
- `is_hardware_virt_enabled`
- `get_windows_elevation_type` / `enable_windows_optional_feature`

Authentication: Uses `ASWebAuthenticationSession` (macOS OAuth flow) with `AuthRequest` struct, callback URLs, timeout handling.

Accessibility: Uses AX APIs (`AXFrontmostApp`, `AXWindows`, `AXFocusedWindow`, `AXUIElementRef`) and CoreGraphics window identification.

### swift_addon.node (Swift)

```
Size: 36.8 MB
Language: Swift + SwiftUI
Build source: /Users/runner/work/apps/apps/packages/desktop/claude-swift/
```

25+ linked system frameworks including AVFAudio, AppKit, CoreGraphics, ScreenCaptureKit, Security, Speech, SwiftUI, Virtualization, vmnet.

Major feature areas:
- **Quick Entry** (QuickEntryCoordinator, QuickEntryPresenter)
- **Screenshots** (captureWindowScreenshot, captureScreenshot, ScreenCaptureKit)
- **Speech/Dictation** (ClaudeAiSpeechSession, LiveSpeechRecognizer, AudioLevelProcessor)
- **VM Management** (CoworkVMManager, CoworkVMRPCClient, GvisorNetworkAttachment)
- **Hotkeys** (HotkeyListener, accessibility-enhanced detection)
- **Overlay Window** (OverlayWindowController, MouseMoveTracker)
- **Markdown Rendering** (full MarkdownUI SwiftUI library)
- **Notifications** (UNUserNotificationCenter integration)

### pty.node (C++)

```
Size: 203 KB
Functions: fork, open, resize, process
```

Standard node-pty for pseudo-terminal management with posix_spawnp, openpty, and ioctl.

## VM Boot Images

```
smol-bin.arm64.img: 10 MB, DOS/MBR boot sector, exFAT filesystem
smol-bin.x64.img:   11 MB, DOS/MBR boot sector, exFAT filesystem
```

These are bootable disk images containing a minimal Linux environment for Cowork VMs. Contents include:
- Linux kernel (LINUX_2.6.39+ compat)
- claude-ssh Go daemon
- Standard Linux utilities (bash, useradd, mkfs.ext4, modprobe, etc.)
- Virtio drivers, 9p/virtiofs filesystem support
- vsock communication
- Sandbox helper with domain allowlisting
- MITM proxy for network control

## Electron Framework

```
Version: Electron 40.4.1
Chrome: 144.0.7559.173
Location: Frameworks/Electron Framework.framework/
```

## Update Frameworks

| Framework | Purpose |
|-----------|---------|
| Squirrel.framework | Auto-update (downloads, verifies, installs) |
| Mantle.framework | JSON-to-model mapping (Squirrel dependency) |
| ReactiveObjC.framework | Reactive event handling (Squirrel dependency) |
