# Discord Setup

## Prerequisites

- `tmux` installed with an existing target pane
- A Discord application with a bot token
- The bot invited to your server or DM
- **Message Content Intent** enabled

## Discord Application Setup

1. Create a bot user in the [Discord Developer Portal](https://discord.com/developers/applications)
2. Copy the bot token
3. Enable `MESSAGE CONTENT INTENT`
4. Invite the bot with permissions to:
   - View channels
   - Send messages
   - Attach files
   - Create public threads (optional)

Slash commands are registered globally at startup.

## Quick Start

```bash
./tmux-connect daemon run \
  --platform discord \
  --discord-token "your-bot-token" \
  --db ~/.tmux-connect/tmux-connect.db
```

## Configuration

### TOML Config

```toml
[daemon]
platform = "discord"
db = "/home/user/.tmux-connect/tmux-connect.db"
plain_text_mode = "execute"

[daemon.discord]
token = "discord-bot-token"
command_prefix = "tmux:"
```

## Discord-Specific Flags

| Flag | Description |
|------|-------------|
| `--discord-token` | Bot token |
| `--discord-command-prefix` | Prefix for text commands (default: `tmux:`) |

## Using the Bot

### Slash Commands
```
/panes
/select %5
/snapshot
/follow on
```

### Prefixed Commands (in channels)
```
tmux: panes
tmux: select %5
tmux: snapshot text
```

### In DMs
- Plain text targets the current pane
- Slash commands work normally

## Commands

| Command | Description |
|---------|-------------|
| `/panes` | List panes |
| `/select <pane>` | Select a pane |
| `/current` | Show current pane |
| `/snapshot [image\|text]` | Capture output |
| `/send <text>` | Send text |
| `/keys <key...>` | Send tmux keys |
| `/enter [text]` | Send Enter |
| `/ctrlc` | Send Ctrl+C |
| `/follow on\|off` | Stream updates |

## Allowlist Format

Enable Developer Mode in Discord (`User Settings → Advanced → Developer Mode`), then right-click a channel and choose `Copy Channel ID`.

```text
discord:123456789012345678
```

## Troubleshooting

```bash
# Check daemon health
./tmux-connect daemon doctor --platform discord --discord-token "$TOKEN"
```

If prefix commands don't work in DMs, verify Message Content Intent is enabled.