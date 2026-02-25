# IPC Channel Catalog

## IPC Protocol

All IPC uses a typed framework with UUID namespacing:
```
$eipc_message$_5daa3dfc-035e-4d92-b5fe-070076639f62_$_{namespace}_$_{class}_$_{method}
```

UUID `5daa3dfc-035e-4d92-b5fe-070076639f62` is unique to this app build.

## claude.web Namespace

### Auth
| Method | Type | Purpose |
|--------|------|---------|
| `doAuthInBrowser(url)` | invoke | Open OAuth flow in system browser |

### Account
| Method | Type | Purpose |
|--------|------|---------|
| `setAccountDetails(details)` | invoke | Set account info from web |

### Navigation
| Method | Type | Purpose |
|--------|------|---------|
| `onNavigate(callback)` | listen | Navigation requests |

### WindowControl
| Method | Type | Purpose |
|--------|------|---------|
| `resize(width, height, animate)` | invoke | Resize window |
| `focus()` | invoke | Focus window |
| `setThemeMode(mode)` | invoke | Set light/dark theme |
| `setIncognitoMode(enabled)` | invoke | Toggle incognito mode |

### WindowState
| Method | Type | Purpose |
|--------|------|---------|
| `getFullscreen()` | invoke | Get fullscreen state |
| `onFullscreenChanged(callback)` | listen | Fullscreen changes |
| `getVisibility()` | invoke | Get visibility state |
| `onVisibilityChanged(callback)` | listen | Visibility changes |

### BrowserNavigation
| Method | Type | Purpose |
|--------|------|---------|
| `goBack()` / `goForward()` | invoke | Browser navigation |
| `onNavigationState(callback)` | listen | Navigation state updates |
| `reportNavigationState(state)` | invoke | Report nav state |
| `requestMainMenuPopup()` | invoke | Open main menu |

### QuickEntry
| Method | Type | Purpose |
|--------|------|---------|
| `setRecentChats(chats, limit)` | invoke | Populate quick entry recent items |
| `onQuickEntrySubmit(callback)` | listen | Receive quick entry submissions |

### Toast
| Method | Type | Purpose |
|--------|------|---------|
| `onShowToast(callback)` | listen | Toast notifications |

### DesktopNotifications
| Method | Type | Purpose |
|--------|------|---------|
| `getAuthorizationStatus()` | invoke | Check notification permission |
| `requestAuthorization()` | invoke | Request notification permission |
| `showNotification(notification)` | invoke | Show notification |
| `openNotificationSettings()` | invoke | Open system settings |
| `onNotificationClicked(callback)` | listen | Notification click handler |

### FileSystem
| Method | Type | Purpose |
|--------|------|---------|
| `readLocalFile(path)` | invoke | Read file from disk |
| `writeLocalFile(path, data)` | invoke | Write file to disk |
| `writeFileDownloadAndOpen(name, data)` | invoke | Download and open file |
| `openLocalFile(path)` | invoke | Open file in default app |
| `showInFolder(path)` | invoke | Reveal in Finder |
| `browseFolder()` | invoke | Open folder picker |
| `getSystemPath(name)` | invoke | Get system path |
| `listFilesInFolder(path)` | invoke | List directory contents |
| `savePastedFile(data)` | invoke | Save pasted file |
| `whichApplication(name)` | invoke | Find application path |

### DeepLink
| Method | Type | Purpose |
|--------|------|---------|
| `onHandleDeepLink(callback)` | listen | Handle `claude://` deep links |

### AutoUpdater
| Method | Type | Purpose |
|--------|------|---------|
| `restartToUpdate()` | invoke | Restart for pending update |
| `onUpdaterState(callback)` | listen | Update state changes |

### ClaudeCode
| Method | Type | Purpose |
|--------|------|---------|
| `getStatus()` | invoke | Get Claude Code status |
| `prepare()` | invoke | Download/prepare Claude Code |
| `checkGitAvailable()` | invoke | Check git installation |

### ClaudeVM
| Method | Type | Purpose |
|--------|------|---------|
| `checkVirtualMachinePlatform()` | invoke | Check VM support |
| `enableVirtualMachinePlatform()` | invoke | Enable VM platform |
| `restartAfterVMPInstall()` | invoke | Restart after VM enable |
| `download()` | invoke | Download VM bundle |
| `startVM(config)` | invoke | Start a VM |
| `deleteAndReinstall()` | invoke | Reset VM |
| `getDownloadStatus()` | invoke | VM download status |
| `getRunningStatus()` | invoke | VM running status |
| `setYukonSilverConfig(config)` | invoke | Set VM config ("Yukon Silver") |
| `onDownloadProgress(callback)` | listen | Download progress |
| `onDownloadStatusChanged(callback)` | listen | Download status |
| `onRunningStatusChanged(callback)` | listen | Running status |
| `onStartupError(callback)` | listen | VM startup errors |
| `onApiReachability(callback)` | listen | API reachability from VM |

### ChromeExtension
| Method | Type | Purpose |
|--------|------|---------|
| `isInstalled()` | invoke | Check Chrome extension |
| `installExtension()` | invoke | Install extension |
| `restartChrome()` | invoke | Restart Chrome browser |

### Launch (Preview/Sandbox)
| Method | Type | Purpose |
|--------|------|---------|
| `isAvailable()` | sendSync | Check availability |
| `startFromConfig(config)` | invoke | Start preview server |
| `stopServer(server)` | invoke | Stop server |
| `showPreview()` / `hidePreview()` / `destroyPreview()` | invoke | Preview window |
| `navigatePreview(url)` | invoke | Navigate preview |
| `refreshPreview()` / `goBack()` / `goForward()` | invoke | Preview navigation |
| `capturePreviewScreenshot()` | invoke | Screenshot preview |
| `setPreviewViewport(viewport)` / `clearPreviewViewport()` | invoke | Viewport control |
| `setPreviewColorScheme(scheme)` | invoke | Color scheme |
| `toggleSelectionMode()` | invoke | Element selection |
| `onElementSelected(callback)` | listen | Element selection events |
| `getConfiguredServices()` | invoke | Get services |
| `onActiveServers(callback)` | listen | Server updates |
| `setAutoVerify(bool)` / `getAutoVerify()` | invoke | Auto-verify toggle |
| `getLogs(session)` | invoke | Get preview logs |
| `getPreviewUrl()` | invoke | Get URL |
| `onPreviewUrlChanged(callback)` | listen | URL changes |

### Resources
| Method | Type | Purpose |
|--------|------|---------|
| `fetchMentionOptions(query, context)` | invoke | Autocomplete mentions |
| `handleMentionSelect(mention)` | invoke | Handle mention selection |
| `setFocusedCwd(cwd)` | invoke | Set focused directory |

### OpenDocuments
| Method | Type | Purpose |
|--------|------|---------|
| `getOpenDocuments()` | invoke | List open documents |
| `readOpenDocumentAsBase64(doc)` | invoke | Read document content |

### AgentModeFeedback
| Method | Type | Purpose |
|--------|------|---------|
| `openFeedbackWindow()` | invoke | Open feedback form |
| `openFeedbackAndConfirmReinstall(info)` | invoke | Feedback + reinstall |

### LocalSessions (Claude Code)
| Method | Type | Purpose |
|--------|------|---------|
| `start(config)` | invoke | Start session |
| `stop(session)` | invoke | Stop session |
| `sendMessage(session, msg)` | invoke | Send message |
| `archive(session)` | invoke | Archive session |
| `getAll()` | invoke | List all sessions |
| `getSession(id)` | invoke | Get session by ID |
| `getTranscript(session)` | invoke | Get transcript |
| `getPlanForSession(session)` | invoke | Get plan |
| `setFocusedSession(session)` | invoke | Set focused session |
| `updateSession(session, update)` | invoke | Update session |
| `setVisibility(session, visible)` | invoke | Set visibility |
| `setModel(session, model)` | invoke | Change model |
| `setMcpServers(session, servers)` | invoke | Set MCP servers |
| `setPermissionMode(session, mode)` | invoke | Set permission mode |
| `getDetectedProjects()` | invoke | Detected projects |
| `getSupportedCommands()` | invoke | Available commands |
| `getInstalledEditors()` | invoke | Installed editors |
| `getDefaultPermissionMode()` | invoke | Default permissions |
| `openInEditor(session, file)` | invoke | Open in editor |
| `openInVSCode(session)` | invoke | Open in VS Code |
| `isVSCodeInstalled()` | invoke | Check VS Code |
| `startPty(session)` / `stopPty(session)` | invoke | Terminal PTY |
| `writePty(session, data)` | invoke | Write to PTY |
| `resizePty(session, cols, rows)` | invoke | Resize PTY |
| `getGitInfo(session)` / `getGitDiff(session)` | invoke | Git info |
| `commitAllChanges(session)` | invoke | Git commit |
| `createLocalPr(session, pr)` | invoke | Create PR |
| `generateLocalPrContent(session)` | invoke | Generate PR content |
| `isWorkingTreeDirty(session)` | invoke | Check dirty tree |
| `getPrChecks(session)` / `mergePr(session)` | invoke | PR management |
| `getLocalBranches(session)` | invoke | List branches |
| `reviewDiff(session)` | invoke | Review diff |
| `enableAutoMerge(session)` / `disableAutoMerge(session)` | invoke | Auto-merge |
| `ensureBranchPushed(session)` | invoke | Push branch |
| `checkGhAvailable()` / `installGh()` | invoke | GitHub CLI |
| `getSSHConfigs()` / `setSSHConfigs(configs)` | invoke | SSH configs |
| `testSSHConnection(config)` | invoke | Test SSH |
| `validateSSHPath(path)` | invoke | Validate SSH path |
| `ensureSSHConnected(config)` | invoke | Ensure connected |
| `listSSHDirectory(session, path)` | invoke | List SSH dir |
| `getTrustedSSHHosts()` / `setTrustedSSHHosts(hosts)` | invoke | SSH trust |
| `onSSHPasswordRequired(callback)` | listen | SSH password prompt |
| `respondToSSHPassword(session, password)` | invoke | SSH password response |
| `checkTrust(path)` / `saveTrust(path)` | invoke | Workspace trust |
| `checkRemoteTrust(remote)` | invoke | Remote trust |
| `getPermissionMode(session)` | invoke | Get permissions |
| `importCliSession(session)` | invoke | Import CLI session |
| `teleportToCloud(session, config)` | invoke | Migrate to cloud |
| `getTeleportReadiness(session)` | invoke | Check teleport ready |
| `setCiMonitorEnabled(session, enabled)` | invoke | CI monitoring |
| `onOnEvent(callback)` | listen | Session events |
| `onOnToolPermissionRequest(callback)` | listen | Tool permission requests |
| `respondToToolPermission(session, response)` | invoke | Permission response |

### LocalAgentModeSessions (Cowork)
| Method | Type | Purpose |
|--------|------|---------|
| `start(config)` / `stop(session)` | invoke | Session lifecycle |
| `sendMessage(session, msg)` / `archive(session)` | invoke | Communication |
| `getAll()` / `getSession(id)` / `getTranscript(session)` | invoke | Query |
| `getSessionsForScheduledTask(task)` | invoke | Task sessions |
| `setFocusedSession(session)` / `updateSession(session, update)` | invoke | Management |
| `setModel(session, model)` / `setMcpServers(session, servers)` | invoke | Config |
| `setDraftSessionFolders(session, folders)` | invoke | Draft folders |
| `getSupportedCommands()` / `syncSkills(session)` | invoke | Capabilities |
| `shareSession(session)` | invoke | Sharing |
| `addTrustedFolder(path)` / `removeTrustedFolder(path)` / `getTrustedFolders()` | invoke | Trust |
| `isFolderTrusted(path)` | invoke | Trust check |
| `mcpCallTool(session, tool, args)` | invoke | MCP tool call |
| `mcpListResources(session)` / `mcpReadResource(session, uri)` | invoke | MCP resources |
| `openOutputsDir(session)` | invoke | Open outputs |
| `respondDirectoryServers(session, response)` | invoke | Directory response |
| `onEvent(callback)` | listen | Events |
| `onToolPermissionRequest(callback)` | listen | Permissions |
| `respondToToolPermission(session, response)` | invoke | Permission response |
| `onCoworkFromMain(callback)` | listen | Main process events |
| `onRemoteSessionStart(callback)` | listen | Remote session start |

### CoworkSpaces
| Method | Type | Purpose |
|--------|------|---------|
| `getAllSpaces()` / `getSpace(id)` | invoke | Query spaces |
| `createSpace(space)` / `deleteSpace(id)` / `updateSpace(id, update)` | invoke | CRUD |
| `addProjectToSpace(space, project)` / `removeProjectFromSpace(space, project)` | invoke | Projects |
| `addFolderToSpace(space, folder)` / `removeFolderFromSpace(space, folder)` | invoke | Folders |
| `listFolderContents(folder)` / `readFileContents(file)` / `openFile(file)` | invoke | Files |
| `onSpaceEvent(callback)` | listen | Events |

### CoworkMemory
| Method | Type | Purpose |
|--------|------|---------|
| `readGlobalMemory()` | invoke | Read global memory |
| `writeGlobalMemory(memory)` | invoke | Write global memory |

### CoworkScheduledTasks
| Method | Type | Purpose |
|--------|------|---------|
| `getAllScheduledTasks()` | invoke | List tasks |
| `createScheduledTask(task)` / `updateScheduledTask(id, update)` | invoke | CRUD |
| `updateScheduledTaskStatus(id, status)` | invoke | Status update |
| `getScheduledTaskFileContent(task, file)` | invoke | Read task file |
| `updateScheduledTaskFileContent(task, file, content)` | invoke | Write task file |
| `removeApprovedPermission(task, permission)` | invoke | Remove permission |
| `onScheduledTaskEvent(callback)` | listen | Events |

### LocalSessionEnvironment
| Method | Type | Purpose |
|--------|------|---------|
| `get()` / `save(env)` | invoke | Environment config |

### LocalPlugins
| Method | Type | Purpose |
|--------|------|---------|
| `getPlugins()` | invoke | List plugins |
| `setPluginEnabled(id, enabled)` | invoke | Toggle plugin |
| `uploadPlugin(data)` / `deletePlugin(id)` | invoke | CRUD |
| `getDownloadedRemotePlugins()` / `syncRemotePlugins()` / `deleteRemotePlugin(id)` | invoke | Remote |
| `listSkillFiles()` | invoke | Skill files |

### CustomPlugins (Marketplace)
| Method | Type | Purpose |
|--------|------|---------|
| `listInstalledPlugins()` / `listAvailablePlugins()` | invoke | List |
| `installPlugin(id)` / `uninstallPlugin(id)` / `updatePlugin(id)` | invoke | CRUD |
| `listMarketplaces()` / `addMarketplace(url)` / `removeMarketplace(url)` / `refreshMarketplace(url)` | invoke | Marketplace |
| `listRemotePluginsPage(page)` / `getCachedCommands()` / `getInstallCounts()` | invoke | Discovery |
| `checkPluginHasLocalChanges(id)` | invoke | Change detection |
| `onInstallProgress(callback)` | listen | Progress |

## claude.settings Namespace

### AppConfig
| Method | Type | Purpose |
|--------|------|---------|
| `getAppConfig()` | invoke | Full app config |
| `setAppFeature(feature, value)` | invoke | Toggle feature |
| `setIsUsingBuiltInNodeForMcp(bool)` | invoke | MCP Node.js |
| `setIsDxtAutoUpdatesEnabled(bool)` | invoke | DXT auto-update |

### AppFeatures / AppPreferences
| Method | Type | Purpose |
|--------|------|---------|
| `getSupportedFeatures()` | invoke | Feature list |
| `getPreferences()` / `setPreference(key, value)` | invoke | Preferences |
| `onPreferencesChanged(callback)` | listen | Preference changes |
| `isStartupOnLoginEnabled()` / `setStartupOnLoginEnabled(bool)` | invoke | Auto-start |
| `isMenuBarEnabled()` / `setMenuBarEnabled(bool)` | invoke | Menu bar |

### GlobalShortcut
| Method | Type | Purpose |
|--------|------|---------|
| `getGlobalShortcut()` / `setGlobalShortcut(shortcut)` | invoke | Quick entry shortcut |
| `onGlobalShortcutChange(callback)` | listen | Shortcut changes |

### DesktopInfo
| Method | Type | Purpose |
|--------|------|---------|
| `getSystemInfo()` | invoke | System information |
| `showLogsInFileManager()` | invoke | Open log directory |

### FilePickers
| Method | Type | Purpose |
|--------|------|---------|
| `getFilePath()` / `getDirectoryPath()` | invoke | File/folder picker |

### Extensions (DXT)
| Method | Type | Purpose |
|--------|------|---------|
| `isExtensionsEnabled()` / `isDirectoryEnabled()` | invoke | Extension status |
| `isDesktopExtensionDirectoryEnabled()` / `isDesktopExtensionSignatureRequired()` | invoke | Directory/signing |
| `getExtensions()` / `getExtension(id)` / `getInstalledExtensionsWithState()` | invoke | Query |
| `getExtensionSettings(id)` / `setExtensionSettings(id, settings)` | invoke | Settings |
| `getExtensionVersion(id)` / `getExtensionVersions(id)` / `getIsUpdateAvailable(id)` | invoke | Versions |
| `getAvailableExtensionRuntimes()` / `getDirectoryUrl()` | invoke | Runtime info |
| `getManifestCompatibilityResult(manifest)` | invoke | Compatibility check |
| `installDxt(path)` / `installDxtFromDirectory(dir)` / `installDxtUnpacked(path)` | invoke | Install |
| `installExtensionFromPreview(preview)` / `previewExtensionInstallation(info)` | invoke | Preview install |
| `deleteExtension(id)` / `showInstallDxtDialog()` | invoke | Management |
| `handleDxtFile(path)` / `showExtensionInFolder(id)` | invoke | File handling |
| `openExtensionsFolder()` / `openExtensionSettingsFolder(id)` | invoke | Folders |
| `onExtensionsChanged(callback)` | listen | Extension changes |
| `onExtensionSettingsChanged(callback)` | listen | Settings changes |
| `onExtensionDownloadProgress(callback)` | listen | Download progress |

### MCP
| Method | Type | Purpose |
|--------|------|---------|
| `getMcpServersConfig()` / `getMcpServersConfigWithStatus()` | invoke | Config |
| `setMcpServerConfigs(configs)` | invoke | Set configs |
| `isLocalDevMcpEnabled()` | invoke | Dev MCP |
| `revealConfig()` / `revealLogs()` / `revealServerLog(server)` | invoke | Files |
| `onMcpConfigChange()` / `onMcpStatusChanged()` | listen | Changes |
| `onRevealMcpServerSettingsRequested(callback)` | listen | Settings reveal |

### SSH
| Method | Type | Purpose |
|--------|------|---------|
| `getSSHConfigs()` / `setSSHConfigs(configs)` | invoke | SSH config |
| `testSSHConnection(config)` | invoke | Test connection |

## claude.internal.ui Namespace

### MainWindowTitleBar
| Method | Type | Purpose |
|--------|------|---------|
| `isClaudeCurrentlyHealthy()` | invoke | Health check |
| `requestMainMenuPopup()` | invoke | Open menu |
| `requestReloadMainView()` | invoke | Reload webview |
| `titleBarReady()` | invoke | Signal ready |
| `showLoadError(error)` / `hideLoadError()` | send | Error overlay |
| `updateTitleBar(title)` | send | Update title |

### QuickWindow
| Method | Type | Purpose |
|--------|------|---------|
| `requestDismiss(text)` | invoke | Submit/dismiss |
| `requestDismissWithPayload(payload)` | invoke | Submit structured |
| `requestSkooch(width, height)` | invoke | Resize window |

### AboutWindow
| Method | Type | Purpose |
|--------|------|---------|
| `getAppName()` | invoke | App name |
| `getBuildProps()` | invoke | Build info |
| `getSupport()` | invoke | Support URL |
| `openHelp()` | invoke | Help docs |

## claude.hybrid Namespace

### DesktopIntl
| Method | Type | Purpose |
|--------|------|---------|
| `getInitialLocale()` | sendSync | Initial locale |
| `requestLocaleChange(locale)` | invoke | Change locale |
| `onLocaleChanged(callback)` | listen | Locale changes |

## claude.officeAddin Namespace

| Method | Type | Purpose |
|--------|------|---------|
| `getConnectedFiles(session)` | invoke | Connected Office files |
| `isFeatureEnabled()` | invoke | Feature flag |
| `focusFile(file)` / `selectFile(file)` | invoke | File focus |
| `updateActiveConversationSummary(summary)` | invoke | Summary update |
| `onFileAdded` / `onFileRemoved` / `onFileStateChanged` | listen | File events |
| `onConnectedFilesState` / `onAddinNeedsContext` | listen | State events |

## claude.skills Namespace

| Method | Type | Purpose |
|--------|------|---------|
| `onPreviewSkillFile(callback)` | listen | Skill file preview |

## MCP Direct IPC (Non-eipc)

| Channel | Purpose |
|---------|---------|
| `list-mcp-servers` | List available MCP servers |
| `connect-to-mcp-server` | Connect to specific server |
| `mcp-server-connected` | Server connected (posts MessagePort) |
| `request-open-mcp-settings` | Open MCP settings |
| `mcp-server-auto-reconnect` | Auto-reconnect trigger |

## Echo IPC (78 channels)

See [09-ECHO-FEATURE.md](09-ECHO-FEATURE.md) for the complete Echo IPC catalog.
