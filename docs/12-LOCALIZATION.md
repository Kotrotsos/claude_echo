# Localization and UI Strings

## Localization Architecture

Two-layer system:
1. **Electron-layer strings** (JSON files, react-intl/FormatJS) - 216 strings
2. **Swift native strings** (.lproj/Localizable.strings) - 37 strings per locale

String keys are obfuscated hashes (e.g., `EfdnINFnIz` for "File").

## Active Translations

| Locale | Electron JSON | Swift .lproj |
|--------|--------------|-------------|
| English (US) | en-US.json | en.lproj |
| German | de-DE.json | de-DE.lproj |
| Spanish (Latin America) | es-419.json | es-419.lproj |
| Spanish (Spain) | es-ES.json | es-ES.lproj |
| French | fr-FR.json | fr-FR.lproj |
| Hindi | hi-IN.json | hi-IN.lproj |
| Indonesian | id-ID.json | id-ID.lproj |
| Italian | it-IT.json | it-IT.lproj |
| Japanese | ja-JP.json | ja-JP.lproj |
| Korean | ko-KR.json | ko-KR.lproj |
| Portuguese (Brazil) | pt-BR.json | pt-BR.lproj |

## Pseudo-Locales (Testing)

| File | Type | Purpose |
|------|------|---------|
| en-XA.json | Accented English | Tests non-ASCII character rendering. Example: "Actual Size" -> `[Ȧƈŧŭŭȧȧŀ Şīẑḗḗ]` |
| en-XB.json | BiDi/RTL | Tests right-to-left rendering. Uses Unicode RTL override chars. |
| xx-AC.json | ALL CAPS | Verifies all strings go through i18n. Example: `"ACTUAL SIZE"` |
| xx-HA.json | Source-tagged | Identifies string source layer. Example: `"[javascript]Actual Size"` |
| xx-LS.json | Long strings | Tests UI overflow with 25 trailing S chars. Example: `"Actual SizeSSSSSSSSSSSSSSSSSSSSSSSSS"` |

## Empty Locale Stubs (55+)

Ready for future translations: af, am, ar, bg, bn, ca, cs, da, de, el, en_GB, es, es_419, et, fa, fi, fil, fr, gu, he, hi, hr, hu, id, it, ja, kn, ko, lt, lv, ml, mr, ms, nb, nl, pl, pt_BR, pt_PT, ro, ru, sk, sl, sr, sv, sw, ta, te, th, tr, uk, ur, vi, zh_CN, zh_TW

## Complete English UI Strings

### Menu Bar
- File, Edit, View, Window, Help, Developer, Debug, Code

### Edit Menu
- Cut, Copy, Paste, Undo, Redo, Select All, Look Up, Find, Find in page, Copy Image, Copy URL, Add to dictionary

### View Menu
- Actual Size, Zoom In, Zoom Out, Reload, Reload This Page, Refresh, Forward, Back

### Application Menu
- About Claude, Settings..., Quit, Exit, Show Main Window, Show App, New Conversation, Open Settings

### Update System
- Check for Updates..., Checking for Updates..., Downloading Update..., Update Available, No Update Available
- "A new version is available. It will be downloaded and installed automatically."
- "Version {version}"
- "Version {currentVersion} -> {newVersion} Would you like to install this update?"
- Install Update, Skip This Update, Restart Now
- "Restart to update to {updateVersion}"
- "You are running the latest version."
- "Last update attempt failed..."
- "Failed to check for updates: {error}"
- "Updates disabled by admin"
- Not now, Later, Copied version to clipboard

### Extension System
- Extensions, Install Extension..., Install Unpacked Extension..., Select extension, Select Extension Folder
- Open Extensions Folder..., Open Extension Settings Folder..., Install, Preview
- "Install Extension?", "Do you want to install {extensionName}?"
- "This desktop extension will be installed on your computer and made available to Claude."
- "This desktop extension will be installed on your computer. In order to install this extension we need to fetch a few dependencies. This may take a few minutes."
- Extension installation failed, Failed to install extension
- "The extension could not be installed due to the following error: {errorMessage}"
- "No manifest.json found in extension file"
- "This extension requires a valid signature"
- "Extension {extensionId} is blocked by a security blocklist: {reason}"
- Blocked Extensions Removed, "The extension directory has been disabled on your computer."
- "Organization Extension Update Available"
- "The extension {extensionName} {organizationText} has an update available."

### Chrome Integration
- Login to Claude in Chrome, Install Claude in Chrome
- "Make sure you are signed in to Claude in Chrome with the same account as Claude Desktop."
- "This allows Claude to work with websites directly in your browser. Only grant 'always allow' for sites you trust."
- Install and restart Chrome, Chrome extension installed
- "Chrome needs to restart for the extension to take effect. Any open Chrome tabs will be restored after restarting."

### Cowork/VM System
- Delete Cowork VM Sessions and Restart..., Delete VM Sessions and Restart, Delete and Restart
- Delete VM Bundle and Restart, Delete Cowork VM Bundle and Restart...
- Enable Cowork VM Debug Logging
- "This will stop any running VM sessions, delete all local agent mode session data, and restart the app."
- "This will stop any running VM sessions, delete the VM bundle files, and restart the app."
- Error deleting VM sessions, Error deleting VM bundle
- Reinstall workspace, Submit Feedback and Reinstall Workspace, Skip feedback and reinstall

### MCP System
- Open MCP Log File..., Open MCP Log File, Reload MCP Configuration
- MCP Configuration Reload Failed
- "Failed to reload MCP configuration. Please check the logs for more details."

### Skill Files
- Skill file error, Skill file not found, Skill file too large (max 30 MB)
- Cannot open skill, Failed to open skill file
- "Claude is not ready to handle skill files."

### Feedback
- Submit Feedback, Submit Feedback - Claude
- "Would you like to submit your issue with debug logs?"
- Attach logs, Do not attach logs

### Developer Tools
- Show Dev Tools, Show All Dev Tools, View Process Logs
- Show Logs in Finder/Explorer/File Manager
- Error accessing logs, Record Net Log (30s)
- Enable Developer Mode, "Developer mode allows access to developer tools and debugging features."
- Open App Config File..., Open Developer Config File...

### Reset/Cache
- Reset Application Data, Reset App Data..., Reset, Reset complete
- "This will delete all application data including settings, cache, and login information."
- Clear Cache and Restart, Cache cleared successfully

### Microphone/Dictation
- Claude needs microphone permission
- "You've used {key} to speak to Claude, but Claude needs microphone permission."
- "You'll need to grant Claude access to your microphone in System Settings."
- "Claude Nest has been restricted from accessing the microphone by a system administrator"
- "Or, you can turn off Claude's dictation feature to avoid seeing this message."

### System Tray
- "Claude runs in the Notification Area"
- "Claude runs in the background even when you close the window."

### General
- "What can I help you with today?"
- OK, Cancel, Error, Unknown error, Restart, Restart Required
- "Couldn't connect to Claude", "Check your network connection"
- "You are not logged in. Please log in to access the extensions directory."
- Disable Hardware Acceleration, "This feature requires macOS 13.0/14.0 or higher"
- Copy Installation ID, Open Documentation, Get Support, Troubleshooting
- Load Remote Claude.ai, Load Local Claude.ai
- App Features, Prototypes

## Swift Native UI Strings (Quick Entry)

- "What can I help you with today?"
- "Keep chatting with Claude about..."
- "Speak to Claude, then press [key]"
- "Not currently connected to claude.ai"
- "Quick access prompts must be at least 3 characters"
- "Quickly share content with Claude"
- New Chat, Recent, Send, Continue, Cancel, Remove
- "Open in main window", "Send to new chat"
- "Attach a file", "Take a screenshot", "Drag to take a screenshot"
- "Click or drag to take a screenshot", "Send a screenshot of"
- "Turn on file sharing", "Turn on screenshots"
- "Needs additional permission", "Not now"
- "Claude needs Accessibility access so you can attach files"
- "Claude needs Screen Capture access so you can share screenshots"
- "Open System Settings and enable Accessibility access for Claude."
- "Open System Settings and enable Screen Capture access for Claude."
- "Screen Recording Permission Required"
- **"To capture screenshots, Clod needs permission to record your screen."** (TYPO: "Clod" instead of "Claude")
- "Transcribing...", "Pasted Image"
- "Finishing up", "Cowork is taking a moment to cleanly exit."
- "to stop", "to stop.", "from Claude"

## Notable Finding

The string "To capture screenshots, Clod needs permission to record your screen." appears in all 11 translations with the "Clod" typo, suggesting it was never caught during localization review. This may be intentional, as "Clod" appears to be an internal codename (see `default.clod` personality file).
