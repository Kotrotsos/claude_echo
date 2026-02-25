# Extensions and Plugins

## Overview

Claude Desktop supports three extension systems:
1. **DXT (Desktop Extensions)** - Signed package format with manifest
2. **Local Plugins** - User-uploaded skill files
3. **Custom Plugins (Marketplace)** - Git-based marketplace system

## DXT (Desktop Extensions)

### File Format

DXT files use the `.dxt` extension and contain:
- `manifest.json` - Extension metadata and configuration
- Extension code and assets
- Digital signature (required for non-dev installs)

Additionally, `.mcpb` files are supported as a variant (MCP Bundle).

### Document Types (Info.plist)

```xml
<dict>
    <key>CFBundleTypeName</key><string>Desktop Extension</string>
    <key>CFBundleTypeRole</key><string>Viewer</string>
    <key>CFBundleTypeExtensions</key>
    <array>
        <string>dxt</string>
        <string>mcpb</string>
    </array>
    <key>CFBundleTypeIconFile</key><string>dxt.icns</string>
</dict>
<dict>
    <key>CFBundleTypeName</key><string>Skill File</string>
    <key>CFBundleTypeRole</key><string>Viewer</string>
    <key>CFBundleTypeExtensions</key>
    <array>
        <string>skill</string>
    </array>
</dict>
```

### IPC API

| Method | Purpose |
|--------|---------|
| `isExtensionsEnabled()` | Check if extensions system is on |
| `isDirectoryEnabled()` | Check if extension directory is enabled |
| `isDesktopExtensionDirectoryEnabled()` | Directory enabled |
| `isDesktopExtensionSignatureRequired()` | Signature requirement |
| `getExtensions()` | List all extensions |
| `getExtension(id)` | Get specific extension |
| `getInstalledExtensionsWithState()` | Extensions with status |
| `getExtensionSettings(id)` / `setExtensionSettings(id, settings)` | Per-extension settings |
| `getExtensionVersion(id)` / `getExtensionVersions(id)` | Version info |
| `getIsUpdateAvailable(id)` | Check for updates |
| `getAvailableExtensionRuntimes()` | Available runtimes |
| `getDirectoryUrl()` | Extension directory URL |
| `getManifestCompatibilityResult(manifest)` | Compatibility check |
| `installDxt(path)` | Install from .dxt file |
| `installDxtFromDirectory(dir)` | Install from directory |
| `installDxtUnpacked(path)` | Install unpacked extension |
| `installExtensionFromPreview(preview)` | Install from preview |
| `previewExtensionInstallation(info)` | Preview before install |
| `deleteExtension(id)` | Uninstall extension |
| `showInstallDxtDialog()` | File picker dialog |
| `handleDxtFile(path)` | Handle .dxt file open |
| `showExtensionInFolder(id)` | Reveal in Finder |
| `openExtensionsFolder()` | Open extensions directory |
| `openExtensionSettingsFolder(id)` | Open extension settings |

### Security

- **Signature verification**: "This extension requires a valid signature"
- **Blocklist**: Per-organization blocklists (`extensions-blocklist.json`)
  - "Extension {extensionId} is blocked by a security blocklist: {reason}"
  - "Blocked Extensions Removed"
- **Allowlist**: Per-organization allowlists (`dxt:allowlistEnabled`)
- **Auto-updates**: Configurable via `isDxtAutoUpdatesEnabled`
- **Max size**: `dxtMaxTotalSizeMB` configuration
- **Dependencies**: "This desktop extension will be installed on your computer. In order to install this extension we need to fetch a few dependencies."

### Organization Management

- Organization extension updates: "The extension {extensionName} {organizationText} has an update available."
- Organization text: "from your organization" or "from {orgName}"
- Per-org allowlist/blocklist in `config.json`

### UI Strings

- Install dialog: "Do you want to install {extensionName}?"
- Install description: "This desktop extension will be installed on your computer and made available to Claude."
- Error: "The extension could not be installed due to the following error: {errorMessage}"
- Manifest error: "No manifest.json found in extension file"
- Preview: "The extension could not be previewed due to the following error."
- Directory disabled: "The extension directory has been disabled on your computer."

## Skill Files

### Format

`.skill` extension, max 30 MB per file.

### Management

- Skills sync every 10 minutes (from logs: "SkillsPlugin syncs every 10 minutes, managing 15 enabled skills")
- Server-side skill API: `/v1/skills?beta=true`
- Local skill files: `listSkillFiles()`
- Sync within sessions: `syncSkills(session)`

### Errors

- "Skill file error"
- "Skill file not found" / "The skill file could not be found."
- "Skill file too large" / "Skill file is too large. Maximum size is 30 MB."
- "Cannot open skill" / "Failed to open skill file."
- "Claude is not ready to handle skill files. Try again after the app has fully loaded."

## Custom Plugins (Marketplace)

### IPC API

| Method | Purpose |
|--------|---------|
| `listInstalledPlugins()` | List installed plugins |
| `listAvailablePlugins()` | Browse available plugins |
| `installPlugin(id)` | Install plugin |
| `uninstallPlugin(id)` | Uninstall plugin |
| `updatePlugin(id)` | Update plugin |
| `listMarketplaces()` | List marketplace sources |
| `addMarketplace(url)` | Add marketplace URL |
| `removeMarketplace(url)` | Remove marketplace |
| `refreshMarketplace(url)` | Refresh marketplace cache |
| `listRemotePluginsPage(page)` | Paginated remote listing |
| `getCachedCommands()` | Cached command list |
| `getInstallCounts()` | Install popularity |
| `checkPluginHasLocalChanges(id)` | Local change detection |
| `onInstallProgress(callback)` | Installation progress |

### Architecture

- Git-based marketplace system
- Paginated browsing with install counts
- Local change detection for modified plugins
- Remote plugin syncing: `syncRemotePlugins()`, `getDownloadedRemotePlugins()`

## Local Plugins

### IPC API

| Method | Purpose |
|--------|---------|
| `getPlugins()` | List all plugins |
| `setPluginEnabled(id, enabled)` | Toggle plugin |
| `uploadPlugin(data)` | Upload new plugin |
| `deletePlugin(id)` | Delete plugin |
| `getDownloadedRemotePlugins()` | Downloaded remote |
| `syncRemotePlugins()` | Sync with remote |
| `deleteRemotePlugin(id)` | Delete remote |
| `listSkillFiles()` | List skill files |

## Menu Items

| Menu Item | Purpose |
|-----------|---------|
| "Extensions" | Extension management submenu |
| "Install Extension..." | Install .dxt file |
| "Install Unpacked Extension..." | Install from directory |
| "Open Extensions Folder..." | Reveal extensions directory |
| "Open Extension Settings Folder..." | Extension settings |

## DXT Registry

Package: `@ant/dxt-registry` (dev dependency)
Used for extension discovery, validation, and registry management.
