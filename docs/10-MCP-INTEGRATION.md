# MCP (Model Context Protocol) Integration

## Overview

Claude Desktop implements MCP as a first-class feature, allowing Claude to connect to external tool servers. The app supports both stdio-based and in-process Node.js MCP servers, with a dedicated runtime worker, configuration management, and Chrome extension bridge.

## MCP SDK

- Package: `@modelcontextprotocol/sdk` v1.26.0
- MCPB (MCP Bundle): `@anthropic-ai/mcpb` v2.1.2

## Server Configuration

Location: `~/Library/Application Support/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "server-name": {
      "command": "/path/to/server",
      "args": ["--flag"],
      "env": { "KEY": "value" }
    }
  }
}
```

Sensitive fields in `user_config` are encrypted via `electron.safeStorage`.

## MCP Runtime Worker

File: `.vite/build/mcp-runtime/nodeHost.js` (3.6 KB, 129 lines)

### Architecture

```
Main Process
    |
    | parentPort (MessagePort)
    |
Worker Thread (nodeHost.js)
    |
    | Dynamic import: import(pathToFileURL(absolutePath))
    |
MCP Server Entry Point
```

### Message Protocol

| Direction | Type | Purpose |
|-----------|------|---------|
| Main -> Worker | `init` | Initialize with MessagePort |
| Main -> Worker | `stdin` | Forward stdin data to server |
| Worker -> Main | `stdout` | Server stdout output |
| Worker -> Main | `stderr` | Server stderr output |

### Behavior

1. Receives `init` message with MessagePort from parent
2. Redirects `process.stdout` and `process.stderr` through the port
3. Creates synthetic `process.stdin` (Readable stream) fed by `stdin` messages
4. Dynamically imports MCP server entry point
5. Clears require cache before import for fresh loads
6. Handles SIGTERM/SIGINT for clean shutdown

## IPC Channels

### Settings API (`claude.settings.MCP`)

| Method | Purpose |
|--------|---------|
| `getMcpServersConfig()` | Get raw server configuration |
| `getMcpServersConfigWithStatus()` | Config with connection status |
| `setMcpServerConfigs(configs)` | Update server configs |
| `isLocalDevMcpEnabled()` | Check if dev MCP is enabled |
| `revealConfig()` | Open config file in editor |
| `revealLogs()` | Open MCP log directory |
| `revealServerLog(server)` | Open specific server log |
| `onMcpConfigChange()` | Listen for config changes |
| `onMcpStatusChanged()` | Listen for status changes |
| `onRevealMcpServerSettingsRequested(callback)` | Settings reveal request |

### Direct IPC (Non-eipc)

| Channel | Purpose |
|---------|---------|
| `list-mcp-servers` | List available MCP servers |
| `connect-to-mcp-server` | Connect to specific server |
| `mcp-server-connected` | Server connected (posts MessagePort to window) |
| `request-open-mcp-settings` | Request MCP settings UI |
| `mcp-server-auto-reconnect` | Auto-reconnect trigger |

### Cowork MCP (VM-based)

| Method | Purpose |
|--------|---------|
| `mcpCallTool(session, tool, args)` | Call tool in VM session |
| `mcpListResources(session)` | List resources in VM |
| `mcpReadResource(session, uri)` | Read resource in VM |

## Chrome Extension MCP Bridge

The browser extension communicates with desktop MCP servers via:

### Production
- WebSocket: `wss://bridge.claudeusercontent.com`

### Staging
- WebSocket: `wss://bridge-staging.claudeusercontent.com`

### Local Development
- WebSocket: `ws://localhost:8765` / `wss://localhost:8766`
- Force local: `LOCAL_BRIDGE` environment variable

### Native Messaging Flow
```
Chrome Extension
    |
    | Chrome Native Messaging (stdin/stdout JSON)
    |
chrome-native-host (Rust binary)
    |
    | Unix Domain Socket (/tmp/claude-mcp-browser-bridge-{user}/{pid}.sock)
    |
Claude Desktop Main Process
    |
    | MCP Protocol
    |
MCP Servers
```

## Log Files

| File | Purpose |
|------|---------|
| `~/Library/Logs/Claude/mcp.log` | MCP framework logs (1.4 MB) |
| `~/Library/Logs/Claude/mcp-server-*.log` | Per-server logs |

## Built-in Node.js for MCP

The app can use its bundled Node.js for MCP servers:
- Setting: `isUsingBuiltInNodeForMcp`
- IPC: `setIsUsingBuiltInNodeForMcp(bool)`
- This avoids requiring users to install Node.js separately

## MCP Tool Timeout

Configurable via YukonSilver config: `mcpToolTimeoutMs`

## Features

1. **Server Auto-Reconnect**: Automatic reconnection when servers disconnect
2. **MessagePort Transfer**: Connected servers communicate via transferred MessagePorts for efficient data flow
3. **Config Hot Reload**: `Reload MCP Configuration` menu item for live config changes
4. **Per-Server Logging**: Individual log files for each configured server
5. **Status Monitoring**: Real-time connection status for each server
6. **Encrypted Secrets**: Sensitive config fields encrypted via Electron safeStorage
7. **DXT MCP Servers**: Desktop extensions can provide MCP servers
8. **VM MCP Access**: Cowork sessions can access MCP tools within the sandbox
