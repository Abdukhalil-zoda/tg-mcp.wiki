# Configuration

The policy lives in a JSON file. Environment variables can override it, and secrets come only from the environment. The commented template [`tgmcp.example.jsonc`](https://github.com/Abdukhalil-zoda/tg-mcp/blob/development/tgmcp.example.jsonc) documents every option inline. This page is the full reference.

## Sources and precedence

```
built-in defaults  <  JSON file  <  TGMCP_* environment variables
```

- **File.** The path comes from `TGMCP_ConfigFile` (default `/config/tgmcp.json`). It is JSON with `//` and `/* */` comments and trailing commas allowed. Keys are case-insensitive, and camelCase is the convention.
- **Missing file:**
  - the default file is missing → the environment alone is used;
  - `TGMCP_ConfigFile` (or a `config check <file>` argument) points to a missing file → the config is **invalid**;
  - the file exists but can't be read or parsed → **invalid**.
- **Environment overrides** use the same keys with the prefix `TGMCP_`, `__` for nesting and `N` for list positions: `TGMCP_Limits__RatePerMinute=10`, `TGMCP_Chats__0__Read=false`. An env variable replaces the file value at that key *and everything below it*: `TGMCP_Chats__0__Features=` clears a file array. Env lists are comma-separated.
- **Environment only:** `ApiId`, `ApiHash`, `DatabaseKey` / `DatabaseKeyFile`, `ConfigFile`, `DataDir`, `AuditPath`. If they appear in the file, the config is invalid.

The policy is read **once at start**. After editing, run `config check` and reconnect the MCP server.

## How a call is decided

1. `enabled` (master switch)
2. `features.<x>`: the global switch for the capability
3. `deny`: if any rule matches, the call is denied (opaque `denied by policy`)
4. `chats`: the **first** rule whose selector matches; otherwise `defaults`. Keys a rule leaves out come from `defaults`.
5. The rule's `read` / `write` / `features`, then `sinceDays` and `topics`
6. `limits`

A feature works only if it is enabled in `features` **and** in the chat's rule (or the defaults).

## Sections and keys

### `enabled`
`bool`, default `false`. When false, every call is denied.

### `features` (global switches)
All `bool`, default `false`: `read`, `search`, `mediaDownload`, `send`, `join`, `markRead`, `react`, `forward`, `editOwn`, `deleteOwn`, `summarize`, `translate`, plus the reserved `pin`. Reserved switches are validated but don't do anything yet.

### `defaults`
| Key | Values | Default |
|---|---|---|
| `read` | bool | `false` |
| `write` | `"off"` / `"draft"` / `"on"` | `"off"` |
| `features` | list: `search`, `media_download`, `mark_read`, `react`, `forward`, `edit_own`, `delete_own`, `summarize`, `translate` (+ reserved `pin`) | `[]` |
| `sinceDays` | integer ≥ 1 or `null` | `null` (no limit) |
| `notify` | bool. Push new messages as events. Needs `read`. Never applies to bot/channel chats or bot senders. | `false` |

### `chats` (allow rules, first match wins)
Each rule has **exactly one selector**:

| Selector | Matches |
|---|---|
| `id` | chat id (number; supergroups and channels start with `-100`) |
| `username` | public username, `@` optional, case-insensitive |
| `title` | exact chat title (fragile: anyone with rights can rename a group) |

Optional `name` / `note` is free text for humans, shown by `config check` and in denial hints. It is never used for matching.

Permission keys are the same as in `defaults` (`read`, `write`, `features`, `sinceDays`, `notify`) plus `topics`, a list of forum topic ids. An empty or missing list means all topics. `topics` also restricts where `send_message` may post. A rule's `features` list *replaces* the defaults, and `[]` means none.

### `deny` (hard blocks, always win)
Exactly one of `id`, `username`, `type` (`private` | `group` | `channel` | `bot`) or `folder` (the chat folder title), plus optional `name`/`note`.

- **Chat kinds:**
  - `private`: people, secret chats and Saved Messages;
  - `group`: basic groups and supergroups that aren't channels;
  - `channel`: broadcast channels;
  - `bot`: a private chat with a bot.
- **Folder denies** are resolved through TDLib on the first call and refreshed every 5 minutes. If a named folder can't be found, or folders can't be loaded, **everything is denied**.

### `limits`
| Key | Values | Default |
|---|---|---|
| `listChats` | `"allowed_only"` (readable chats with permissions) / `"names_all"` (names of all non-denied chats) / `"off"` | `"allowed_only"` |
| `maxMessagesPerCall` | integer ≥ 1 | `200` |
| `ratePerMinute` | integer ≥ 1, one token bucket for the whole process | `30` |
| `maxMediaMb` | integer ≥ 1. Files of unknown size are refused. | `50` |
| `mediaRetentionDays` | integer ≥ 0. Downloaded media older than this is deleted at start and before each download. `0` keeps files forever. | `7` |
| `sendsPerMinute` | integer ≥ 1, per chat (sent or drafted) | `10` |
| `joinsPerHour` | integer ≥ 1, `join_chat` calls per hour (joined or drafted) | `5` |

### `contacts` (messaging people by phone)
| Key | Values | Default |
|---|---|---|
| `mode` | `"off"` / `"draft"` (nothing imported or sent until `tgmcp approve`) / `"on"` (imports one contact and sends) | `"off"` |

The allowed numbers live **only** in the environment: `TGMCP_ContactsAllow=+15551234567,+447700900123` (E.164, comma-separated). Invalid entries make the config invalid (`TGMCP_ContactsAllow: entry #2 is not an E.164 phone number … (value not shown)`). Listing them in the file is an error. `config check` shows them only as `+…67 (#hash)`. `limits.newChatsPerDay` (default 3) caps first messages.

### `react` (reactions)
| Key | Values | Default |
|---|---|---|
| `mode` | `"draft"` (every reaction waits for `tgmcp approve`) / `"on"` | `"draft"` |

The effective mode for a chat is the **stricter** of its `write` mode and `react.mode`: off beats draft, draft beats on. Reactions can therefore stay drafts in chats where messages are sent directly (`"write": "on"`).

### `delete` (deleting own messages)
| Key | Values | Default |
|---|---|---|
| `mode` | `"draft"` (every `delete_message` waits for `tgmcp approve`) / `"on"` (deleted at once in chats with `"write": "on"`) | `"draft"` |

### `join` (joining groups/channels)
| Key | Values | Default |
|---|---|---|
| `mode` | `"off"` (denied) / `"draft"` (owner approves with `tgmcp approve`) / `"on"` (only targets in `allow`) | `"off"` |
| `allow` | list for `"on"`: `"@example_channel"`, `"example_channel"`, `"t.me/example_channel"`, `"+InviteHash"`, or `"*"` (anything, dangerous). An empty list with `"on"` denies everything. Usernames are case-insensitive; invite hashes are exact. | `[]` |

`join_chat` also needs `features.join`. Joining never grants read or write access.

### `events` (inbound messages, see [Inbound Events](Inbound-Events))
| Key | Values | Default |
|---|---|---|
| `enabled` | bool | `false` |
| `includeOutgoing` | bool | `false` |
| `maxPerMinute` | integer ≥ 1 | `30` |
| `maxTextChars` | integer ≥ 1 | `4000` |
| `catchUpMinutes` | integer ≥ 0 (`0` = off; at most 50 messages are replayed) | `0` |

### `media`
| Key | Values | Default |
|---|---|---|
| `dir` | absolute path inside the container | `/data/media` |
| `hostDir` | absolute host path of `dir`. If set, `download_media` also returns `host_path`. This is pure string mapping. | none |

## Validation errors

Any error makes the config invalid. The server still starts, but **denies every call**, and logs the reasons to stderr and to the audit start event. `config check` lists them. Errors name the key the way you wrote it: a JSON path for file keys, the variable name for env keys.

| You wrote | Error |
|---|---|
| `{ "chats": [ {"id": 1}, {"id": 2}, {"id": 3, "reed": true} ] }` | `chats[2].reed: unknown key` |
| `{ "chats": [ { "name": "x", "read": true } ] }` | `chats[0]: needs exactly one selector of id|username|title, found 0` |
| `{ "apiHash": "..." }` | `apiHash: secrets are not allowed in the config file; set TGMCP_ApiHash in the environment instead` |
| `{ "dataDir": "/tmp" }` | `dataDir: only allowed as the environment variable TGMCP_DataDir` |
| `{ "defaults": { "write": "maybe" } }` | `defaults.write: must be one of off|draft|on` |
| `{ "chats": [ { "id": 1, "notify": true } ] }` | `chats[0]: "notify": true needs "read": true (event content is message text)` |
| `TGMCP_Chats__4__Reed=true` | `TGMCP_Chats__4__Reed: unknown key` |
| missing explicit file | `config file /config/tgmcp.json: not found` |
| `{ "media": { "dir": "media" } }` | `media.dir: expected an absolute path` |

Empty arrays (`"chats": []`, `"deny": []`, `"features": []`, `"topics": []`) are valid.

## `config check`

```sh
docker run --rm -v /etc/tgmcp/tgmcp.json:/config/tgmcp.json:ro tgmcp:<tag> config check
docker run --rm -v "$PWD/my.json:/tmp/my.json:ro" tgmcp:<tag> config check /tmp/my.json
```

It prints:
- the file path and whether it was found;
- the sha256 of the effective config;
- every setting with its source (`[file]`, `[env]`, `[default]`);
- deny rules and chat rules, with their names, sources and effective permissions (inactive features are marked);
- the events summary;
- whether credentials and a session exist.

It exits with 0 if the config is valid and 1 if not. It never contacts Telegram.

## Environment override table

| Variable | Meaning |
|---|---|
| `TGMCP_ApiId`, `TGMCP_ApiHash` | Telegram API credentials |
| `TGMCP_DatabaseKey` / `TGMCP_DatabaseKeyFile` | TDLib database encryption key, inline or as a file path |
| `TGMCP_ConfigFile` | policy file (default `/config/tgmcp.json`) |
| `TGMCP_DataDir` | data root (default `/data`) |
| `TGMCP_AuditPath` | audit file (default `{DataDir}/audit.jsonl`) |
| `TGMCP_ContactsAllow` | E.164 numbers `send_message` may reach by phone (environment only, redacted in reports) |
| `TGMCP_UseTestDc` | connect to Telegram's test DC (integration tests) |
| `TGMCP_Enabled` | e.g. `false` as an emergency off switch |
| `TGMCP_Features__Send` | any `features.*` key |
| `TGMCP_Defaults__Read` | any `defaults.*` key |
| `TGMCP_Chats__0__Read` | a key of rule N in `chats` |
| `TGMCP_Deny__2__Type` | a key of rule N in `deny` |
| `TGMCP_Limits__RatePerMinute` | any `limits.*` key |
| `TGMCP_Events__Enabled` | any `events.*` key |
| `TGMCP_Join__Mode`, `TGMCP_Join__Allow` | `join.*` (allow as a comma list) |
| `TGMCP_React__Mode` | `react.mode` |
| `TGMCP_Media__Dir`, `TGMCP_Media__HostDir` | `media.*` |

## Finding a chat id

- Ask the assistant to read the chat. The denial contains the id and a ready-to-paste rule, e.g. `Chat -1001234567890 ("Dev Team") is not allowed. To grant read-only access add to "chats": { "id": -1001234567890, "name": "Dev Team", "read": true }`.
- In Telegram Web (`web.telegram.org/a/`), the URL ends with the chat id.
- A message link `https://t.me/c/1234567890/42` belongs to chat `-1001234567890`: put `-100` in front of the number after `/c/`.
- Public chats can be selected by `username` instead.
- With `"listChats": "names_all"`, `list_chats` shows the ids of all chats that aren't denied.
