# Audit Log

TgMcp appends one JSON object per line to `/data/audit.jsonl` (change it with `TGMCP_AuditPath`). The log answers "what did the assistant do, where, and was it allowed?" **without** storing message text, chat titles or search queries.

The audit log **fails closed**:
- if the file can't be opened for appending, every tool call is denied before anything is sent to Telegram;
- if a record can't be written after a call, the result is withheld;
- events aren't delivered without their record.

## Call records

| Field | Type | Meaning |
|---|---|---|
| `ts` | string | UTC time (ISO 8601, round-trip format) |
| `tool` | string | `list_chats`, `read_messages`, `read_topic`, `get_message`, `search_chat`, `search_all`, `download_media`, `send_message`, `approve`, `reject`, `event`, `event_catch_up`, `event_dropped` |
| `chat` | number or null | target chat id, if any |
| `count` | number | items returned / sent / dropped |
| `allowed` | bool | the policy decision (`true` also for allowed calls that failed later, e.g. a Telegram error) |
| `rule` | string | matched rule: `global`, `limits`, `defaults`, `chats[0] id=-1001234567890`, `deny[1] type=bot`, `telegram`, `arguments`, `storage`, `owner`, `events` |
| `reason` | string | short, content-free outcome: `ok`, `read=false`, `feature search not enabled for this chat`, `rate limit exceeded (30/min)`, `sent, length 42`, `telegram error 429`, … |

## Start record

Written when the server starts:

| Field | Meaning |
|---|---|
| `event` | `start` |
| `version` | TgMcp version |
| `config_sha256` | sha256 of the normalized effective config (names/notes and secrets excluded) |
| `config_file`, `config_file_found` | which policy file was used |
| `config_valid`, `enabled`, `errors` | validation result (errors name keys only, never secret values) |

## Examples

```json
{"ts":"2030-01-15T09:30:01.1234567Z","event":"start","version":"0.1.0","config_sha256":"583a82…","config_file":"/config/tgmcp.json","config_file_found":true,"config_valid":true,"enabled":true,"errors":[]}
{"ts":"2030-01-15T09:31:12.0000000Z","tool":"read_messages","chat":-1001234567890,"count":20,"allowed":true,"rule":"chats[0] id=-1001234567890","reason":"ok"}
{"ts":"2030-01-15T09:31:40.0000000Z","tool":"read_messages","chat":333,"count":0,"allowed":false,"rule":"deny[0] type=bot","reason":"denied by rule"}
{"ts":"2030-01-15T09:32:05.0000000Z","tool":"search_all","chat":null,"count":3,"allowed":true,"rule":"per-chat","reason":"ok, 5 dropped by policy"}
{"ts":"2030-01-15T09:33:00.0000000Z","tool":"send_message","chat":-1001234567890,"count":1,"allowed":true,"rule":"chats[0] id=-1001234567890","reason":"draft 1a2b3c4d saved, length 9"}
{"ts":"2030-01-15T09:40:00.0000000Z","tool":"approve","chat":-1001234567890,"count":1,"allowed":true,"rule":"chats[0] id=-1001234567890","reason":"draft 1a2b3c4d approved and sent, length 9"}
{"ts":"2030-01-15T09:41:00.0000000Z","tool":"event","chat":-1001234567890,"count":1,"allowed":true,"rule":"chats[0] id=-1001234567890","reason":"message 4243, length 57"}
{"ts":"2030-01-15T09:42:00.0000000Z","tool":"event_dropped","chat":null,"count":12,"allowed":false,"rule":"events","reason":"rate limit (events.maxPerMinute)"}
```

## Reading it

```sh
docker run --rm -v tgmcp-data:/data --entrypoint sh tgmcp:<tag> -c 'tail -n 50 /data/audit.jsonl'
# denied calls only (on the host, with jq)
docker run --rm -v tgmcp-data:/data --entrypoint cat tgmcp:<tag> /data/audit.jsonl | jq -c 'select(.allowed == false)'
```

## Retention advice

- The log grows without bound, so TgMcp never deletes it. Rotate it yourself: stop the server, move `audit.jsonl` aside (a new file is created on the next write), and compress or archive the old one.
- It contains chat ids and timing metadata, which is sensitive in itself. Keep it in the data volume, back it up encrypted, and delete old archives when you no longer need them (e.g. after 90 days).
- Compare `config_sha256` across restarts to spot policy changes.
