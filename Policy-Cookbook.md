# Policy Cookbook

Copy-paste recipes for `tgmcp.json`. The ids and usernames are placeholders. After each change, run `config check` and reconnect the MCP server. Every recipe assumes this skeleton:

```jsonc
{
  "enabled": true,
  "features": { "read": true },
  "chats": [ /* rules from the recipes */ ],
  "deny": [
    { "type": "bot", "name": "All bots (banks, services with login codes)" },
    { "id": 777000, "name": "Telegram service notifications (login codes!)" }
  ]
}
```

## Read-only access to one chat

```jsonc
"chats": [
  { "id": -1001234567890, "name": "Work group", "read": true }
]
```

Every other chat falls back to `defaults`, which is read off by default.

## A channel by username, with search

Search needs the global switch **and** the rule's feature:

```jsonc
"features": { "read": true, "search": true },
"chats": [
  { "username": "example_channel", "name": "Example channel", "read": true, "features": ["search"] }
]
```

`search_all` only returns results from chats that allow both read and search. Everything else is dropped silently.

## A forum group, only some topics

```jsonc
{ "id": -1009876543210, "name": "Community forum", "read": true, "topics": [1, 42] }
```

`read_messages` and `search_chat` drop messages from other topics. `read_topic` refuses topics that aren't listed. With writing enabled, `send_message` can only post into these topics and needs `topic_id`.

## Only the last N days

```jsonc
{ "username": "example_friend", "name": "Friend", "read": true, "sinceDays": 30 }
```

Or for every chat that falls back to the defaults: `"defaults": { "sinceDays": 7 }`. History stops at the cutoff. `get_message` and `download_media` refuse older messages.

## Media downloads for one chat

```jsonc
"features": { "read": true, "mediaDownload": true },
"limits": { "maxMediaMb": 20, "mediaRetentionDays": 3 },
"chats": [
  { "id": -1001234567890, "name": "Work group", "read": true, "features": ["media_download"] }
]
```

## Drafts for work chats (a human in the loop)

The assistant may propose messages, and you send them yourself:

```jsonc
"features": { "read": true, "send": true },
"chats": [
  { "id": -1001234567890, "name": "Work group", "read": true, "write": "draft" }
]
```

Then `tgmcp drafts`, `tgmcp approve <id>` and `tgmcp reject <id>`. See [Sending and Drafts](Sending-and-Drafts). Use `"write": "on"` only for chats where an immediate message *as you* is acceptable, e.g. your own Saved Messages.

## Push new messages from a chat (events)

```jsonc
"events": { "enabled": true, "maxPerMinute": 20 },
"chats": [
  { "id": -1001234567890, "name": "Work group", "read": true, "notify": true, "write": "draft" }
]
```

`notify` requires `read`. Combine it with `"write": "draft"` so replies are only proposals. See [Inbound Events](Inbound-Events).

## Reactions and read receipts

```jsonc
"features": { "read": true, "send": true, "react": true, "markRead": true },
"chats": [
  { "id": -1001234567890, "name": "Work group", "read": true, "write": "draft", "features": ["react", "mark_read"] }
]
```

Reactions are drafts by default, even in chats with `"write": "on"`. The effective mode is the stricter of the chat's `write` and `react.mode` (default `"draft"`).

Messages sent directly, reactions approved by you:

```jsonc
"features": { "read": true, "send": true, "react": true },
"chats": [ { "id": 123456789, "name": "Saved Messages", "read": true, "write": "on", "features": ["react"] } ],
"react": { "mode": "draft" }
```

To apply reactions immediately there too, set `"react": { "mode": "on" }`. `mark_read` acts immediately and clears your unread counters, so enable it only where that is fine.

## Forward from a work chat into Saved Messages

```jsonc
"features": { "read": true, "send": true, "forward": true },
"chats": [
  { "id": -1001234567890, "name": "Work group", "read": true, "features": ["forward"] },
  { "id": 123456789, "name": "Saved Messages", "write": "on" }
]
```

The destination needs no read access. Use `"write": "draft"` there if you want to approve each forward.

## Let the assistant fix or remove its own messages

```jsonc
"features": { "send": true, "editOwn": true, "deleteOwn": true },
"chats": [
  { "id": -1001234567890, "name": "Work group", "read": true, "write": "draft", "features": ["edit_own", "delete_own"] }
]
```

Only messages TgMcp itself sent can be touched. Deletions are always drafts, unless you set both `"write": "on"` for the chat and `"delete": { "mode": "on" }`.

## Summaries and translations

```jsonc
"features": { "read": true, "summarize": true, "translate": true },
"chats": [ { "id": -1001234567890, "name": "Work group", "read": true, "features": ["summarize", "translate"] } ]
```

These usually need Telegram Premium on the account.

## Message one new person by phone (with approval)

```jsonc
"features": { "send": true },
"contacts": { "mode": "draft" },
"limits": { "newChatsPerDay": 1 }
```

In the env file add `TGMCP_ContactsAllow=+15551234567`. Each first message waits for `tgmcp approve <id>`. Messaging strangers can get the account limited for spam, so keep the list short.

## Let the assistant propose joins (recommended)

```jsonc
"features": { "read": true, "join": true },
"join": { "mode": "draft" }
```

`join_chat` only saves a join draft. Check it with `tgmcp drafts`, then `tgmcp approve <id>` or `tgmcp reject <id>`. A joined chat stays closed until you add the rule that `join_chat` returns.

## Join only specific chats automatically

```jsonc
"features": { "join": true },
"join": { "mode": "on", "allow": ["@example_channel", "+InviteHash"] },
"limits": { "joinsPerHour": 2 }
```

Avoid `"allow": ["*"]`: any link in any message could then be joined.

## Deny bots and a whole folder

```jsonc
"deny": [
  { "type": "bot" },
  { "id": 777000 },
  { "folder": "Personal", "name": "Family and private chats" }
]
```

Deny always wins, even over an explicit allow rule, and the assistant only sees `denied by policy`. If the folder doesn't exist or folders can't be loaded, everything is denied until you fix it.

## Emergency off without editing the file

Add to the env file (or the `docker run` line), then reconnect:

```sh
TGMCP_Enabled=false
```

Env overrides win over the file. Other quick switches: `TGMCP_Features__Send=false` (no writing at all) and `TGMCP_Events__Enabled=false`. To cut access at Telegram's side, terminate the **TgMcp** session in Settings → Devices.

## Widening access safely

1. Start from the denial hint. It shows the exact rule to add, using the real chat id.
2. Prefer `id` selectors over `title`, since titles can be changed by others.
3. Add one capability at a time (`read`, then `search`, ...), each with its global switch.
4. Keep `deny` for bots and service notifications. Add a `folder` deny for chats that must never be touched.
5. Keep writing at `draft` until you trust the setup. Limit it with `topics` and `limits.sendsPerMinute`.
6. Keep `defaults.read` false. Allowing everything by default makes a mistaken assistant much more dangerous.
7. Run `config check` and look for "inactive" markers: a feature enabled in a rule but off globally does nothing.
