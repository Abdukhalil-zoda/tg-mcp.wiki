# Troubleshooting

Start with `config check`. It never contacts Telegram and shows the file, every value's source, the rules, and whether credentials and a session exist:

```sh
docker run --rm --env-file /etc/tgmcp/tgmcp.env -v /etc/tgmcp/tgmcp.json:/config/tgmcp.json:ro \
  -v tgmcp-data:/data tgmcp:<tag> config check
```

Server logs go to **stderr**. In Claude Code, see the MCP server logs (`/mcp`, or run the `docker run …` line yourself and watch stderr).

## "Telegram unavailable: not logged in: the owner must run `tgmcp login` first"

There is no session in `/data/tdlib`. Run `login` interactively with **the same volume** the server uses (`-v tgmcp-data:/data`). If the error says `not logged in (AuthorizationStateWaitPhoneNumber)`, the database exists but the login never finished. Run `login` again.

## "Telegram unavailable: TGMCP_ApiId/TGMCP_ApiHash are not set …" or "TGMCP_DatabaseKey … is not set"

The env file isn't passed (`--env-file`) or a value is missing. Values in `--env-file` are taken literally: don't quote them. The database key must be the **same** one used at login, otherwise TDLib can't open the database.

## "… the TDLib database is in use by another tgmcp process …"

Only one process may open the database. The MCP server holds it after its first Telegram call (or from startup when inbound events are on). Disconnect the server (`/mcp` in Claude Code, or close the session) before `login` or `approve`, or the other way round. Check `docker ps` for leftover `tgmcp` containers.

## "denied by policy: config invalid (…)"

Run `config check`; it lists every error with the JSON path or env variable. Common causes:
- typos (`reed`);
- two selectors in one rule;
- `"notify": true` without `"read": true`;
- a secret in the file;
- a relative `media.dir`;
- `TGMCP_ConfigFile` pointing to a missing file.

## "config file /config/tgmcp.json: cannot be read or parsed (Permission denied)"

The container runs as uid 1654. Make the file readable: `sudo chown root:1654 /etc/tgmcp/tgmcp.json && sudo chmod 0640 /etc/tgmcp/tgmcp.json`. If the message mentions a parse error, check for unbalanced braces or quotes. Comments and trailing commas are fine.

## "denied by policy" with nothing else

A deny rule matched (`type`, `id`, `username` or `folder`). This is intentionally opaque. Look at your `deny` list. Chats in a folder named in a `folder` deny rule are always denied.

## "denied by policy: chat folder deny rules could not be evaluated, so everything is denied …"

A `deny` rule names a folder that doesn't exist (folder titles are exact), or folders couldn't be loaded yet. Fix the title or remove the rule. Folders refresh every 5 minutes.

## "telegram error 429: FLOOD_WAIT …"

Telegram asks you to slow down. TgMcp already waits and retries short waits (≤ 60 s each, ≤ 120 s in total). Longer waits are reported instead of retried. Lower `limits.ratePerMinute`, avoid large `search_all` / `list_chats` calls, and wait for the time Telegram stated.

## "rate limit exceeded (30/min)" / "send limit for this chat reached"

These are TgMcp's own limits (`limits.ratePerMinute`, `limits.sendsPerMinute`). Wait, or raise them carefully.

## "denied: the audit log cannot be written …"

`/data` (or `TGMCP_AuditPath`) isn't writable, e.g. a bind-mounted directory not owned by uid 1654, or a full disk. Fix the permissions with `chown -R 1654:1654 <dir>`.

## Events are not arriving

Check in this order:
1. `config check` shows `events: ON -> notify from …`. If it says `no rule`, add `"notify": true` (with `"read": true`) to a rule.
2. Claude Code was started with the channel flag, e.g. `claude --dangerously-load-development-channels server:tg`, and you confirmed the warning. Without it, events are silently dropped.
3. The server is logged in. stderr shows `inbound events: Telegram started, listening for new messages`, not `Telegram not ready`.
4. The chat isn't denied, the message is incoming (or `includeOutgoing` is on), and bot/channel chats have an **explicit** rule.
5. `sinceDays` / `topics` don't exclude the message.
6. The audit log shows `event` records. If you see `event_dropped`, raise `events.maxPerMinute`.

## The media path doesn't exist on the host

`download_media` returns a path inside the container. Bind-mount a host folder and set `media.dir` / `media.hostDir` (see [Configuration](Configuration#media)), then use `host_path`.

## Something else

Open an issue using the bug report form, with redacted config and logs. Never include credentials, session files or real chat ids.
