# Cowork VM System

## Overview

"Cowork" is the internal name for Claude's sandboxed agent execution environment. It runs a full Linux VM using Apple's Virtualization.framework, providing isolated code execution with controlled network access.

## Architecture

```
+------------------------------------------------------------+
| Claude Desktop (Host - macOS)                               |
|                                                             |
|  CoworkVMProcess (Electron main process)                    |
|  CoworkVMManager (Swift addon)                              |
|  CoworkVMRPCClient (Swift addon)                            |
|       |                                                     |
|       | vsock (CID=2, port=51234)                          |
|       |                                                     |
|  +--------------------------------------------------+      |
|  | macOS Virtualization.framework                     |      |
|  |                                                    |      |
|  | +----------------------------------------------+  |      |
|  | | Ubuntu 22.04.5 LTS (Guest VM)                |  |      |
|  | |                                              |  |      |
|  | | claude-ssh (Go daemon)                       |  |      |
|  | |   JSON-RPC over rpc.sock                     |  |      |
|  | |   Process spawning/management                |  |      |
|  | |   File operations                            |  |      |
|  | |                                              |  |      |
|  | | sandbox-helper                               |  |      |
|  | |   Domain allowlisting                        |  |      |
|  | |   MITM proxy (Coworkd MITM Proxy)           |  |      |
|  | |                                              |  |      |
|  | | User isolation                               |  |      |
|  | |   Ephemeral users per session                |  |      |
|  | |   cgroup process control                     |  |      |
|  | +----------------------------------------------+  |      |
|  |                                                    |      |
|  | Network: GvisorNetworkAttachment                   |      |
|  | Storage: virtio + 9p/virtiofs                      |      |
|  | Console: /dev/hvc0 (hypervisor console)            |      |
|  +--------------------------------------------------+      |
+------------------------------------------------------------+
```

## Boot Images

| File | Size | Architecture | Format |
|------|------|-------------|--------|
| `smol-bin.arm64.img` | 10 MB | ARM64 | exFAT filesystem |
| `smol-bin.x64.img` | 11 MB | x86_64 | exFAT filesystem |

These are bootable disk images containing:
- Linux kernel (2.6.39+ compatible)
- `claude-ssh` Go daemon (embedded)
- Standard Linux utilities: bash, useradd, userdel, groupadd, mkfs.ext4, e2fsck, modprobe, systemctl
- Virtio drivers for I/O
- 9p/virtiofs for filesystem sharing with host
- vsock for host-guest communication

## VM Bundles (Runtime)

Location: `~/Library/Application Support/Claude/vm_bundles/`
Size: **8.4 GB** total

Contents:
- `claudevm.bundle` - Main VM bundle
- `warm/` - Pre-warmed VM instances for fast startup

## Communication Protocol

### Host -> Guest: vsock

- CID: 2
- Port: 51234
- Protocol: JSON-RPC

### Guest Internal: Unix Sockets

- Path: `rpc.sock`
- Protocol: JSON-RPC
- Auth: `CLAUDE_RPC_TOKEN` environment variable

### RPC Methods

```
Process management:
  process.spawn     - Spawn new process
  process.writeStdin - Write to process stdin
  process.streamOutput - Stream process output

File operations:
  (via claude-ssh internal handlers)

Network:
  apiReachability   - Check API connectivity
  web-fetch         - Fetch web resources
  FetchAndDecompress - Download and extract
```

## Network Isolation

### MITM Proxy

The VM runs a `Coworkd MITM Proxy` that:
- Intercepts all outgoing HTTP/HTTPS traffic
- Enforces domain allowlisting (`allowedDomains`)
- Blocks unauthorized domains: "Domain not allowed"
- Generates ephemeral CA certificates (valid until 2027-02-24)
- Injects trusted CA certificates from host keychains

### Networking Stack

- `GvisorNetworkAttachment` - gVisor-based sandboxed networking
- `vmnet.framework` - macOS virtual networking (weak-linked)
- Static IP: `192.168.64.11/24` (`staticIPAssignment`)
- SOCKS5 proxy support
- Connects to `.anthropic.com` with `anthropic-beta` header

## User Session Isolation

Each VM session gets an ephemeral user:
- Created via `useradd` with unique names (e.g., `sharp-bold-babbage`, `sweet-awesome-turing`)
- Home directory: `/home/{username}`
- Environment: `HOME=/home/{username}`, `USER={username}`
- Process isolation via cgroups (`cgroup.procs`, `cgroup.subtree_control`)
- Cleanup via `userdel` when session ends

From logs: 36 recovered sandboxed users observed in a single session.

## VM Management IPC

| Method | Purpose |
|--------|---------|
| `checkVirtualMachinePlatform()` | Verify Virtualization.framework support |
| `enableVirtualMachinePlatform()` | Enable VM platform |
| `download()` | Download VM bundle |
| `startVM(config)` | Start VM with configuration |
| `deleteAndReinstall()` | Reset VM |
| `getDownloadStatus()` | Download progress |
| `getRunningStatus()` | VM running state |
| `setYukonSilverConfig(config)` | Set VM config ("Yukon Silver" codename) |

## YukonSilver Configuration

Remote configuration for VM behavior:

| Setting | Purpose |
|---------|---------|
| `autoDownloadInBackground` | Pre-download VM bundle |
| `autoStartOnUserIntent` | Start VM when user needs it |
| `memoryGB` | Base VM memory allocation |
| `mcpToolTimeoutMs` | MCP tool timeout |
| `defaultSubagentModel` | Default model for sub-agents |
| `maxThinkingTokens` | Token limit for thinking |
| `useCoworkOauth` | Use Cowork OAuth flow |
| `enableAdditionalDirectoriesClaudeMd` | Additional CLAUDE.md dirs |
| `effort` | Effort level setting |
| `memoryBalloon.enabled` | Dynamic memory management |
| `memoryBalloon.overrides.maxGB` | Maximum memory |
| `memoryBalloon.overrides.baselineGB` | Baseline memory |
| `memoryBalloon.overrides.minGB` | Minimum memory |

## Cowork Features

### Spaces (Folder Management)
```
getAllSpaces() / getSpace(id)
createSpace(space) / deleteSpace(id) / updateSpace(id, update)
addProjectToSpace / removeProjectFromSpace
addFolderToSpace / removeFolderFromSpace
listFolderContents / readFileContents / openFile
```

### Scheduled Tasks (Cron)
```
getAllScheduledTasks()
createScheduledTask(task) / updateScheduledTask(id, update)
updateScheduledTaskStatus(id, status)
getScheduledTaskFileContent / updateScheduledTaskFileContent
removeApprovedPermission(task, permission)
```

### Global Memory
```
readGlobalMemory()
writeGlobalMemory(memory)
```

### Agent Mode Sessions
Cowork sessions support:
- MCP tool calling within the VM
- Resource listing and reading
- Skill syncing
- Session sharing
- Trusted folder management
- Output directory access

## Debug Features

| Feature | Control |
|---------|---------|
| VM debug logging | `COWORK_VM_DEBUG` env var |
| Debug window show/hide | `vmShowDebugWindow` / `vmHideDebugWindow` |
| VM Swift logs | `~/Library/Logs/Claude/cowork_vm_swift.log` |
| VM Node logs | `~/Library/Logs/Claude/cowork_vm_node.log` |
| Coworkd daemon logs | `~/Library/Logs/Claude/coworkd.log` |
| Delete VM sessions | Menu: "Delete Cowork VM Sessions and Restart..." |
| Delete VM bundle | Menu: "Delete Cowork VM Bundle and Restart..." |
| Reinstall workspace | Menu: "Reinstall workspace" |

## Security Model

1. **Process isolation**: Each session runs as a separate Linux user with cgroup controls
2. **Network isolation**: MITM proxy with domain allowlisting blocks unauthorized traffic
3. **Filesystem isolation**: virtio/9p filesystem sharing with controlled mount points
4. **Auth isolation**: RPC token (`CLAUDE_RPC_TOKEN`) required for daemon communication
5. **Entitlement disclaiming**: Host processes spawned through `disclaimer` binary to strip macOS entitlements
6. **Certificate control**: Ephemeral CA certificates for MITM, host CA trust injection
