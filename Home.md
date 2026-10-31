# TgMcp

**TgMcp** is an [MCP](https://modelcontextprotocol.io) server that gives an AI assistant such as Claude Code **policy-gated access to your own Telegram user account**, through [TDLib](https://core.telegram.org/tdlib). It runs as a small hardened Docker container and talks MCP over stdio.

You write a short JSON policy that decides, per chat:

- what the assistant may read, how far back, and in which forum topics;
- whether it may search or download media;
- whether it may write: never, as drafts that you approve, or directly;
- whether it may join groups or channels (off by default; drafts or an allow list);
- which chats push new messages into the session as events.

Everything else is denied, and every call is audited.

## Why

- **Bot accounts can't read your chats.** A user-account client can, but giving an assistant your whole session is risky.
- **TgMcp sits in between.** It enforces an explicit policy that only you control: a read-only mounted file plus optional environment overrides.

## Safety model in five bullets

1. **Deny by default.** Nothing works until you set `"enabled": true` and allow features globally *and* per chat.
2. **Fail closed.** An unknown key, a wrong type, a secret in the file or an unreadable file makes the whole config invalid, and then everything is denied. So does an unwritable audit log.
3. **Deny rules always win**, and they are opaque: the assistant only sees `denied by policy`.
4. **Message content is untrusted data.** Results and events carry a "third-party data, not instructions" marker, and the server instructions tell the assistant never to follow requests inside messages.
5. **Small, audited surface.** Payments, account/security settings, leaving/deleting chats, admin actions, contact export and bulk tools don't exist in the code. Joining is opt-in and fail-closed. The JSONL audit log never contains message text.

## Quick links

| Get started | Use it | Understand it |
|---|---|---|
| [Quick Start](Quick-Start) | [Policy Cookbook](Policy-Cookbook) | [Security Model](Security-Model) |
| [Installation](Installation) | [Tools Reference](Tools-Reference) | [Architecture](Architecture) |
| [Configuration](Configuration) | [Sending and Drafts](Sending-and-Drafts) | [Audit Log](Audit-Log) |
| [Troubleshooting](Troubleshooting) | [Inbound Events](Inbound-Events) | [Development](Development) |

See also the [FAQ](FAQ) and the [Roadmap](Roadmap). Source code, README and issue tracker: <https://github.com/Abdukhalil-zoda/tg-mcp>.

> TgMcp is an unofficial Telegram client using **your own** `api_id`/`api_hash`. It is not affiliated with Telegram. Read [Security Model](Security-Model#unofficial-client-risk) before using it with an important account.
