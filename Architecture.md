# Architecture

## Overview

tmux-connect is a tmux-first relay for existing panes. It exposes three control surfaces:

- **Local CLI**
- **Local HTTP API**
- **Remote relay daemon**

The core design: **tmux remains the source of truth** for pane identity and management metadata. The bridge does not own the target process lifecycle.

## Main Components

```
CLI commands  ──→ tmuxconn.App ──→ tmuxconn.Service ──→ tmux.Client
HTTP server   ──→ httpapi.Server ──→ tmuxconn.Service ──→ tmux.Client
Remote daemon ──→ daemon.Router ──→ tmuxconn.Service ──→ tmux.Client
```

### cmd/tmux-connect
- CLI entrypoint
- Global flag parsing
- HTTP server bootstrap
- Daemon command dispatch

### internal/tmuxconn
- Bridge service layer
- Pane list, attach, detach, inspect, snapshot, send, stream
- CLI rendering and exit-code handling

### internal/tmux
- Tmux command execution
- Pane lookup and metadata read/write
- Pane snapshot capture
- Output streaming (control mode with polling fallback)

### internal/httpapi
- HTTP translation layer
- SSE stream endpoint

### internal/daemon
- Daemon CLI and config parsing
- Pane registry cache
- Platform-neutral command router
- Follow manager for streaming updates
- SQLite-backed store

### Platform Clients
- `internal/telegram` — Telegram Bot API (long polling)
- `internal/slack` — Slack Socket Mode
- `internal/discord` — Discord gateway (discordgo)
- `internal/feishu` — Feishu websocket events
- `internal/whatsapp` — WhatsApp multi-device (whatsmeow)
- `internal/weixin` — Weixin iLink HTTP

## Runtime Model

### Local CLI / HTTP
1. Caller selects an existing tmux pane
2. Bridge resolves the pane through tmux
3. Operations run directly against that pane
4. Metadata stored via tmux user options

### Remote Daemon
1. Start with connector config and SQLite path
2. Open SQLite store, refresh pane inventory from tmux
3. Platform connector starts (polling/websocket/gateway)
4. Incoming messages parsed into commands
5. Commands routed to current or explicit pane target
6. Replies sent back through originating platform
7. Follow mode keeps subscription open, pushes aggregated output

## Persistence & Recovery

### tmux Metadata
Stored on panes via user options:
- `@tmuxconn_managed`
- `@tmuxconn_mode`
- `@tmuxconn_agent`
- `@tmuxconn_label`
- `@tmuxconn_created_by`
- `@tmuxconn_last_activity_unix`

### SQLite State
- `chat_bindings` — pane bindings per chat
- `chat_state` — current pane selection
- `message_log` — message history
- `sessions` — platform sessions
- `message_links` — reply continuity

## Design Principles

1. **tmux-first**: pane identity from tmux, not platform chat IDs
2. **existing-pane-first**: bridge attaches to panes that already exist
3. **relay-first**: plain terminal relay is baseline behavior
4. **graceful degradation**: control mode preferred, polling fallback

## Current Limits

- No structured Codex/Claude/Gemini event parsing
- Remote interaction is command-driven
- Follow subscriptions not restored after daemon restart
- WhatsApp v1: private chats only