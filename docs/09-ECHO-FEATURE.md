# Echo Feature (Ambient Intelligence)

## Overview

"Echo" is a screen monitoring AI assistant built into Claude Desktop. It captures screen activity, tracks knowledge, provides proactive notifications, and offers a floating chat interface. This appears to be an experimental/unreleased feature with extensive IPC infrastructure (78 channels).

## Architecture

```
+------------------------------------------------------+
| Echo System                                           |
|                                                       |
| +------------------+  +---------------------------+  |
| | Menubar Icon     |  | Bubble (Floating Widget)  |  |
| | EchoTrayActive   |  | Click, hover, enable/     |  |
| | EchoTrayTemplate |  | disable                   |  |
| +------------------+  +---------------------------+  |
|                                                       |
| +--------------------------------------------------+ |
| | Panel (Dashboard)                                  | |
| | - Activity feed                                    | |
| | - Conversations                                    | |
| | - Notifications                                    | |
| | - Knowledge base                                   | |
| | - Settings                                         | |
| +--------------------------------------------------+ |
|                                                       |
| +--------------------------------------------------+ |
| | Capture Engine                                     | |
| | - Screen capture at configurable intervals         | |
| | - Batch processing                                 | |
| | - Quiet hours / Weekend mode                       | |
| | - Rate limiting                                    | |
| +--------------------------------------------------+ |
|                                                       |
| +--------------------------------------------------+ |
| | Intelligence Layer                                 | |
| | - Reflections (macro analysis)                     | |
| | - Behavioral goals tracking                        | |
| | - Slack pulse integration                          | |
| | - Proactive notifications                          | |
| +--------------------------------------------------+ |
+------------------------------------------------------+
```

## Preload Script

File: `.vite/build/echoWindows.js` (6.8 KB)
Sentry Debug ID: `1edc39ec-421e-424d-94f3-32a872fd946c`

Exposes `window.echoApi` via Context Bridge.

## Complete IPC Channel Catalog

### Onboarding
| Channel | Purpose |
|---------|---------|
| `claude-echo-api-key` | Send API key for Echo |
| `echo-onboarding-notifications-enabled` | Enable notifications during onboarding |
| `echo-onboarding-ignore-list` | Set ignore list during onboarding |
| `echo-onboarding-complete` | Mark onboarding complete |

### Activity Tracking
| Method | Purpose |
|--------|---------|
| `onActivityUpdate(callback)` | Listen for activity updates |
| `getAvailableDates()` | Get dates with activity |
| `getActivityForDate(date)` | Get activity for specific date |
| `getIndexForDate(date)` | Get activity index for date |

### Knowledge Base
| Method | Purpose |
|--------|---------|
| `getKnowledge()` | Get all knowledge entries |
| `deleteKnowledgeEntry(a, b, c)` | Delete specific knowledge |

### Notifications
| Method | Purpose |
|--------|---------|
| `getProactiveNotificationsEnabled()` | Check notification status |
| `setProactiveNotificationsEnabled(enabled)` | Toggle notifications |
| `updateNotificationFeedback(a, b, c, d)` | Feedback on notification |
| `getNotificationDates()` | Dates with notifications |
| `getNotificationsForDate(date)` | Notifications for date |

### Conversations
| Method | Purpose |
|--------|---------|
| `getConversationDates()` | Dates with conversations |
| `getConversationsForDate(date)` | Conversations for date |
| `getRecentConversations()` | Recent conversation list |

### Prompts (CRUD)
| Method | Purpose |
|--------|---------|
| `getAllPrompts()` | List all prompts |
| `getPromptById(id)` | Get specific prompt |
| `createPrompt(prompt)` | Create new prompt |
| `updatePrompt(id, data)` | Update prompt |
| `deletePrompt(id)` | Delete prompt |
| `resetPrompt(id)` | Reset to default |
| `isPromptCustomized(id)` | Check if customized |

### Behavioral Goals
| Method | Purpose |
|--------|---------|
| `getBehavioralGoals()` | List all goals |
| `addBehavioralGoal(goal)` | Add new goal |
| `updateBehavioralGoal(id, data)` | Update goal |
| `deleteBehavioralGoal(id)` | Delete goal |

### Intelligence
| Method | Purpose |
|--------|---------|
| `getReflections()` | Get AI reflections |
| `runMacroReflection()` | Trigger macro analysis |
| `getSlackPulse()` | Get Slack activity pulse |

### Capture Settings
| Method | Purpose |
|--------|---------|
| `getCaptureInterval()` / `setCaptureInterval(interval)` | Screen capture frequency |
| `getBatchSize()` / `setBatchSize(size)` | Processing batch size |
| `getQuietHoursEnabled()` / `setQuietHoursEnabled(enabled)` | Quiet hours toggle |
| `getQuietHoursStart()` / `setQuietHoursStart(time)` | Quiet hours start |
| `getQuietHoursEnd()` / `setQuietHoursEnd(time)` | Quiet hours end |
| `getWeekendModeEnabled()` / `setWeekendModeEnabled(enabled)` | Weekend mode |
| `getRateLimitEnabled()` / `setRateLimitEnabled(enabled)` | Rate limiting |
| `getRateLimitPerHour()` / `setRateLimitPerHour(limit)` | Per-hour capture limit |

### Display Settings
| Method | Purpose |
|--------|---------|
| `getDisplayMode()` / `setDisplayMode(mode)` | Display mode |
| `getToggleShortcut()` / `setToggleShortcut(shortcut)` | Toggle shortcut |
| `getMenubarEnabled()` / `setMenubarEnabled(enabled)` | Menubar icon |

### Bubble (Floating Widget)
| Method | Purpose |
|--------|---------|
| `getBubbleEnabled()` / `setBubbleEnabled(enabled)` | Enable/disable bubble |
| `onBubbleClick(callback)` | Bubble click handler |
| `onBubbleMouseEnter(callback)` | Mouse enter |
| `onBubbleMouseLeave(callback)` | Mouse leave |

### Auto-Start
| Method | Purpose |
|--------|---------|
| `getAutoStartEnabled()` / `setAutoStartEnabled(enabled)` | Start on login |

### Dashboard
| Method | Purpose |
|--------|---------|
| `openDashboard()` | Open Echo dashboard |
| `onDashboardSettingsAction(callback)` | Settings action |
| `onDashboardAuthAction(callback)` | Auth action |
| `onDashboardDebugAction(callback)` | Debug action |
| `onDashboardTabChanged(callback)` | Tab change |

### Panel Actions
| Method | Purpose |
|--------|---------|
| `toggleCapture()` | Toggle screen capture |
| `sendMessage(msg)` | Send message in panel |
| `dismiss()` | Dismiss panel |
| `startFade()` | Start fade animation |
| `feedback(data)` | Submit feedback |
| `copy(data)` | Copy content |
| `resize(dimensions)` | Resize panel |
| `newConversation()` | Start new conversation |
| `bannerAction(action)` | Handle banner action |
| `resumeConversation(id)` | Resume conversation |

## Tray Icons

| Icon | Purpose |
|------|---------|
| `EchoTrayActive.png` (1x, 2x, 3x) | Echo actively capturing |
| `EchoTrayTemplate.png` (1x, 2x, 3x) | Echo idle/default |

## Key Behaviors

1. **Screen Capture**: Periodically captures screen at configurable intervals with batch processing
2. **Quiet Hours**: Configurable start/end times to pause capture
3. **Weekend Mode**: Optional weekend pause
4. **Rate Limiting**: Per-hour capture limits
5. **Knowledge Base**: Builds knowledge from observed activity, with delete capability
6. **Proactive Notifications**: AI-generated notifications based on activity patterns
7. **Behavioral Goals**: User-defined goals that Echo tracks against activity
8. **Reflections**: Periodic macro-level analysis of activity patterns
9. **Slack Integration**: "Slack Pulse" feature for monitoring Slack activity
10. **Floating Bubble**: Always-visible widget for quick access
11. **Menubar Integration**: System tray icon with active/idle states

## Observations

- Echo has its own separate API key (`claude-echo-api-key`), suggesting it may use a different auth flow than the main app
- The feature has a full onboarding flow with notifications setup and ignore list
- Knowledge entries have a three-parameter delete (possibly category, id, sub-id)
- Notification feedback takes four parameters (possibly rating, text, context, metadata)
- The Slack Pulse integration suggests Echo can monitor external communication tools
- Display modes suggest multiple UI configurations (panel, bubble, menubar)
