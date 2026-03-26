# tmux-connect Wiki

Welcome to the tmux-connect wiki! This is the comprehensive documentation for tmux-connect, a tmux-first relay bridge for controlling existing panes from anywhere.

## What is tmux-connect?

tmux-connect is a Go-based local tmux bridge that allows you to control existing tmux panes through:

- **Local CLI** — list, attach, inspect, snapshot, stream, and send input
- **HTTP API** — RESTful endpoints with SSE streaming
- **Chat relay** — monitor and control panes from Telegram, Feishu, Slack, Discord, WhatsApp, or Weixin

**Key principle**: tmux is the source of truth. The bridge attaches to existing panes only — it does not create them.

Demo:

https://github.com/user-attachments/assets/4c8aeea9-2d0c-4e5c-8f33-621c5391bf93

## Quick Start

```bash
# Build
make build

# See your panes
./tmux-connect list

# Attach to a pane and label it
./tmux-connect attach --pane %5 --label backend

# Send a command
./tmux-connect send --pane %5 --text "make test" --enter

# Watch output in real time
./tmux-connect stream --pane %5
```

## Documentation

| Topic | Description |
|-------|-------------|
| [[CLI Reference]] | CLI commands, flags, and exit codes |
| [[HTTP API]] | RESTful API endpoints and examples |
| [[Daemon Configuration]] | Relay daemon setup and flags |
| [[Architecture]] | System design and persistence model |
| [[Platform Guides]] | Setup guides for all chat platforms |

## Platform Support

| Platform | Credentials/Session |
|----------|---------------------|
| [[Telegram Setup|Telegram]] | Bot token |
| [[Feishu Setup|Feishu]] | App ID + App Secret |
| [[Slack Setup|Slack]] | Bot token + App token |
| [[Discord Setup|Discord]] | Bot token |
| [[WhatsApp Setup|WhatsApp]] | Paired device session DB |
| [[Weixin Setup|Weixin]] | iLink bearer token |

## Features

- **Tmux-first** — tmux stays the source of truth; bridge metadata survives restarts via tmux user options
- **Embedded SQLite** — no external database required for the daemon
- **Multi-platform relay** — control the same pane from multiple chat apps
- **SSE streaming** — real-time output via HTTP API
- **Selective builds** — compile only the platforms you need

## Requirements

- Go `1.25` or later
- `tmux` installed with an existing target pane
- Platform credentials for remote control (see platform guides)

## GitHub Repository

[https://github.com/hmgle/tmux-connect](https://github.com/hmgle/tmux-connect)