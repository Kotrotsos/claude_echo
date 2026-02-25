# App Bundle Structure

## Top-Level Layout

```
/Applications/Claude.app/
  Contents/
    Info.plist                    # App metadata (4.5 KB)
    PkgInfo                       # "APPL????" (8 bytes)
    CodeResources                 # Code signing manifest (2.6 KB)
    _CodeSignature/
      CodeResources               # Duplicate for verification
    MacOS/
      Claude                      # Main executable (Mach-O universal)
    Frameworks/
      Electron Framework.framework/   # Chromium 144 + Node.js
      Squirrel.framework/             # Auto-update (GitHub Squirrel)
      Mantle.framework/               # JSON model mapping (Squirrel dep)
      ReactiveObjC.framework/         # Reactive programming (Squirrel dep)
      Claude Helper.app/              # Main helper process
      Claude Helper (GPU).app/        # GPU acceleration
      Claude Helper (Renderer).app/   # Web content rendering
      Claude Helper (Plugin).app/     # Extension sandboxing
    Helpers/
      chrome-native-host          # Browser extension bridge (Rust, 2.1 MB)
      disclaimer                  # Entitlement disclaiming (C, 136 KB)
    Resources/
      app.asar                    # Electron app archive (13.8 MB)
      app.asar.unpacked/         # Native modules too large for asar
      Assets.car                  # Compiled asset catalog (1.9 MB)
      default.clod                # Default personality (ZIP, 98 KB)
      electron.icns               # App icon (1.1 MB)
      smol-bin.arm64.img          # VM boot image ARM64 (10 MB)
      smol-bin.x64.img            # VM boot image x86_64 (11 MB)
      claude-ssh/                 # SSH daemon binaries (4 platforms)
      fonts/                      # Anthropic brand fonts (4 files)
      [locale].json               # Translation files (16 locales)
      [locale].lproj/             # Native UI strings (55+ dirs)
      *.png, *.ico                # Tray/screen icons
```

## Resources Detail

### app.asar (Extracted)

```
app.asar/
  package.json                         # @ant/desktop v1.1.4088
  .vite/
    build/
      index.pre.js                     # Pre-init / Sentry (578 KB)
      index.js                         # Main process entry (4.2 MB)
      mainWindow.js                    # Main window preload (150 KB)
      mainView.js                      # Main BrowserView preload (119 KB)
      quickWindow.js                   # Quick entry preload (137 KB)
      aboutWindow.js                   # About dialog preload (137 KB)
      findInPage.js                    # Find-in-page preload (134 KB)
      echoWindows.js                   # Echo feature preload (6.8 KB)
      window-shared.css                # Shared theme CSS
      mcp-runtime/
        nodeHost.js                    # MCP server worker (3.6 KB)
        window-shared.css
      shell-path-worker/
        shellPathWorker.js             # Shell PATH extraction (5.1 KB)
        window-shared.css
    renderer/
      main_window/
        index.html                     # Title bar + error overlay (102 KB)
        window-shared.css
        assets/
          main-F27XsKqF.js            # React/Sentry base (289 KB)
          MainWindowPage--QRRAZvP.js   # Title bar component (13.5 KB)
          Anthropic*.ttf               # Embedded fonts (4 files)
      quick_window/
        quick-window.html              # Quick entry overlay (105 KB)
        window-shared.css
        assets/
          main-BdjRckt9.js            # Lit/RxJS base (341 KB)
          Anthropic*.ttf
      about_window/
        about.html                     # About dialog (102 KB)
        window-shared.css
        assets/
          AboutWindow-D2VEElFp.js      # About component (9.6 KB)
          main-DrNbDy4T.js             # React base (289 KB)
          Anthropic*.ttf
      find_in_page/
        find-in-page.html              # Find overlay (102 KB)
        window-shared.css
        assets/
          FindInPage-BbnAu6m_.js       # Find component (27.8 KB)
          main-CIyaIC2V.js             # React/RxJS base (292 KB)
          Anthropic*.ttf
  node_modules/
    @ant/claude-native/
      index.js                         # NAPI-RS loader
      package.json
      claude-native-binding.node       # Rust native module (1.8 MB)
    @ant/claude-swift/
      js/index.js                      # Swift addon loader
      package.json
      build/Release/swift_addon.node   # Swift native module (35 MB)
    node-pty/
      lib/*.js                         # PTY management JS
      build/Release/pty.node           # PTY native module (200 KB)
      build/Release/spawn-helper       # Process spawner (120 KB)
    ws/                                # WebSocket library v8.18.3
```

### app.asar.unpacked (Native Binaries)

```
app.asar.unpacked/
  node_modules/
    @ant/claude-native/
      claude-native-binding.node       # 1.8 MB (Rust/NAPI-RS)
    @ant/claude-swift/
      build/Release/
        swift_addon.node               # 36.8 MB (Swift + SwiftUI)
    node-pty/
      build/Release/
        pty.node                       # 203 KB (C++ PTY)
        spawn-helper                   # 120 KB (process spawner)
```

### claude-ssh Directory

```
claude-ssh/
  claude-ssh-darwin-amd64    # 6.5 MB (Go, macOS x86_64)
  claude-ssh-darwin-arm64    # 6.1 MB (Go, macOS ARM64)
  claude-ssh-linux-amd64     # 6.3 MB (Go, Linux x86_64)
  claude-ssh-linux-arm64     # 6.0 MB (Go, Linux ARM64)
  version.txt                # Git hash: 7e63fdb935ef758b2356a3d040ccd9176414cac7
```

### Fonts

```
fonts/
  AnthropicSans-Romans-Variable-25x258.ttf    # 343 KB
  AnthropicSans-Italics-Variable-25x258.ttf   # 311 KB
  AnthropicSerif-Romans-Variable-25x258.ttf   # 824 KB
  AnthropicSerif-Italics-Variable-25x258.ttf  # 93 KB
```

### default.clod (ZIP Archive)

```
default.clod (extracted):
  cursor.png          # Cursor image
  idling_0.png        # Idle animation frame
  working_0.png       # Working animation frame 0
  working_1.png       # Working animation frame 1
  working_2.png       # Working animation frame 2
  personality.txt     # "You are Clod, a minimalist AI assistant..."
```

### Tray/Screen Icons

| File | Purpose |
|------|---------|
| `TrayIconTemplate.png` (1x, 2x, 3x) | Menu bar icon (light) |
| `TrayIconTemplate-Dark.png` (1x, 2x, 3x) | Menu bar icon (dark) |
| `EchoTrayActive.png` (1x, 2x, 3x) | Echo feature active tray icon |
| `EchoTrayTemplate.png` (1x, 2x, 3x) | Echo feature default tray icon |
| `Tray-Win32.ico` | Windows tray icon (light) |
| `Tray-Win32-Dark.ico` | Windows tray icon (dark) |
| `claude-screen.png` | Screen capture indicator (light) |
| `claude-screen-dark.png` | Screen capture indicator (dark) |

### Localization Files

| File | Language | Size |
|------|----------|------|
| `en-US.json` | English (US) | 11 KB |
| `de-DE.json` | German | 13 KB |
| `es-419.json` | Spanish (Latin America) | 13 KB |
| `es-ES.json` | Spanish (Spain) | 13 KB |
| `fr-FR.json` | French | 14 KB |
| `hi-IN.json` | Hindi | 23 KB |
| `id-ID.json` | Indonesian | 12 KB |
| `it-IT.json` | Italian | 13 KB |
| `ja-JP.json` | Japanese | 15 KB |
| `ko-KR.json` | Korean | 13 KB |
| `pt-BR.json` | Portuguese (Brazil) | 13 KB |
| `en-XA.json` | Accented pseudo-locale | 55 KB |
| `en-XB.json` | BiDi/RTL pseudo-locale | 49 KB |
| `xx-AC.json` | ALL CAPS test | 23 KB |
| `xx-HA.json` | Source-tagged test | 26 KB |
| `xx-LS.json` | Long string test | 29 KB |

## Size Summary

| Component | Size |
|-----------|------|
| Total app bundle | ~300 MB |
| Electron Framework | ~150 MB |
| swift_addon.node | 36.8 MB |
| app.asar | 13.8 MB |
| claude-ssh (4 variants) | 25 MB |
| smol-bin images | 21 MB |
| Assets.car | 1.9 MB |
| claude-native-binding.node | 1.8 MB |
| chrome-native-host | 2.1 MB |
| electron.icns | 1.1 MB |
| Squirrel + Mantle + ReactiveObjC | ~2 MB |
