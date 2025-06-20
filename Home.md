"Bridge" – A bridge between the DDRaceNetwork game and external services.  
As of the writing of this page (06/20/2025), existing integrations include Telegram support.

---

## Basic Configuration

#### Econ
```yaml
nats:
  server:
    - nats://127.0.0.1:4222

econ:
  host: 127.0.0.1:8303
  password: econ_password  # Replace with actual Econ password

args:
  server_name: Fng
  message_thread_id: 1379  # Integer only (Telegram thread ID)
```

#### Handler
```yaml
nats:
  server:
    - nats://127.0.0.1:4222

paths:
  - from: tw.econ.read.*
    regex:
      - "\\[chat]: \\d+:-?\\d+:(.*): (.*)"       # Teeworlds chat format
      - "^\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2} I chat: \\d+:-?\\d+:([^:]+): (.*)$"  # DDNet chat format
      - "^\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2} I chat: \\*\\*\\* '(.*?)' (.*)$"     # DDNet join/leave 
    to:
      - tw.tg.{{message_thread_id}}  # Dynamic NATS topic for Telegram
    args:  # Merges with parent args
      server_name: Test

args: {}  # Inherited by all paths if not overridden
```

---

### How `args` Works

The `args` object is distributed hierarchically:
1. It starts at the **Econ** service level.
2. Merges with the `args` level of **Handler**.
3. Goes further from Handler to other places  