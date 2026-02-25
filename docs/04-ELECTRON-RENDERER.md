# Electron Renderer Analysis

## Architecture

The Claude desktop app has **four local renderer windows** plus the main BrowserView that loads `https://claude.ai`. The local renderers handle chrome UI only (title bar, error states, quick entry, about, find-in-page). The actual conversational UI is remote web content.

```
+--------------------------------------------------+
| Title Bar (React - MainWindowPage)      [- x]    |
+--------------------------------------------------+
| BrowserView: https://claude.ai                   |
| (remote content, not locally rendered)            |
|                                                   |
| IPC bridge provides:                              |
|   window.claudeAppBindings                        |
|   window.claudeAppSettings                        |
|   window.desktopBootFeatures                      |
|   window.electronWindowControl                    |
|   window.electronIntl                             |
+--------------------------------------------------+
```

## 1. Main Window Renderer

**Files:**
- `main-F27XsKqF.js` (289 KB) - React 18.3.1, ReactDOM, Sentry 10.11.0, react-intl
- `MainWindowPage--QRRAZvP.js` (13.5 KB) - Title bar and error overlay

**HTML comment:** `<!-- this is the html for app title bar and error UI. everything else gets loaded from claude.ai -->`

### Component Hierarchy
```
P0 (IntlProvider)
  Le (MainWindowPage)
    _e (TitleBar)
      - "Claude" title text (updated via IPC)
      - Draggable region (nc-drag CSS class)
      - Height: 36px macOS/Windows, 0px Linux
    Ee (ErrorOverlay) [conditional]
      Y (Warning icon)
      h1: "Couldn't connect to Claude"
      p: error message or "Check your network connection"
      Q (Button: "Refresh")
```

### Health Check

Exponential backoff with jitter:
- Formula: `min(1000 * 2^(attempt-1), 30000)` ms
- Jitter: random 0-10% of base delay
- Max interval: 30 seconds
- Checks `navigator.onLine` then `MainWindowTitleBar.isClaudeCurrentlyHealthy()` via IPC
- On recovery, triggers `MainWindowTitleBar.requestReloadMainView()`

### Context Bridge

Exposed to the BrowserView (`mainView.js` preload):
- `window.claudeAppBindings` - All feature APIs (sessions, MCP, plugins, etc.)
- `window.claudeAppSettings` - App settings and preferences
- `window.desktopBootFeatures` - Feature flags (from `--desktop-features=<JSON>` arg)
- `window.desktopPubsecBannerEnabled` - Government/public sector banner
- `window.electronIntl` - Internationalization bridge
- `window.electronWindowControl` - Window control bridge
- `window.process` - Limited process info

### Dark Theme Detection

```javascript
const Yh = window.matchMedia("(prefers-color-scheme: dark)");
document.body.className = Yh.matches ? "darkTheme" : "";
```

## 2. Quick Window Renderer (Quick Entry / Command Palette)

**Files:**
- `main-BdjRckt9.js` (341 KB) - React, Sentry, RxJS, Lit 4.2.1 web components
- `quick-window.html` (105 KB)

**Architecture:** Unlike other windows, uses **Lit web components** and vanilla DOM, not React.

### HTML Structure
```html
<body style="background-color: transparent">
  <div class="container">
    <app-logo width="18" height="18"></app-logo>
    <div class="input-box">
      <textarea id="prompt-input"
        placeholder="What can I help you with today?"
        maxlength="16384"></textarea>
    </div>
  </div>
</body>
```

### Lit Web Components
- `<app-logo>` - Claude sunburst SVG logo (color: `#D97757`)
- `<app-word-mark>` - "Claude" wordmark SVG (434x94 viewBox), dark mode aware

### Input Flow
1. User types (max 16,384 characters)
2. Textarea auto-resizes (up to `window.innerHeight - 100`)
3. RxJS debounce (750ms) triggers `requestSkooch(width, height)` to resize window
4. **Enter** (without Shift/Alt): submits text via `requestDismiss(textValue)`
5. **Escape**: dismisses via `requestDismiss(null)`
6. Click outside: also dismisses
7. Drag/drop disabled on textarea

## 3. About Window Renderer

**Files:**
- `main-DrNbDy4T.js` (289 KB) - React base
- `AboutWindow-D2VEElFp.js` (9.6 KB) - About dialog

### Component Hierarchy
```
G (default)
  D (AboutWindowContent)
    B (ClaudeLogo SVG) - 84x84px, #D97757
    $ (AppTitle) - "Claude for Mac/Windows/Linux"
    h3 (Version, clickable to copy)
    Button "Help"
    Button "Get support"
```

### Build Props (from IPC)
```typescript
{
  commitHash: string,
  commitTimestamp: string,
  buildType: string,      // "prod" | "staging" | "custom"
  appVersion: string,
  isNestBuild: boolean
}
```

Platform display: `darwin` -> "Mac", `win32` -> "Windows", else "Linux"

## 4. Find-in-Page Renderer

**Files:**
- `main-CIyaIC2V.js` (292 KB) - React, RxJS base
- `FindInPage-BbnAu6m_.js` (27.8 KB) - Search overlay

### Component Hierarchy
```
Jr (FindInPage)
  div (fixed overlay with shadow)
    Qr (SearchInput) - placeholder "Find in page"
    span (match count: "3/15")
    ArrowUp button (previous match)
    ArrowDown button (next match)
    X button (close)
```

### Search Logic (RxJS)
- Filter: `text.length > 2`
- Debounce: 250ms
- Search: `FindInPage.findInPage(text, {findNext: true})`
- Navigate: `findInPage(text, {findNext: false, forward: true/false})`
- Clear on short input: `stopFindInPage()`
- Close: `endFindSession()` (Escape or X)

## CSS Theme System

Theme values from `window-shared.css` (captured from claude.ai on 2025-10-17):

### Brand Colors
| Name | Value | HSL |
|------|-------|-----|
| Claude Accent Clay | `#D97757` | 15 63.1% 59.6% |
| Kraft | - | 25 49.7% 66.5% |
| Book Cloth | - | 15 52.3% 58% |
| Manilla | - | 40 54% 82.9% |

### Light Theme
| Property | Value |
|----------|-------|
| Background | `#faf9f5` (warm off-white) |
| Foreground | `#29261b` (warm near-black) |
| Secondary | `#737163` |

### Dark Theme (`.darkTheme`)
| Property | Value |
|----------|-------|
| Background | `#262624` (warm dark gray) |
| Foreground | `#f5f4ef` (warm off-white) |
| Secondary | `#a6a39a` |

### Custom CSS Classes
- `.nc-drag` - `-webkit-app-region: drag` (window drag handle)
- `.nc-no-drag` - `-webkit-app-region: no-drag` (interactive elements)

### Non-macOS Scrollbar
On Windows/Linux, custom scrollbar CSS is injected:
```css
::-webkit-scrollbar { width: 12px; }
::-webkit-scrollbar-thumb { background: #c1c1c1; border-radius: 6px; }
```

## Allowed Origins

The IPC bridge validates renderer origins against this whitelist:
- `https://claude.ai`
- `https://preview.claude.ai`
- `https://claude.com`
- `https://preview.claude.com`
- `https://beacon.claude-ai.staging.ant.dev`
- `https://claude-staging.fedstart.com`
- `https://claude.fedstart.com`
- `localhost`
- Any origin ending in `.ant.dev`

## Font Loading

Four variable-weight TTF fonts loaded in all renderers:
- **Anthropic Sans Roman** (weight 300-800) - 330 KB
- **Anthropic Sans Italic** (weight 300-800) - 308 KB
- **Anthropic Serif Roman** (weight 300-800) - 504 KB
- **Anthropic Serif Italic** (weight 300-800) - 381 KB
