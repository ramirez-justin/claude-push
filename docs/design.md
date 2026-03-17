# Claude Push - Design Document

**Date:** 2026-01-22
**Status:** Ready for implementation

## Overview

Claude Push is a secure mobile notification system for Claude Code permissions. It allows you to approve or deny permission requests from your phone while away from your terminal.

## Problem Statement

When Claude Code runs and requests permissions (Bash commands, file edits), you must be at your terminal to approve them. This blocks async workflows - if you step away, Claude waits indefinitely.

The existing solution (konsti-web/claude_push) has critical security flaws:
- Public ntfy topics (anyone can listen or send responses)
- No request binding (attackers can pre-send approvals)
- No authentication

## Design Goals

1. Secure by default - authentication required, request-bound tokens
2. Simple setup - QR code configuration, no custom phone app
3. Graceful degradation - never blocks Claude Code if something fails
4. macOS support (v1)

## Architecture

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│  Claude Code    │         │    ntfy.sh      │         │  Android Phone  │
│  (macOS)        │         │  (authenticated)│         │  (ntfy app)     │
├─────────────────┤         ├─────────────────┤         ├─────────────────┤
│ Hook Script     │───────▶│ your-topic      │───────▶│ Push notif      │
│ (on permission) │  POST   │ (with token)    │  push   │ [Allow] [Deny]  │
├─────────────────┤         ├─────────────────┤         └────────┬────────┘
│ Listener        │◀───────│ your-topic-resp │◀─────────────────┘
│ (validates +    │   SSE   │ (token+response)│   POST (button tap)
│  sends keystroke│         └─────────────────┘
└─────────────────┘
```

### Components

| Component | Purpose |
|-----------|---------|
| Hook Script | Triggered by Claude Code on permission requests, sends notification |
| Listener | Background process that receives responses via SSE, validates tokens, sends keystrokes |
| ntfy.sh | Push notification infrastructure (authenticated topics) |
| ntfy Android app | Receives notifications, provides Allow/Deny buttons |

## Security Model

### Request-Bound Tokens

Each permission request generates a unique 32-byte token:

1. Hook generates token, stores in `/tmp/claude-push/{token}` with expiry
2. Token included in notification payload
3. Response must include matching token
4. Token deleted after use (one-time)
5. Tokens expire after 5 minutes

### Attack Mitigations

| Attack | Mitigation |
|--------|------------|
| Guessing tokens | 256-bit random, computationally infeasible |
| Replay attacks | One-time use, deleted after first use |
| Pre-sent approvals | Must match a pending token |
| Eavesdropping | ntfy topics protected by access tokens |
| Stale approvals | 5-minute expiry |
| Unauthorized access | ntfy access tokens required for read/write |

### Authentication Flow

- ntfy topic protected by access token
- Response topic also protected by access token
- Both tokens configured during setup
- Tokens stored in `~/.claude-push/config.json` (chmod 600)

## Project Structure

```
claude-push/
├── package.json
├── src/
│   ├── cli.js              # Main entry point: setup, start, stop, test, status
│   ├── config.js           # Load/save ~/.claude-push/config.json
│   ├── crypto.js           # Generate tokens, handle expiry
│   ├── hooks/
│   │   └── permission.js   # Hook script Claude Code executes
│   ├── listener.js         # SSE listener, validates tokens, sends keystrokes
│   └── notify.js           # Send notifications to ntfy
└── README.md
```

### Config File

Location: `~/.claude-push/config.json`

```json
{
  "ntfy": {
    "server": "https://ntfy.sh",
    "topic": "claude-a8x9k2",
    "token": "tk_your_ntfy_access_token"
  }
}
```

## CLI Interface

### Commands

| Command | Description |
|---------|-------------|
| `claude-push setup` | Interactive setup: configure ntfy, install hooks, show QR |
| `claude-push start` | Start listener in background |
| `claude-push stop` | Stop listener |
| `claude-push status` | Show listener status and recent activity |
| `claude-push test` | Send test notification |

### Setup Flow

```
$ claude-push setup

Claude Push - Setup
───────────────────

1. Creating config directory (~/.claude-push)... done

2. ntfy.sh configuration
   Topic name (random suggested): claude-a8x9k2
   Access token: tk_**********

3. Testing ntfy connection... ✓ connected

4. Installing Claude Code hooks... done
   Updated: ~/.claude/settings.json

5. Scan QR code with phone to configure ntfy app:
   ██████████████
   ██  QR CODE ██
   ██████████████

Setup complete!

Next steps:
  1. Install ntfy app on Android
  2. Scan QR code above (or manually subscribe to topic)
  3. Run: claude-push test
  4. Run: claude-push start
```

## Claude Code Integration

### Hook Configuration

Installed in `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude-push/hooks/permission.js"
          }
        ]
      }
    ]
  }
}
```

### Hook Input (stdin)

```json
{
  "tool_name": "Bash",
  "tool_input": {
    "command": "rm -rf node_modules",
    "description": "Delete node modules"
  },
  "session_id": "abc123"
}
```

### Hook Output (stdout)

```json
{ "continue": true }
```

The hook always continues - it's non-blocking. It just sends the notification before the permission prompt appears.

## Notification Format

### Request Notification

```
Title: Claude: Bash
Body: rm -rf node_modules
Priority: 4 (high)
Actions:
  - [Allow] POST to {topic}-resp: {"token": "abc...", "response": "y"}
  - [Deny]  POST to {topic}-resp: {"token": "abc...", "response": "n"}
```

### Response Payload

```json
{
  "token": "abc123...",
  "response": "y"
}
```

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Listener not running | Notifications sent, responses lost. Terminal prompt times out normally. |
| Phone offline | Notification not received. Approve at terminal. |
| Multiple pending requests | Each gets unique token. Approve in any order. |
| Token expired (>5 min) | Response ignored, logged. Must approve at terminal. |
| ntfy.sh down | Hook logs error, continues. Permission prompt works normally. |
| Invalid token | Ignored, logged as "unknown token". |

### Logging

- Location: `~/.claude-push/logs/`
- Rotation: 7 days
- Events: notifications sent, responses received, tokens created/validated/expired

### Listener Lifecycle

- `start`: Spawns detached process, writes PID to `~/.claude-push/pid`
- `stop`: Reads PID, sends SIGTERM
- Crash recovery: Logs error, exits. User must restart manually.

## Tech Stack

- **Runtime:** Node.js (LTS)
- **HTTP client:** Built-in fetch
- **SSE:** eventsource package
- **QR generation:** qrcode-terminal package
- **Keystroke injection:** osascript (macOS)

## Future Enhancements (v2+)

- End-to-end encryption of notification payloads
- Linux support
- iOS support
- Web dashboard for viewing history
- Custom quick-response buttons (skip, retry, etc.)

## Non-Goals

- Windows support (original claude_push covers this)
- Full text input from phone (security/complexity trade-off)
- Native mobile app (ntfy app is sufficient)
