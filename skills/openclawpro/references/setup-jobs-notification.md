# Setup Jobs Notification

How to make cron jobs send their output to a specific Telegram thread (e.g. the "Jobs" thread).

## How It Works

The agent running inside the cron job does NOT send messages itself. It has no access to `sessions_send`, `curl`, or any messaging tool.

Instead, the **Gateway** handles delivery automatically:

1. Cron triggers an isolated session (`sessionTarget: "isolated"`)
2. The agent receives the prompt, does its work, produces a text response
3. The agent's **final response text** becomes the notification message
4. The Gateway reads the `delivery` config and routes that text to the specified channel/thread

This is the `"announce"` mode: the agent's output IS the delivered message.

## The `delivery` Field

Add `delivery` to any cron job config to auto-route the agent's output:

```json
{
  "action": "add",
  "job": {
    "name": "my-job",
    "schedule": { "kind": "every", "everyMs": 3600000 },
    "sessionTarget": "isolated",
    "payload": {
      "kind": "agentTurn",
      "message": "Do something and produce a summary"
    },
    "delivery": {
      "mode": "announce",
      "channel": "telegram",
      "to": "CHAT_ID:TOPIC_ID",
      "bestEffort": true
    }
  }
}
```

### Field Reference

| Field | Required | Description |
|-------|----------|-------------|
| `mode` | yes | `"announce"` - agent output becomes the delivered message |
| `channel` | yes | `"telegram"` (only supported channel for now) |
| `to` | yes | Target in format `"CHAT_ID:TOPIC_ID"` |
| `bestEffort` | no | `true` = job succeeds even if delivery fails (recommended) |

### Finding CHAT_ID and TOPIC_ID

- **CHAT_ID**: The Telegram chat/group ID (e.g. `123456789` for DM, `-1001234567890` for a group)
- **TOPIC_ID**: The thread/topic ID within the chat (e.g. `42` for the Jobs thread)

To find your target, check the OpenClaw config:
```bash
cat ~/.openclaw/openclaw.json | jq '.channels.telegram'
```

Or check existing cron jobs:
```
Use the cron tool with action: "list"
```

### Common Targets

| Target | Format |
|--------|--------|
| DM + Jobs thread | `"123456789:42"` |
| Group chat (no thread) | `"-1001234567890"` |
| Group + specific topic | `"-1001234567890:TOPIC_ID"` |

## Example: Memory Swap Job with Notification

```json
{
  "action": "add",
  "job": {
    "name": "memory-swap",
    "schedule": { "kind": "cron", "cron": "0 */6 * * *" },
    "sessionTarget": "isolated",
    "model": "gpt-5.4-mini",
    "payload": {
      "kind": "agentTurn",
      "message": "Read recent sessions and update memory files. Output a brief summary of what changed."
    },
    "delivery": {
      "mode": "announce",
      "channel": "telegram",
      "to": "123456789:42",
      "bestEffort": true
    }
  }
}
```

## Key Rules

- The agent does NOT send messages. It just produces text output.
- Whatever the agent outputs as its final response = the Telegram message.
- If `bestEffort: true`, a delivery failure (wrong thread, network issue) won't fail the job.
- If `bestEffort: false` or omitted, delivery failure = job failure.
- Without a `delivery` field, the cron job runs silently (no notification).

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| No message appears | Missing `delivery` field | Add `delivery` to job config |
| Message goes to wrong thread | Wrong TOPIC_ID | Check topic ID in Telegram |
| Job fails on delivery | `bestEffort` not set | Add `"bestEffort": true` |
| Agent tries to send messages | Agent has messaging tools | Not needed - remove tool usage from prompt, delivery handles it |
