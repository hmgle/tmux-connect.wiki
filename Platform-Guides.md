# Platform Guides

This page provides an overview of all supported chat platforms. Each platform has its own setup guide with detailed configuration instructions.

## Supported Platforms

| Platform | Build Tag | Authentication | Guide |
|----------|-----------|----------------|-------|
| Telegram | `telegram` | Bot token | [[Telegram Setup]] |
| Feishu | `feishu` | App ID + App Secret | [[Feishu Setup]] |
| Slack | `slack` | Bot token + App token | [[Slack Setup]] |
| Discord | `discord` | Bot token | [[Discord Setup]] |
| WhatsApp | `whatsapp` | Paired device session | [[WhatsApp Setup]] |
| Weixin | `weixin` | iLink bearer token | [[Weixin Setup]] |

## Selective Builds

By default, all platforms are compiled into the binary. To build with specific platforms:

```bash
# Only Telegram and Discord
make build PLATFORMS_INCLUDE=telegram,discord

# Exclude heavy integrations
make build EXCLUDE=feishu,whatsapp
```

## Running Multiple Platforms

Each `daemon run` process handles one platform. Run multiple daemons for multiple platforms:

```bash
./tmux-connect daemon run --platform telegram --db ~/.tmux-connect/tg.db &
./tmux-connect daemon run --platform slack --db ~/.tmux-connect/slack.db &
./tmux-connect daemon run --platform discord --db ~/.tmux-connect/discord.db &
```

## Common Commands

All platforms support these commands:

| Command | Description |
|---------|-------------|
| `/panes` | List available panes |
| `/select %N` | Select a pane |
| `/snapshot` | Capture pane output |
| `/follow` | Stream pane updates |
| `/unfollow` | Stop streaming |
| `/send <text>` | Send text to pane |
| `/keys` | List available key commands |

## Plain Text Mode

Configure how bare text messages are handled:

- `type` (default): text is sent as raw input
- `execute`: text is sent + Enter pressed

```bash
./tmux-connect daemon run --platform telegram \
  --plain-text-mode execute \
  --plain-text-echo snapshot
```

## Allowlist

Restrict access to specific chats:

```bash
# Telegram
--allow-chat telegram:123456789

# Discord
--allow-chat discord:123456789012345678

# Slack
--allow-chat slack:C12345678

# WhatsApp
--allow-chat whatsapp:8613800138000@s.whatsapp.net
```

## Finding Your Chat ID

1. Leave allowlist empty initially
2. Send a test message to your bot
3. Query the SQLite database:

```bash
sqlite3 ~/.tmux-connect/tmux-connect.db \
  "SELECT chat_id FROM message_log ORDER BY id DESC LIMIT 1"
```