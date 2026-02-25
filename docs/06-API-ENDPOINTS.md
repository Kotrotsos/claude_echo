# API Endpoints and URLs

## Production URLs

| URL | Purpose |
|-----|---------|
| `https://api.anthropic.com` | Production API host |
| `https://claude.ai` | Production web UI |
| `https://claude.com` | Alternative production domain |
| `https://preview.claude.ai` | Preview environment |
| `https://preview.claude.com` | Preview environment (alt domain) |
| `https://console.anthropic.com` | Developer console |
| `https://downloads.claude.ai` | Binary distribution |
| `https://pivot.claude.ai` | Office add-in host |
| `https://support.claude.com` | Support site |

## Staging/Internal URLs

| URL | Purpose |
|-----|---------|
| `https://beacon.claude-ai.staging.ant.dev` | Staging analytics beacon |
| `https://claude-staging.fedstart.com` | FedStart staging |
| `https://claude.fedstart.com` | FedStart production (FedRAMP) |
| `*.ant.dev` | Any Anthropic internal domain |

## API Endpoints

### Messages API
| Path | Purpose |
|------|---------|
| `/v1/complete` | Legacy completions |
| `/v1/messages` | Messages API |
| `/v1/messages?beta=true` | Beta messages API |
| `/v1/messages/count_tokens` | Token counting |
| `/v1/messages/count_tokens?beta=true` | Beta token counting |
| `/v1/messages/batches` | Message batches |
| `/v1/messages/batches?beta=true` | Beta batches |

### Models
| Path | Purpose |
|------|---------|
| `/v1/models` | List models |
| `/v1/models?beta=true` | Beta model listing |

### Skills
| Path | Purpose |
|------|---------|
| `/v1/skills?beta=true` | Skills API |

### Files
| Path | Purpose |
|------|---------|
| `/v1/files` | Files API |

### OAuth
| Path | Purpose |
|------|---------|
| `/v1/oauth/{orgId}/authorize` | OAuth authorization |
| `/v1/oauth/token` | OAuth token exchange |

### Account
| Path | Purpose |
|------|---------|
| `/api/bootstrap` | Bootstrap / account data |
| `/api/oauth/profile` | OAuth profile info |

## OAuth Configuration

### Desktop OAuth (Primary)
| Property | Value |
|----------|-------|
| Client ID | `89355bc3-cbfd-4382-905b-976645cad410` |
| Redirect URI | `https://claude.ai/desktop/callback` |
| Scope | `user:inference` |
| PKCE | SHA-256 code challenge |

### Console OAuth (API/Claude Code) - Client 1
| Property | Value |
|----------|-------|
| Client ID | `a473d7bb-17ac-43a7-abc0-a1343d7c2805` |
| Redirect URI | `https://console.anthropic.com/oauth/code/callback` |

### Console OAuth - Client 2
| Property | Value |
|----------|-------|
| Client ID | `9d1c250a-e61b-44d9-88ed-5944d1962f5e` |
| Redirect URI | `https://console.anthropic.com/oauth/code/callback` |

## OAuth Flow

1. Read `lastActiveOrg` and `sessionKey` cookies from `claude.ai`
2. Generate PKCE code verifier + SHA-256 code challenge
3. Request: `GET /v1/oauth/{orgId}/authorize?client_id=...&code_challenge=...&redirect_uri=...&scope=user:inference&response_type=code`
4. User authenticates (via `ASWebAuthenticationSession` on macOS)
5. Exchange code: `POST /v1/oauth/token` with code + verifier
6. Token encrypted via `electron.safeStorage` and stored in `oauth:tokenCache`
7. Refresh tokens supported with automatic retry
8. Feature flag `disableOauthRefresh` (gated: `1978029737`) can disable refresh

## WebSocket Endpoints

| URL | Purpose |
|-----|---------|
| `wss://bridge.claudeusercontent.com` | Chrome extension bridge (production) |
| `wss://bridge-staging.claudeusercontent.com` | Chrome extension bridge (staging) |
| `ws://localhost:8765` | Local dev WebSocket |
| `wss://localhost:8766` | Local dev WebSocket (TLS) |
| `api/ws/speech_to_text/voice_stream?encoding=linear16&sample_rate=` | Speech-to-text (relative to API host) |

## Download URLs

| URL Pattern | Purpose |
|-------------|---------|
| `https://downloads.claude.ai/releases/darwin/universal/RELEASES.json` | macOS update manifest |
| `https://downloads.claude.ai/releases/darwin/universal/` | macOS app updates |
| `https://downloads.claude.ai/claude-code-releases` | Claude Code CLI binaries |
| `https://downloads.claude.ai/vms/linux/` | VM images for Cowork |

## Office Add-in

| URL | Purpose |
|-----|---------|
| `https://pivot.claude.ai/manifest.xml` | Excel/Office add-in manifest |

## Support

| URL | Purpose |
|-----|---------|
| `https://support.claude.com/en/articles/9015913-how-to-get-support` | Support article |

## HTTP Request Headers

| Header | Purpose |
|--------|---------|
| `anthropic-client-app` | Client app identifier |
| `anthropic-client-feature` | Feature identifier |
| `anthropic-client-os-platform` | OS platform (darwin/win32/linux) |
| `anthropic-client-os-version` | OS version string |
| `anthropic-client-platform` | Platform identifier |
| `anthropic-client-version` | App version |
| `anthropic-dangerous-direct-browser-access` | Direct browser access flag |
| `anthropic-beta` | Beta API access header |
| `x-api-key` | API key |
| `x-organization-uuid` | Organization UUID |
| `x-mcpb-manifest-version` | MCP bundle manifest version |

## Sentry Error Tracking

| Property | Value |
|----------|-------|
| DSN | `https://2f98127cbffe4740b1f767a2de77d23b@o1158394.ingest.us.sentry.io/4507368973008896` |
| Organization ID | `o1158394` |
| Project ID | `4507368973008896` |
| Release | `7e63fdb935ef758b2356a3d040ccd9176414cac7` |
| SDK | `sentry.javascript.electron` |

## Environment Variables

### API Configuration
| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | API key |
| `ANTHROPIC_AUTH_TOKEN` | Auth token |
| `ANTHROPIC_BASE_URL` | Custom API base URL |
| `ANTHROPIC_LOG` | API logging level |

### Claude Code
| Variable | Purpose |
|----------|---------|
| `CLAUDE_CODE_CONTAINER_ID` | Container identifier |
| `CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES` | Emit tool summaries |
| `CLAUDE_CODE_ENTRYPOINT` | Custom entrypoint |
| `CLAUDE_CODE_HOST_*` | Host configuration |
| `CLAUDE_CODE_OAUTH_TOKEN` | OAuth token |
| `CLAUDE_CODE_SSE_PORT` | SSE port |
| `CLAUDE_CODE_IS_COWORK` | Running in Cowork VM |
| `CLAUDE_CODE_TMPDIR` | Temp directory override |

### VM/Debug
| Variable | Purpose |
|----------|---------|
| `CLAUDE_RPC_TOKEN` | RPC authentication token |
| `CLAUDE_LOG_LEVEL` | Log verbosity |
| `CLAUDE_ENABLE_LOGGING` | Enable Swift logging |
| `CLAUDE_SWIFT_DEBUG` | Swift debug mode |
| `COWORK_VM_DEBUG` | Verbose VM debug logging |

### Electron
| Variable | Purpose |
|----------|---------|
| `ELECTRON_RUN_AS_NODE` | Run as Node.js |
| `DISABLE_AUTOUPDATER` | Disable auto-updater |
| `LOCAL_BRIDGE` | Force local Chrome extension bridge |
