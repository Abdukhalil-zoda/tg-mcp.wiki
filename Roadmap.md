# Roadmap

Planned items are tracked as GitHub issues. Many are labeled `good first issue` or `help wanted`: look for them in the [issue tracker](https://github.com/Abdukhalil-zoda/tg-mcp/issues).

## Done (0.1.0, unreleased)

- Read tools: `list_chats`, `read_messages`, `read_topic`, `get_message`, `search_chat`, `search_all`, `download_media`
- JSON policy file with comments, env overrides, strict validation, `config check` with sources
- Deny rules by id, username, type and folder; actionable denial hints (opaque for deny hits)
- `sinceDays`, `topics`, listing modes, per-call caps, global rate limit, media size cap and retention
- Audit log without content, failing closed
- `send_message` with `off` / `draft` / `on`, plus `drafts` / `approve` / `reject` and database-lock detection
- Inbound events through Claude Code channels: notify rules, rate limit with summaries, catch-up, server instructions
- `join_chat` / `preview_chat` with a fail-closed `join` policy (off / draft / allow-listed on) and `limits.joinsPerHour`
- Hardened Docker image, CI with smoke tests, community files

## Planned

| Item | Notes |
|---|---|
| Reactions | `react` feature: add or remove an emoji reaction (TDLib `addMessageReaction` / `removeMessageReaction`) |
| Mark as read | `mark_read` feature (`viewMessages`) |
| Edit / delete own messages | `edit_own`, `delete_own`; only messages sent by the owner, and only in allowed chats |
| Forward | `forward` feature; both source and target chats must allow it |
| Pin | `pin` feature (`pinChatMessage` / `unpinChatMessage`) |
| Summarize / translate | reserved features; likely need Telegram Premium server-side APIs |
| Contacts import by phone | carefully gated, single contact at a time (no bulk, no export) |
| Integration tests | TDLib test DC or recorded fixtures, without real accounts |
| Prebuilt images | signed images on a registry, pinned by digest |
| Outgoing-event temp id fix | with `events.includeOutgoing`, own messages can show up first with TDLib's temporary id; emit or track the final id after `updateMessageSendSucceeded` |

Never planned (by design): payments/Stars/gifts, bot buttons and inline queries, account/privacy/2FA/session settings, leaving/deleting chats, admin actions, Business settings, contact export, bulk operations. See [Security Model](Security-Model#what-is-never-implemented).
