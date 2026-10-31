# FAQ

**Is this a bot?**
No. TgMcp is a *user-account* client: it acts as you, on your own account, through TDLib. That's what lets it read your chats, and why it is policy-gated.

**Does it send my messages to anyone?**
TgMcp itself only talks to Telegram and to the MCP client on stdin/stdout. What the assistant does with the data it receives depends on your assistant setup. Only grant access to chats you're comfortable sharing with it.

**Can the assistant change its own permissions?**
No. The policy is a read-only mounted file plus environment variables. No tool can change it, and messages asking for it are treated as untrusted data.

**Why do I need my own api_id/api_hash?**
Telegram requires every client to identify itself. Using your own keeps you in control and lets you revoke them.

**Where is my session stored?**
In the Docker volume, under `/data/tdlib`, encrypted with `TGMCP_DatabaseKey`. The session appears as **TgMcp** in Telegram → Settings → Devices, where you can terminate it.

**Does TgMcp log my messages?**
No. Logs and the audit log contain ids, counts, rules and lengths, never message text, titles or queries.

**Can it send messages without me approving them?**
Only in chats where you set `"write": "on"` *and* turned on `features.send`. With `"write": "draft"`, it only saves drafts that you send with `tgmcp approve`.

**Can it join groups or channels?**
Only if you turn it on: `"features": { "join": true }` plus `"join": { "mode": "draft" }` (you approve each join) or `"mode": "on"` with an allow list. Joining never grants read access by itself.

**What happens if my config has a typo?**
The config becomes invalid and **everything is denied**. `config check` shows the exact key, e.g. `chats[2].reed: unknown key`.

**Why does it say "denied by policy" without details?**
A deny rule matched. Deny rules are hard blocks, so TgMcp doesn't reveal anything about those chats, not even a hint.

**Can I run several assistants at once?**
Not on the same data directory. TDLib allows only one process per database. Each additional instance needs its own volume and its own login, and therefore its own session.

**Does it support summaries and translations?**
Yes: `summarize_message` and `translate_message` use Telegram's own AI features. They usually need Telegram Premium on the account; otherwise Telegram's error is returned.

**Can it message someone who has no username?**
Only by phone number, and only if you opt in: `"contacts": { "mode": "draft" }` plus the number in the environment variable `TGMCP_ContactsAllow`. You approve each first message. Messaging strangers risks spam limits on your account.

**Which platforms are supported?**
Linux x64 and arm64 (Docker), via `tdlib.native.linux-x64` and `tdlib.native.linux-arm64`.

**How do I turn it off quickly?**
Set `TGMCP_Enabled=false` in the env file and reconnect, or terminate the TgMcp session in Telegram.

**Is this affiliated with Telegram or Anthropic?**
No. It is an independent MIT-licensed project.
