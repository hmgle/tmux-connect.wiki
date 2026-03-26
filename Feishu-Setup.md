# Feishu Setup

Feishu runs over the official websocket event stream — no public callback URL required.

## What's Supported

✅ Inbound bot messages over websocket
✅ App ID + App Secret authentication
✅ Private and group chats
✅ Group commands with bot mention
✅ Plain-text relay in private chats
✅ `/snapshot` image delivery

## What's Not Supported Yet

❌ Interactive card callbacks
❌ Message editing for follow output

## Quick Start

```bash
./tmux-connect daemon run \
  --platform feishu \
  --feishu-app-id "cli_xxx" \
  --feishu-app-secret "secret_xxx" \
  --db ~/.tmux-connect/tmux-connect.db
```

## Configuration

### TOML Config

```toml
[daemon]
platform = "feishu"
db = "/home/user/.tmux-connect/tmux-connect.db"

[daemon.feishu]
app_id = "cli_xxx"
app_secret = "secret_xxx"
bot_open_id = "ou_bot"
```

## Feishu-Specific Flags

| Flag | Description |
|------|-------------|
| `--feishu-app-id` | Feishu app ID |
| `--feishu-app-secret` | Feishu app secret |

## Using the Bot

### Private Chats
- Plain text targets the current pane
- With `--plain-text-mode execute`, text is sent + Enter

### Groups
- Only `@bot` commands are handled
- Plain text without mention is ignored

## Commands

| Command | Description |
|---------|-------------|
| `/help` | Show help |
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

```text
feishu:oc_xxx
```

## Permissions

Your Feishu app needs:
- Bot capability
- Event subscription for `im.message.receive_v1`

## Tips

- Set `bot_open_id` for precise group mention matching
- When no pane is selected, reply with pane number (e.g., `1`) or pane ID (e.g., `%5`)