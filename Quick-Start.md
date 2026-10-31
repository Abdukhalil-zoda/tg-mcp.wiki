# Quick Start

This gets you from zero to "Claude Code can read one chat" in about ten minutes. Every flag is explained in [Installation](Installation), and every option in [Configuration](Configuration).

## 1. Build the image

Pull a signed release image (see [Installation → Prebuilt images](Installation#prebuilt-images)), or build locally. Only Docker is required.

```sh
git clone https://github.com/Abdukhalil-zoda/tg-mcp.git
cd tg-mcp
docker build -t tgmcp:dev .
```

## 2. Get API credentials

Create an application at <https://my.telegram.org> → *API development tools*. You get an `api_id` (a number) and an `api_hash`. They belong to you; never commit or share them.

## 3. Secrets file (env)

Copy `tgmcp.env.example` to e.g. `/etc/tgmcp/tgmcp.env` and fill in:

```sh
TGMCP_ApiId=1234567
TGMCP_ApiHash=your-api-hash
TGMCP_DatabaseKey=$(openssl rand -hex 32)   # paste the generated value, not this command
```

```sh
sudo chmod 600 /etc/tgmcp/tgmcp.env
```

Secrets are **environment-only**. If they appear in the JSON policy, the config is invalid. Older notes may call this file `api.env`; it is the same thing.

## 4. A minimal policy

Create `/etc/tgmcp/tgmcp.json` (comments are allowed):

```jsonc
{
  "enabled": true,
  "features": { "read": true },
  "chats": [
    { "id": -1001234567890, "name": "My group", "read": true }
  ],
  "deny": [
    { "type": "bot" },
    { "id": 777000, "name": "Telegram service notifications (login codes)" }
  ]
}
```

Don't know the chat id yet? Leave the rule out for now: the first denial message tells you the id and gives you a ready-to-paste rule. See [Configuration → Finding a chat id](Configuration#finding-a-chat-id).

The container runs as uid **1654**, so make the file readable by it:

```sh
sudo chown root:1654 /etc/tgmcp/tgmcp.json && sudo chmod 0640 /etc/tgmcp/tgmcp.json
docker run --rm -v /etc/tgmcp/tgmcp.json:/config/tgmcp.json:ro tgmcp:dev config check
```

`config check` never contacts Telegram, and it exits with 1 if the config is invalid.

## 5. Log in once

Login is interactive: phone number, the code Telegram sends you, and the 2FA password if you have one (typed without echo, never logged).

```sh
docker run -it --rm --env-file /etc/tgmcp/tgmcp.env \
  -v /etc/tgmcp/tgmcp.json:/config/tgmcp.json:ro -v tgmcp-data:/data tgmcp:dev login
```

The session shows up as **TgMcp** in Telegram → Settings → Devices. The encrypted TDLib database lives in the `tgmcp-data` volume.

## 6. Register with Claude Code

```sh
claude mcp add tg -- docker run -i --rm --read-only --cap-drop ALL \
  --security-opt no-new-privileges --tmpfs /tmp --memory 384m --cpus 0.25 \
  --env-file /etc/tgmcp/tgmcp.env \
  -v /etc/tgmcp/tgmcp.json:/config/tgmcp.json:ro \
  -v tgmcp-data:/data tgmcp:dev
```

## 7. Verify

In Claude Code, run `/mcp` and check that `tg` is connected with 17 tools. Then ask, for example:

> List my Telegram chats you can see.

You should see only the chats your policy allows. Try a chat that isn't allowed: the error names the chat and shows the rule you would add. To change the policy, edit the file, run `config check`, then reconnect the server in `/mcp`.

Next steps: [Policy Cookbook](Policy-Cookbook) · [Sending and Drafts](Sending-and-Drafts) · [Inbound Events](Inbound-Events)
