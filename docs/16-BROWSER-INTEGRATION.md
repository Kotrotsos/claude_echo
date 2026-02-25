# Browser Extension Integration

## Overview

Claude Desktop integrates with web browsers through a Chrome Native Messaging host, enabling a browser extension to communicate with the desktop app's MCP servers and features.

## Architecture

```
+-------------------+     stdio (JSON)      +--------------------+
| Chrome Extension  | <------------------> | chrome-native-host |
| (Browser Process) |   length-prefixed     | (Rust, 2.1 MB)     |
+-------------------+                       +--------------------+
                                                   |
                                            Unix Domain Socket
                                       /tmp/claude-mcp-browser-bridge-
                                            {user}/{pid}.sock
                                                   |
                                            +--------------------+
                                            | Claude Desktop     |
                                            | Main Process       |
                                            +--------------------+
                                                   |
                                            WebSocket Bridge
                                                   |
                                            +--------------------+
                                            | MCP Servers        |
                                            +--------------------+
```

## Native Messaging Host

### Binary

| Property | Value |
|----------|-------|
| Path | `/Applications/Claude.app/Contents/Helpers/chrome-native-host` |
| Language | Rust |
| Size | 2.1 MB |
| Architecture | Universal (x86_64 + arm64) |
| Version | 0.1.0 |

### Protocol

Chrome Native Messaging uses length-prefixed JSON messages over stdin/stdout:
1. 4-byte little-endian message length
2. JSON message body

Message types observed:
- `ping` / `pong` - Keepalive
- `ToolRequest` - Tool invocation from browser
- `Message` - General communication

### Lifecycle

```
Socket server listening for connections
Entering main message loop
Responding to ping
Chrome disconnected (EOF received)
Received shutdown signal
Shutting down chrome native host
```

### Logging

- Environment: `CLAUDE_LOG_LEVEL`
- Logger: `log4rs`
- Log file: `~/Library/Logs/Claude/chrome-native-host.log` (29 KB)

## Browser Registration

### Registered Browsers

Native messaging manifests installed for:

| Browser | Manifest Location |
|---------|-------------------|
| Google Chrome | `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/` |
| Chromium | `~/Library/Application Support/Chromium/NativeMessagingHosts/` |
| Brave Browser | `~/Library/Application Support/BraveSoftware/Brave-Browser/NativeMessagingHosts/` |
| Arc | `~/Library/Application Support/Arc/User Data/NativeMessagingHosts/` |
| Microsoft Edge | `~/Library/Application Support/Microsoft Edge/NativeMessagingHosts/` |

### Manifest

File: `com.anthropic.claude_browser_extension.json`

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

### Allowed Extension IDs

| Extension ID | Purpose |
|-------------|---------|
| `dihbgbndebgnbjfmelmegjepbnkhlgni` | Primary Claude extension |
| `fcoeoabgfenejglbffodgkkbkcdhcgfn` | Secondary/dev extension |
| `dngcpimnedloihjnnfngkgjoidhnaolf` | Tertiary/test extension |

## WebSocket Bridge

### Production
```
wss://bridge.claudeusercontent.com
```

### Staging
```
wss://bridge-staging.claudeusercontent.com
```

### Local Development
```
ws://localhost:8765
wss://localhost:8766
```

Force local bridge: Set `LOCAL_BRIDGE` environment variable.

## IPC Methods

### ChromeExtension API (claude.web)

| Method | Purpose |
|--------|---------|
| `isInstalled()` | Check if Chrome extension is installed |
| `installExtension()` | Trigger extension installation |
| `restartChrome()` | Restart Chrome to activate extension |

## UI Strings

| String | Context |
|--------|---------|
| "Login to Claude in Chrome" | Auth prompt |
| "Install Claude in Chrome" | Install prompt |
| "Make sure you are signed in to Claude in Chrome with the same account as Claude Desktop." | Auth instruction |
| "This allows Claude to work with websites directly in your browser. Only grant 'always allow' for sites you trust." | Permission explanation |
| "Install and restart Chrome" | Install button |
| "Chrome extension installed" | Success state |
| "Chrome needs to restart for the extension to take effect. Any open Chrome tabs will be restored after restarting." | Restart explanation |
| "Restart now" / "Later" | Restart options |

## Configuration

Setting in `claude_desktop_config.json`:
```json
{
  "preferences": {
    "chromeExtensionEnabled": true
  }
}
```

## MCP Bridge Flow

1. Browser extension needs to use an MCP tool
2. Extension sends `ToolRequest` via Native Messaging to `chrome-native-host`
3. `chrome-native-host` forwards to Claude Desktop via Unix domain socket
4. Claude Desktop routes to appropriate MCP server
5. Response flows back through the same chain
6. For real-time communication, WebSocket bridge at `bridge.claudeusercontent.com` is used

## Chrome Extension MCP Server

Package: `@ant/claude-for-chrome-mcp` (dependency in package.json)

This is a built-in MCP server that provides Chrome/browser integration tools to Claude, allowing it to:
- Work with websites directly in the browser
- Access web page content
- Interact with browser tabs

## Security Considerations

1. **Allowed origins**: Only 3 specific extension IDs are whitelisted
2. **Socket isolation**: Unix domain sockets are user-scoped (`/tmp/claude-mcp-browser-bridge-{user}/`)
3. **PID-based sockets**: Each socket includes the PID, preventing stale socket issues
4. **TLS bridge**: Production WebSocket bridge uses WSS (TLS-encrypted)
5. **Trust model**: "Only grant 'always allow' for sites you trust" warning
