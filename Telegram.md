# Telegram Bridge (Sending/Receiving)

## Core Configuration
```yaml
nats:
  server:
    - nats://127.0.0.1:4222  # NATS server connection

bot:
  token:
    - TOKEN  # Your Telegram bot token

# Optional message formatting:
# format:
#   text:
#     - format: "{{2}}[{{from.username}}] {{0}}"  # Message template
#       escape: true  # HTML escaping
#     - format: "say \"{{1}}\""  # In-game command
#   reply:
#     - format: "{{2}}[{{reply_to_message.message_id}}] [{{reply_to_message.from.username}}] {{0}}"
#   media: "[MEDIA] "  # Media prefix
#   sticker: "[STICKER] "  # Sticker prefix
# args: {}  # Additional arguments
```

## Configuration Examples

### Basic Setup
```yaml
nats:
  server:
    - nats://127.0.0.1:4222
bot:
  token:
    - YOUR_BOT_TOKEN_HERE
```

### Reader Configuration (Auto Mode)
```yaml
nats:
  server:
    - nats://127.0.0.1:4222
  from:
    - "tw.DDnet.I.chat"  # Subscribe to game chat

bot:
  token:
    - TOKEN
```

### Writer Configuration (Custom Formatting)
```yaml
nats:
  server:
    - nats://127.0.0.1:4222

bot:
  token:
    - TOKEN

format:
  text:
    - format: "{{2}}[{{from.username}}] {{0}}"  # Format: [Username] Message
      escape: true  # Enable HTML escaping
    - format: "say \"{{1}}\""  # Game command format
  reply:
    - format: "{{2}}[{{reply_to_message.message_id}}] [{{reply_to_message.from.username}}] {{0}}"
      escape: true
    - format: "say \"{{1}}\""
  media: "[MEDIA] "  # Media message prefix
  sticker: "[STICKER] "  # Sticker message prefix
```

## Formatting Variables
| Variable | Description |
|----------|-------------|
| `{{0}}` | Original raw message before any formatting |
| `{{1}}` | Result of previous formatting step |
| `{{2}}` | additional prefix (MEDIA/STICKER/etc.) |
| `{{from.username}}` | Telegram sender username |
| `{{reply_to_message.*}}` | Original message metadata |