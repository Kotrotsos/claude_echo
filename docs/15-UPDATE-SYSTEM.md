# Update System

## Architecture

Claude Desktop uses **Squirrel.framework** with **ShipIt** as the installation service for automatic updates.

```
Main Process (Auto-Updater Module)
    |
    | Check for updates
    v
https://downloads.claude.ai/releases/darwin/universal/RELEASES.json
    |
    | Download update bundle
    v
~/Library/Caches/com.anthropic.claudefordesktop.ShipIt/
    |
    | ShipIt service
    v
/Applications/Claude.app/ (replaced)
```

## Frameworks

| Framework | Purpose |
|-----------|---------|
| Squirrel.framework | Update orchestration (download, verify, install) |
| Mantle.framework | JSON model mapping for update metadata |
| ReactiveObjC.framework | Reactive event handling during updates |

## Update URL

```
https://downloads.claude.ai/releases/darwin/universal/RELEASES.json
```

## Update Flow

1. App checks for updates (manual or automatic)
2. Downloads `RELEASES.json` manifest
3. Compares current version against available
4. Downloads update bundle to ShipIt cache
5. ShipIt service moves old bundle to temp, installs new
6. App restarts (optional)

## Update States (IPC)

| Method | Purpose |
|--------|---------|
| `restartToUpdate()` | Restart to apply pending update |
| `onUpdaterState(callback)` | Listen for update state changes |

## UI Strings

| String | Context |
|--------|---------|
| "Check for Updates..." | Menu item |
| "Checking for Updates..." | In-progress state |
| "Downloading Update..." | Download state |
| "Update Available" | Update found |
| "No Update Available" | Up to date |
| "A new version is available. It will be downloaded and installed automatically." | Notification |
| "Version {version}" | Current version |
| "Version {currentVersion} -> {newVersion} Would you like to install this update?" | Upgrade prompt |
| "Install Update" | Install button |
| "Skip This Update" | Skip button |
| "Restart Now" | Restart button |
| "Restart to update to {updateVersion}" | Restart prompt |
| "You are running the latest version." | Up to date confirmation |
| "Last update attempt failed..." | Error state |
| "Failed to check for updates: {error}" | Error detail |
| "Updates disabled by admin" | Admin restriction |
| "Not now" / "Later" | Defer buttons |

## ShipIt Cache

**Location:** `~/Library/Caches/com.anthropic.claudefordesktop.ShipIt/`
**Size:** ~564 MB (includes staged update bundle)

Contents:
- `ShipItState.plist` - Current update state
- `update.XupPG4R/Claude.app/` - Staged update bundle
- `ShipIt_stderr.log` - Installation log (145 KB)

### ShipIt State

```plist
target: /Applications/Claude.app/
launchAfterInstallation: false
useUpdateBundleName: true
```

### Error Handling

From ShipIt logs:
- "App Still Running Error" - Update blocked by running instance
- Retries with backoff
- Logs to `ShipIt_stderr.log`

## Configuration

| Setting | Purpose |
|---------|---------|
| `DISABLE_AUTOUPDATER` | Environment variable to disable |
| Admin-managed | "Updates disabled by admin" |

## Download URLs

| URL | Content |
|-----|---------|
| `https://downloads.claude.ai/releases/darwin/universal/RELEASES.json` | Update manifest |
| `https://downloads.claude.ai/releases/darwin/universal/` | Update bundles |
| `https://downloads.claude.ai/claude-code-releases` | Claude Code CLI |
| `https://downloads.claude.ai/vms/linux/` | VM images for Cowork |

## Version Information

| Field | Current Value |
|-------|--------------|
| Current version | 1.1.4088 |
| Pending update | 1.1.4173 |
| Commit | 7e63fdb935ef758b2356a3d040ccd9176414cac7 |
| Build date | 2026-02-23T21:25:53.000Z |

## Squirrel Framework Details

Key capabilities:
- `sqrl_bundleVersion` - Bundle version tracking
- `sqrl_operatingSystemShortVersionString` - OS version detection
- `SQRLUpdate` - Update object model
- `updateBundleURL`, `updateURL` - Download sources
- `releaseName`, `releaseNotes`, `releaseDate` - Release metadata
- `launchAfterInstallation` - Post-install relaunch
- ZIP decompression for update bundles
