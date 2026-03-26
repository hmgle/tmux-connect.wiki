# WhatsApp Setup

WhatsApp uses [whatsmeow](https://pkg.go.dev/go.mau.fi/whatsmeow) as a local multi-device client. This differs from the official Meta Cloud API:

- No public webhook required
- First login via QR code scan
- Local session database
- v1 supports **private chats only**

## Quick Start

```bash
./tmux-connect daemon run \
  --platform whatsapp \
  --whatsapp-session-db ~/.tmux-connect/whatsapp-device.db \
  --db ~/.tmux-connect/tmux-connect.db
```

On first run, scan the QR code with WhatsApp (Settings → Linked Devices).

## Configuration

### TOML Config

```toml
[daemon]
platform = "whatsapp"
db = "/home/user/.tmux-connect/tmux-connect.db"
allow_chats = ["whatsapp:8613800000000@s.whatsapp.net"]

[daemon.whatsapp]
session_db = "/home/user/.tmux-connect/whatsapp-device.db"
device_name = "tmux-connect"
auto_mark_read = true
```

## WhatsApp-Specific Flags

| Flag | Description |
|------|-------------|
| `--whatsapp-session-db` | Local session database path |
| `--whatsapp-device-name` | Paired device display name |
| `--whatsapp-auto-mark-read` | Auto-mark messages as read |
| `--whatsapp-allow-self-chat` | Enable experimental self-chat mode |

## Account Models

### Default: Second Account
- Pair your main WhatsApp account
- Send commands from a different WhatsApp account
- Plain text works normally

### Self-Chat Mode: Single Account
Use this when you only have one WhatsApp account:

```bash
./tmux-connect daemon run \
  --platform whatsapp \
  --whatsapp-allow-self-chat \
  --allow-chat whatsapp:<your-jid>
```

**Note**: In self-chat mode, plain text is disabled to avoid reply loops. Use explicit commands like `/send <text>`.

## Commands

| Command | Description |
|---------|-------------|
| `/panes` | List panes |
| `/select <pane>` | Select a pane |
| `/snapshot` | Capture output (text format) |
| `/send <text>` | Send text |
| `/keys <key...>` | Send tmux keys |
| `/enter [text]` | Send Enter |
| `/follow on [interval]\|off` | Stream updates |

## Allowlist Format

```text
whatsapp:8613800000000@s.whatsapp.net
```

## Finding Your Chat ID

```bash
sqlite3 ~/.tmux-connect/tmux-connect.db \
  'select chat_id from message_log where platform="whatsapp" order by id desc limit 1'
```

## Common Issues

### "chat is not allowed to use this bot"
Your allowlist doesn't match the actual chat ID. WhatsApp may deliver messages with `@lid` suffix instead of phone number format.

Solution: Check the `chat_id` in your SQLite `message_log` table.

### Self-chat ignores bare text
This is expected in self-chat mode. Use `/send <text>` instead.

## Notes

- Only private chats are supported (no groups)
- Follow mode defaults to 2s minimum interval to reduce spam
- Snapshot output is formatted as code blocks