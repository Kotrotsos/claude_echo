# Security Analysis

## Hardened Runtime

The app uses macOS Hardened Runtime with the following entitlements:

| Entitlement | Risk Level | Justification |
|-------------|-----------|---------------|
| `allow-jit` | Medium | Required for V8 JIT compilation in Chromium |
| `device.audio-input` | Low | Voice dictation feature |
| `device.bluetooth` | Low | Bluetooth device access |
| `device.camera` | Low | Camera access (for future features) |
| `device.print` | Low | Document printing |
| `device.usb` | Low | USB device access |
| `personal-information.location` | Medium | Location access |
| `personal-information.photos-library` | Medium | Photos library access |
| `virtualization` | High | macOS Virtualization.framework for Cowork VMs |

## App Transport Security

Main app: **Strict** (no arbitrary loads, but allows local networking for MCP)
Helper apps: **Permissive** (`NSAllowsArbitraryLoads: true`)

This difference means helper processes (GPU, Renderer, Plugin) can make unencrypted network connections, while the main process enforces TLS.

## IPC Security

### Origin Validation

All IPC handlers validate the sender frame's origin against a whitelist:
```
https://claude.ai
https://preview.claude.ai
https://claude.com
https://preview.claude.com
https://beacon.claude-ai.staging.ant.dev
https://claude-staging.fedstart.com
https://claude.fedstart.com
localhost
*.ant.dev
```

### Frame Validation

- `claude.internal.ui` bridges: Top-frame only (prevents iframe injection)
- `claude.settings` and `claude.web` bridges: Origin check AND top-frame verification

### IPC UUID

All IPC messages are namespaced with UUID `5daa3dfc-035e-4d92-b5fe-070076639f62`, making cross-app message spoofing harder.

## Authentication

### OAuth PKCE Flow

- Uses SHA-256 code challenges (PKCE)
- Three OAuth client IDs for different flows (desktop, console x2)
- Token encrypted via `electron.safeStorage` (OS keychain-backed)
- Refresh tokens with automatic retry
- Feature flag to disable refresh: `disableOauthRefresh`

### Cookie-Based Session

- Reads `lastActiveOrg` and `sessionKey` cookies from `claude.ai`
- Cookies stored in encrypted SQLite database
- Protected by "Claude Safe Storage" keychain key

### Keychain Integration

| Entry | Purpose |
|-------|---------|
| "Claude Safe Storage" | Electron safeStorage master key |
| "Claude Code-credentials" | CLI auth credentials |

### ASWebAuthenticationSession

Native macOS OAuth UI (Swift native module) with:
- System browser integration
- Callback URL validation
- Timeout handling
- Cancel detection

## Sandbox Architecture

### Entitlement Disclaiming

The `disclaimer` binary strips parent entitlements from child processes:
```
disclaimer <command> [args...]
```
Used when spawning `claude-ssh` and other subprocesses, preventing privilege inheritance.

### VM Sandbox (Cowork)

Multiple isolation layers:
1. **Apple Virtualization.framework**: Hardware-level VM isolation
2. **User isolation**: Ephemeral Linux users per session with cgroup controls
3. **Network isolation**: MITM proxy with domain allowlisting
4. **Filesystem isolation**: Controlled mount points via virtio/9p
5. **Auth isolation**: Per-session RPC tokens (`CLAUDE_RPC_TOKEN`)
6. **Certificate control**: Ephemeral CA certs, host CA trust injection

### MITM Proxy

- Named: "Coworkd MITM Proxy"
- Generates ephemeral CA certificates
- Enforces `allowedDomains` allowlist
- Blocks unauthorized domains: "Domain not allowed"
- Trusted host CAs imported for legitimate TLS

## Code Signing

### Main App
- Authority: Developer ID Application: Anthropic PBC (Q6L2SF6YDW)
- Chain: Apple Root CA -> Developer ID Certification Authority -> Anthropic PBC
- Notarization: Stapled

### Helper Apps
All require: `identifier "com.anthropic.claudefordesktop.helper" and anchor apple generic and certificate leaf[subject.OU] = Q6L2SF6YDW`

### ASAR Integrity
SHA256 hash verification: `b1b6318419cef7759ae1525649535962ddbc3ae44f7e2f7d97b46b9bd5d7ee5f`

### Framework Signing
- Electron Framework: `com.github.Electron.framework`
- Squirrel: `com.github.Squirrel`
- Mantle: `org.mantle.Mantle`
- ReactiveObjC: `com.electron.reactive`

## Extension Security

### DXT Signature Verification
- Required for non-dev installs
- "This extension requires a valid signature"
- Manifest compatibility checking

### Extension Blocklist
- Per-organization blocklists
- "Extension {extensionId} is blocked by a security blocklist: {reason}"
- Automatic removal of blocked extensions

### Extension Allowlist
- Configurable per organization: `dxt:allowlistEnabled`
- Per-org allowlist/blocklist storage

## Workspace Trust

Before starting code sessions:
- `checkWorkspaceTrust(path)` - Verify folder is trusted
- `checkRemoteTrust(remote)` - Verify remote is trusted
- `saveTrust(path)` - Persist trust decision
- Trusted folders stored in config: `localAgentModeTrustedFolders`

## Touch ID Integration

`systemPreferences.promptTouchID()` used for sensitive operations:
- Preview URL loading
- Potentially other authenticated actions

## Error Tracking Security

### Sentry
- DSN: `https://2f98127cbffe4740b1f767a2de77d23b@o1158394.ingest.us.sentry.io/4507368973008896`
- Captures: stack traces, local variables, screenshots, breadcrumbs
- Session tracking enabled
- Source map debug IDs for deobfuscation

### Sensitive Data Handling
- OAuth tokens encrypted in safeStorage before persistence
- MCP server configs with sensitive fields encrypted
- No plain-text credential storage observed
- Cookie database is system-encrypted

## Permission Model

| Permission | macOS API | User Prompt |
|-----------|-----------|-------------|
| Microphone | AVAudioSession | "Claude needs access to your microphone for voice dictation." |
| Screen Capture | ScreenCaptureKit | "Claude needs Screen Capture access so you can share screenshots" |
| Accessibility | AX APIs | "Claude needs Accessibility access so you can attach files" |
| Speech Recognition | Speech.framework | "Claude needs access to speech recognition for voice dictation." |
| Camera | AVCaptureDevice | "This app needs access to the camera" |
| Bluetooth | CoreBluetooth | "This app needs access to Bluetooth" |
| Location | CoreLocation | (via entitlement) |
| Photos | PHPhotoLibrary | (via entitlement) |

## Observations

1. **Broad entitlements**: Camera, Bluetooth, USB, Location, and Photos entitlements are declared but may not all be actively used
2. **Helper app TLS**: Helper processes allow arbitrary loads, which could be exploited if code is injected into those processes
3. **Local networking**: Allowed for MCP server communication, creating a local attack surface
4. **Sentry data**: Stack traces, local variables, and screenshots are sent to Sentry, which could include sensitive information
5. **Developer mode**: When `allowDevTools: true`, full Chrome DevTools are available, exposing the IPC bridge
6. **Bypass permissions mode**: User config shows `bypassPermissionsModeEnabled: true`, which reduces tool permission prompts
