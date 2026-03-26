# Telegram Setup

## Prerequisites

- `tmux` installed with an existing target pane
- A Telegram bot token from [@BotFather](https://t.me/botfather)
- Your Telegram `chat_id` (message [@userinfobot](https://t.me/userinfobot) to find it)

## Quick Start

```bash
./tmux-connect daemon run \
  --telegram-token 123456:example-token \
  --db ~/.tmux-connect/tmux-connect.db \
  --allow-chat telegram:123456789
```

## Configuration

### TOML Config

```toml
[daemon]
platform = "telegram"
db = "/home/user/.tmux-connect/tmux-connect.db"
allow_chats = ["telegram:123456789"]
snapshot_lines = 120
plain_text_mode = "execute"
plain_text_echo = "snapshot"

[daemon.telegram]
token = "123456:example-token"
snapshot_theme = "light"
snapshot_font_size = 16
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `TMUXCONN_TELEGRAM_TOKEN` | Bot token |
| `TMUXCONN_TELEGRAM_SNAPSHOT_THEME` | `dark` or `light` |
| `TMUXCONN_TELEGRAM_SNAPSHOT_FONT_SIZE` | Font size |
| `TMUXCONN_PLAIN_TEXT_MODE` | `type` or `execute` |

## Telegram-Specific Flags

| Flag | Description |
|------|-------------|
| `--telegram-token` | Bot API token |
| `--telegram-snapshot-theme` | `dark` or `light` |
| `--telegram-snapshot-font-size` | Font size for images |
| `--telegram-snapshot-font-file` | Custom font path |
| `--telegram-api-base` | Custom API URL |

## Commands

| Command | Description |
|---------|-------------|
| `/start` | Start the bot |
| `/help` | Show help |
| `/panes` | List available panes |
| `/select %N` | Select a pane |
| `/current` | Show current pane |
| `/snapshot [lines] [image\|text]` | Capture output |
| `/send <text>` | Send text to pane |
| `/keys <key...>` | Send tmux keys |
| `/enter [text]` | Send Enter (with optional text) |
| `/ctrlc` | Send Ctrl+C |
| `/follow on [interval]\|off` | Stream updates |

## Plain Text Mode

- `type` (default): bare text is sent as raw input
- `execute`: bare text is sent + Enter pressed

```bash
# Enable execute mode
./tmux-connect daemon run --plain-text-mode execute --plain-text-echo snapshot
```

## Tips

- Use `@userinfobot` to find your `chat_id`
- Group `chat_id` values are usually negative
- Leave allowlist empty initially to accept any chat
- `/snapshot` defaults to image; use `/snapshot text` for plain text

## Troubleshooting

```bash
# Check daemon health
./tmux-connect daemon doctor --telegram-token "$TOKEN"

# Check stored state
./tmux-connect daemon status --db ~/.tmux-connect/tmux-connect.db
```