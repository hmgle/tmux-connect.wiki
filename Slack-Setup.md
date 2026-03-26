# Slack Setup

## Prerequisites

- `tmux` installed with an existing target pane
- A Slack app with:
  - Bot token (`xoxb-...`)
  - App-level token (`xapp-...`) with Socket Mode enabled

## Required Slack App Settings

Enable Socket Mode in your Slack app. Add these bot scopes:

- `app_mentions:read`
- `chat:write`
- `files:write`
- `im:history`
- `im:read`

Subscribe to bot events:
- `app_mention`
- `message.im`

**No public webhook required** — Socket Mode handles connectivity.

## Quick Start

```bash
./tmux-connect daemon run \
  --platform slack \
  --slack-bot-token "xoxb-..." \
  --slack-app-token "xapp-..." \
  --db ~/.tmux-connect/tmux-connect.db
```

## Configuration

### TOML Config

```toml
[daemon]
platform = "slack"
db = "/home/user/.tmux-connect/tmux-connect.db"
plain_text_mode = "execute"

[daemon.slack]
bot_token = "xoxb-..."
app_token = "xapp-..."
command_prefix = "tmux:"
```

## Slack-Specific Flags

| Flag | Description |
|------|-------------|
| `--slack-bot-token` | Bot token (`xoxb-...`) |
| `--slack-app-token` | App token (`xapp-...`) |
| `--slack-command-prefix` | Command prefix (default: `tmux:`) |

## Using the Bot

### In DMs
- Send commands directly: `tmux: panes`
- Plain text targets the current pane

### In Channels
- Mention the bot to start a managed thread
- Use `@tmux-connect panes` or `tmux: panes`
- Follow-up commands continue in that thread

## Commands

| Command | Description |
|---------|-------------|
| `tmux: panes` | List panes |
| `tmux: select %N` | Select a pane |
| `tmux: current` | Show current pane |
| `tmux: snapshot [image\|text]` | Capture output |
| `tmux: send <text>` | Send text |
| `tmux: keys <key...>` | Send tmux keys |
| `tmux: enter [text]` | Send Enter |
| `tmux: ctrlc` | Send Ctrl+C |
| `tmux: follow on\|off` | Stream updates |

## Allowlist Format

```text
slack:D12345678    # DM
slack:C12345678    # Channel
```

## Troubleshooting

```bash
# Check daemon health
./tmux-connect daemon doctor --platform slack \
  --slack-bot-token "$TOKEN" \
  --slack-app-token "$APP_TOKEN"

# If snapshot images fail, check bot has files:write scope
```