# Sending and Drafts

`send_message` sends plain text **as you**: recipients can't tell that an assistant wrote it. TgMcp therefore puts two gates in front of it: the global `features.send` switch and a per-chat `write` mode.

## Write modes

| `write` | What `send_message` does |
|---|---|
| `"off"` (default) | Refuses. The error shows how to change the rule, e.g. `set "write": "draft" … or "write": "on" in that rule`. |
| `"draft"` | Sends **nothing**. Saves a draft and returns its id: `draft 1a2b3c4d saved; the owner sends it with tgmcp approve 1a2b3c4d`. |
| `"on"` | Sends immediately through TDLib and waits up to 60 s for Telegram's confirmation. Returns the final `message_id`. |

These apply too:

- Deny rules always win, with only `denied by policy`.
- `topics` restrict where messages may go: `topic_id` is required and must be listed, and a reply target must be in an allowed topic.
- `limits.sendsPerMinute` (default 10) applies per chat, sent or drafted, in addition to `limits.ratePerMinute`.
- Text is 1–4096 characters of plain text. No formatting is parsed and link previews are disabled.
- The audit log records `sent, length N` or `draft <id> saved, length N`, never the text.

If a send times out, the result says the message was queued but not confirmed. **Check the chat before retrying**, or you may send a duplicate.

## Forward, edit and delete drafts

- `forward_message` into a chat with `"write": "draft"` saves a `forward` draft (`FORWARD 2 message(s) from chat … to chat …`).
- `edit_message` with `"write": "draft"` saves an `edit` draft (`EDIT message 42 …` plus the new text).
- `delete_message` **always** saves a `delete` draft (`DELETE 1 message(s) … (only for you)` or `FOR EVERYONE`), unless the chat has `"write": "on"` and `"delete": { "mode": "on" }`.

`approve` re-checks everything first: the policy, the sent-log for edits and deletes, message visibility, and Telegram's own permissions.

## Phone-message drafts

With `"contacts": { "mode": "draft" }`, `send_message` with `phone` saves a `phone_message` draft. `tgmcp drafts` shows it as `NEW CONTACT +15551234567 "Name" text…`; this is the owner's own terminal, so the number is shown. Nothing is imported until `approve`, which re-checks `contacts.mode` and `TGMCP_ContactsAllow`, imports exactly one contact, applies deny rules to the resulting chat, and sends.

## The sent-log

Every message TgMcp sends is remembered in `/data/sent-log.json`: chat and message ids only, no text, owner-only, at most 10,000 entries. This covers `send_message` with `"write": "on"`, approved message drafts, and forwards. `edit_message` and `delete_message` only accept messages in this log. Messages you send from other apps are never touched.

## Reaction drafts

In a chat with `"write": "draft"`, `react` saves a draft of kind `reaction` (`REACT 👍 on message 42 in chat …` in `tgmcp drafts`). `approve` re-checks the policy, the message's visibility and the available reactions before applying it.

## Join drafts

With `"join": { "mode": "draft" }`, `join_chat` saves a draft of kind `join` in the same store. `tgmcp drafts` lists it as `JOIN @name "Title" (channel, N members)`; invite links are shown only as a hash prefix. `approve` re-checks `features.join`, that `join.mode` isn't `off`, and deny rules on the resolved chat, then joins. `reject` deletes the draft.

## Drafts on disk

Drafts are stored as `/data/drafts/<id>.json`. The directory is 0700 and each file is 0600, so only the container user can read them. A draft contains the chat id and title, the text, the reply/topic ids, the silent flag and the creation time. The id is 8 hex characters.

## Owner commands

Run these with the same env file and volumes as the server:

```sh
DRUN="docker run --rm --env-file /etc/tgmcp/tgmcp.env -v /etc/tgmcp/tgmcp.json:/config/tgmcp.json:ro -v tgmcp-data:/data tgmcp:<tag>"

$DRUN drafts             # id, created (UTC), chat id and title, first 80 characters
$DRUN approve 1a2b3c4d   # sends it as you, then deletes the draft
$DRUN reject 1a2b3c4d    # deletes it without sending
```

- **`approve`** checks the policy **again**. If the chat is now denied, has `write: "off"`, or `features.send` is off, nothing is sent and the draft is kept. Approval goes through the normal pipeline: the audit record has the tool name `approve`, and the rate limit applies.
- **`reject`** deletes the draft and writes an audit record (`reject`).
- **`drafts`** and **`reject`** don't need Telegram and work at any time.

## The database lock (one process per data directory)

TDLib allows only one process to open a database. `approve` and `login` start TDLib, so they need the database to be free:

- Once the MCP server has made a Telegram call (or at startup, with [inbound events](Inbound-Events) enabled), it holds the lock until it exits.
- Stop it first: disconnect it in Claude Code (`/mcp`), or close the session that started it.
- If the lock is held, the command fails right away with:
  `Telegram unavailable: the TDLib database is in use by another tgmcp process for this data directory (only one may run at a time: stop or disconnect the MCP server before tgmcp login / tgmcp approve, or the other way round)`
- The same message appears in tool results if the server starts while `login` or `approve` holds the lock.

## Recommended setup

- Use `"draft"` for anything where a mistaken message would hurt: work chats, groups, other people.
- Use `"on"` only for low-risk targets, e.g. Saved Messages, or a chat with yourself for reminders.
- Combine with `topics` in forums and keep `limits.sendsPerMinute` low.
- When [inbound events](Inbound-Events) are on, every event carries `write_mode`, so the assistant knows whether a reply would be sent, drafted, or refused.
