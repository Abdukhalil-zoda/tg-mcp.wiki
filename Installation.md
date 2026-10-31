# Installation

TgMcp ships as a Docker image. Claude Code (or any MCP client) starts it with `docker run -i` and talks MCP over stdin/stdout. Nothing listens on a port.

## Prebuilt images

Release tags `vX.Y.Z` publish `ghcr.io/abdukhalil-zoda/tg-mcp` for linux/amd64 and linux/arm64, signed with cosign (keyless) and carrying an SBOM and a provenance attestation.

```sh
docker pull ghcr.io/abdukhalil-zoda/tg-mcp:0.1.0
cosign verify ghcr.io/abdukhalil-zoda/tg-mcp@sha256:<digest> \
  --certificate-identity-regexp '^https://github.com/Abdukhalil-zoda/tg-mcp/\.github/workflows/release\.yml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
gh attestation verify oci://ghcr.io/abdukhalil-zoda/tg-mcp@sha256:<digest> -R Abdukhalil-zoda/tg-mcp
```

Register the **digest** (`ghcr.io/abdukhalil-zoda/tg-mcp@sha256:…`), not a moving tag.

## Building the image

```sh
docker build -t tgmcp:dev .            # runtime image
docker build --target test .           # optional: run the test suite inside the SDK image
```

- **Base image:** `mcr.microsoft.com/dotnet/runtime:11.0.0-rc.3`, with a framework-dependent linux-x64 publish.
- **Native dependencies:** the base already ships what `libtdjson.so` needs (libssl3, zlib, libstdc++).
- **Size:** about 425 MB on disk.
- **Tags:** pin your own tag or digest (e.g. `tgmcp:<git-sha>`) instead of a moving tag.

## The `docker run` flags, one by one

```sh
docker run -i --rm --read-only --cap-drop ALL --security-opt no-new-privileges \
  --tmpfs /tmp --memory 384m --cpus 0.25 \
  --env-file /etc/tgmcp/tgmcp.env \
  -v /etc/tgmcp/tgmcp.json:/config/tgmcp.json:ro \
  -v tgmcp-data:/data tgmcp:<tag>
```

| Flag | Why |
|---|---|
| `-i` | Keeps stdin open. It is the MCP channel. Don't add `-t`: a TTY would corrupt JSON-RPC. |
| `--rm` | The container is disposable. All state is in the `/data` volume. |
| `--read-only` | The root filesystem is read-only. TgMcp writes only to `/data` and `/tmp`. |
| `--cap-drop ALL` | No Linux capabilities are needed. |
| `--security-opt no-new-privileges` | Blocks privilege escalation through setuid binaries. |
| `--tmpfs /tmp` | Scratch space for the .NET runtime on a read-only root. |
| `--memory 384m --cpus 0.25` | Resource caps. TDLib is light for a single account. |
| `--env-file …/tgmcp.env` | Secrets (`TGMCP_ApiId`, `TGMCP_ApiHash`, `TGMCP_DatabaseKey`) and optional overrides. |
| `-v …/tgmcp.json:/config/tgmcp.json:ro` | The policy, mounted **read-only**, so the server can't change it. |
| `-v tgmcp-data:/data` | A named volume with the TDLib database, files, media, drafts, audit log and event state. |

The `serve` command is the default, so no argument is needed. Other commands are `login`, `config check [file]`, `drafts`, `approve <id>`, `reject <id>` and `help`.

## Volumes and files

Inside the container (defaults):

| Path | Content |
|---|---|
| `/config/tgmcp.json` | policy (change with `TGMCP_ConfigFile`) |
| `/data/tdlib/` | encrypted TDLib database (the session) |
| `/data/files/` | TDLib file cache (downloads) |
| `/data/media/` | files handed out by `download_media` (`media.dir`) |
| `/data/drafts/` | drafts waiting for `tgmcp approve` (0700 / 0600) |
| `/data/audit.jsonl` | audit log (change with `TGMCP_AuditPath`) |
| `/data/events-state.json` | last delivered message id per chat (inbound events) |

## uid 1654 and permissions

The image runs as the non-root user `app` with **uid/gid 1654**. Everything it reads or writes on the host must allow that uid:

```sh
# policy file: readable by the container, not writable
sudo chown root:1654 /etc/tgmcp/tgmcp.json && sudo chmod 0640 /etc/tgmcp/tgmcp.json
# secrets: read by Docker itself (--env-file), so keep it root-only
sudo chmod 600 /etc/tgmcp/tgmcp.env
# optional host folder for media (see Configuration → media)
sudo install -d -o 1654 -g 1654 -m 0750 /var/lib/tgmcp/media
```

A named volume (`tgmcp-data`) is initialized with the right owner automatically. If you bind-mount a host directory to `/data` instead, `chown -R 1654:1654` it first.

If the policy file isn't readable, the server starts but denies everything: `config file /config/tgmcp.json: cannot be read or parsed (Permission denied)`.

## Compose example

`docker-compose.example.yml` in the repository is handy for `config check`, `login` and the draft commands:

```sh
docker compose -f docker-compose.example.yml run --rm tgmcp config check
docker compose -f docker-compose.example.yml run --rm tgmcp login
```

Claude Code still launches the server itself with `docker run -i …`.

## Updating

1. `git pull`, then `docker build -t tgmcp:<new-sha> .`
2. Read `CHANGELOG.md` for config changes and run `config check` with the new image.
3. Update the tag in your `claude mcp add` registration (`claude mcp remove tg`, then add again) and reconnect.

The `tgmcp-data` volume is kept, so you don't need to log in again.

## Uninstalling and revoking the session

1. Remove the MCP registration: `claude mcp remove tg`.
2. End the session in Telegram → Settings → Devices → **TgMcp** → Terminate. Do this even if you delete the volume: it invalidates the authorization on Telegram's side.
3. Delete local state: `docker volume rm tgmcp-data`, the image (`docker rmi tgmcp:<tag>`), `/etc/tgmcp/` and any media folder.
4. Optionally delete the application at my.telegram.org.
