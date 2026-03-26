# Daemon Configuration

The relay daemon connects tmux panes to chat platforms.

## Runtime Model

A single `tmux-connect daemon run` process handles exactly one remote platform. To run multiple platforms simultaneously, start multiple daemon instances:

```bash
./tmux-connect daemon run --platform telegram ...
./tmux-connect daemon run --platform slack ...
./tmux-connect daemon run --platform discord ...
```

## Config File

```toml
[tmux]
socket = "work"

[daemon]
platform = "telegram"
db = "/home/user/.tmux-connect/tmux-connect.db"
allow_chats = ["telegram:123456789"]
poll_timeout = "20s"
snapshot_lines = 120
plain_text_mode = "execute"
plain_text_echo = "snapshot"
follow_lines = 80
follow_min_interval = "700ms"

[daemon.telegram]
token = "123456:example-token"
snapshot_theme = "dark"
```

## Common Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--platform` | build-dependent | Platform to run (telegram, slack, discord, etc.) |
| `--db PATH` | required | SQLite database path |
| `--allow-chat ID` | — | Allowlist entry (repeatable) |
| `--poll-timeout` | `20s` | Long-poll timeout |
| `--snapshot-lines` | `120` | Default snapshot line count |
| `--plain-text-mode` | `type` | `type` or `execute` (auto-Enter) |
| `--plain-text-echo` | `snapshot` | `off` or `snapshot` |
| `--follow-lines` | `80` | Max lines per follow update |
| `--follow-min-interval` | `700ms` | Min gap between follow updates |

## Platform-Specific Flags

### Telegram

| Flag | Description |
|------|-------------|
| `--telegram-token` | Bot API token |
| `--telegram-snapshot-theme` | `dark` or `light` |
| `--telegram-snapshot-font-size` | Font size for snapshots |

### Slack

| Flag | Description |
|------|-------------|
| `--slack-bot-token` | Bot token (`xoxb-...`) |
| `--slack-app-token` | App token (`xapp-...`) |
| `--slack-command-prefix` | Command prefix (default: `tmux:`) |

### Discord

| Flag | Description |
|------|-------------|
| `--discord-token` | Bot token |
| `--discord-command-prefix` | Command prefix (default: `tmux:`) |

### WhatsApp

| Flag | Description |
|------|-------------|
| `--whatsapp-session-db` | Local session database path |
| `--whatsapp-device-name` | Paired device display name |

### Weixin

| Flag | Description |
|------|-------------|
| `--weixin-token` | iLink bearer token |
| `--weixin-base-url` | iLink API base URL |

## Plain Text Mode

- `type` (default): bare text is sent as raw input
- `execute`: bare text is sent + Enter pressed

When `execute` is combined with `--plain-text-echo snapshot`, the daemon replies with a short snapshot after output changes.

## Diagnostic Commands

```bash
# Validate configuration
./tmux-connect daemon doctor --platform telegram --telegram-token "$TOKEN"

# Show status
./tmux-connect daemon status --db ~/.tmux-connect/tmux-connect.db
```

## Recovery Model

tmux stores bridge metadata on panes via user options:
- `@tmuxconn_managed=1`
- `@tmuxconn_mode=relay`
- `@tmuxconn_agent=<agent>`
- `@tmuxconn_label=<label>`

The daemon stores platform state in SQLite for persistence across restarts.