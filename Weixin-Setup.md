# Weixin (iLink) Setup

Weixin uses the Tencent iLink bot HTTP gateway for personal Weixin integration.

## Key Differences

- Setup is a config-time flow: use `daemon weixin setup|bind`, then run
- Outbound messages require a per-user `context_token`
- The operator must message the bot first before replies work

## Setup Methods

### QR Login

```bash
./tmux-connect daemon weixin setup
```

### Bind Existing Token

```bash
./tmux-connect daemon weixin bind --token 'your-ilink-bearer-token'
```

## Quick Start

```bash
./tmux-connect daemon run \
  --platform weixin \
  --weixin-token "$TMUXCONN_WEIXIN_TOKEN" \
  --db ~/.tmux-connect/tmux-connect.db
```

## Configuration

### TOML Config

```toml
[daemon]
platform = "weixin"
db = "/home/user/.tmux-connect/tmux-connect.db"
allow_chats = ["weixin:user@im.wechat"]

[daemon.weixin]
token = "ilink-bearer-token"
base_url = "https://ilinkai.weixin.qq.com"
cdn_base_url = "https://novac2c.cdn.weixin.qq.com/c2c"
```

## Weixin-Specific Flags

| Flag | Description |
|------|-------------|
| `--weixin-token` | iLink bearer token |
| `--weixin-base-url` | iLink API URL |
| `--weixin-route-tag` | Optional route tag |

## First Message Requirement

⚠️ **The Weixin user must send a message first before the bot can reply.**

Why:
- Each inbound message carries a `context_token`
- Replies must send that token back unchanged
- The daemon caches tokens per user in SQLite

## Commands

| Command | Description |
|---------|-------------|
| `/panes` | List panes |
| `/select <pane>` | Select a pane |
| `/snapshot` | Capture output (text only) |
| `/send <text>` | Send text |
| `/keys <key...>` | Send tmux keys |
| `/enter [text]` | Send Enter |
| `/follow on\|off` | Stream updates |

## Allowlist Format

```text
weixin:user@im.wechat
```

## Current Scope

### Supported
- QR login and token bind CLI
- Inbound text commands
- Outbound text replies
- `/snapshot` in text format
- Persisted cursor and context tokens

### Not Yet Supported
- Inbound media attachments
- Proactive sends to new users
- Snapshot images (iLink renders them as gray boxes)

## Common Issues

### "context_token missing"
The user hasn't sent a message since the daemon started. Send any message first.

### "chat is not allowed"
Your allowlist doesn't match the actual iLink user ID. Use the exact value from `message_log`.