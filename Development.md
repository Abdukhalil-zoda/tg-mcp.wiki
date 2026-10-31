# Development

Contributions are welcome. Read [CONTRIBUTING.md](https://github.com/Abdukhalil-zoda/tg-mcp/blob/development/CONTRIBUTING.md) and the [Code of Conduct](https://github.com/Abdukhalil-zoda/tg-mcp/blob/development/CODE_OF_CONDUCT.md) first.

## Build and test (Docker only)

```sh
docker build --target test .                       # full suite, as CI runs it
docker build -t tgmcp:dev .                         # runtime image
docker run --rm -v "$PWD":/src -v "$PWD/.nuget":/root/.nuget/packages -w /src \
  mcr.microsoft.com/dotnet/sdk:11.0.100-rc.3 dotnet test   # interactive, with a package cache
```

- The SDK is pinned in `global.json` (`11.0.100-rc.3`, roll forward to the latest feature band) and tests use Microsoft.Testing.Platform with xUnit v3.
- Package versions are managed centrally in `Directory.Packages.props`.
- `Directory.Build.props` turns warnings into errors, enables `AnalysisLevel latest` and code-style enforcement, and requires XML docs on public APIs.

Tests never start TDLib and never contact Telegram.

## Project layout

```
src/TgMcp.Domain                  policy model, config merge/validation (file + env), decision engine (pure)
src/TgMcp.Application             tools, ToolRunner, denials, drafts, events, rate limiting, FLOOD_WAIT retry, ports
src/TgMcp.Infrastructure.Telegram TDLib adapter (TdSession, TdTelegramClient), login flow, file stores
src/TgMcp.Server                  Generic Host, MCP stdio, CLI, JSON config loader, audit sink, events service
tests/TgMcp.Domain.Tests          policy semantics, validation, config report
tests/TgMcp.Application.Tests     tool gating, send/drafts, events, retry, rate limit (fake Telegram client)
tests/TgMcp.Infrastructure.Tests  JSON config loading, config check, audit sink, file stores, MCP SDK wire tests
```

## Adding a tool, step by step

1. **Domain:** add a `Feature` / `GlobalSwitch` / `Need` if needed, parse it from JSON and env (`PolicyConfig`), show it in `ConfigReport`, and add tests.
2. **Gating:** pick the needs. Decide how deny, `sinceDays`, `topics` and limits apply. Use `ToolContext.Deny(decision, chat, kind)` so deny rules stay opaque and other denials get JSON hints.
3. **Application tool:** create `src/TgMcp.Application/Tools/XxxTool.cs` with `RunAsync(...) => _c.Runner.RunAsync("xxx", [needs], body, ct)`. Return `ToolOutcome.Ok/Denied/Refused/Failed`. The audit `reason` must never contain message content.
4. **Port and adapter:** add the method to `ITelegramClient` and implement it in `TdTelegramClient` with `S.CallAsync(new TdApi.Xxx { ... }, ct)`. Check the exact TDLib type and property names in the `TDLib.Api` package, for example by reflection over `TdLib.Api.dll`.
5. **Fake client:** extend `FakeTelegram` in `tests/TgMcp.Application.Tests/Fakes.cs`.
6. **Tests:** cover the global switch off (no Telegram call), deny (exactly `denied by policy`), missing permission (the hint), the allowed path, limits, Telegram errors, and an audit without content.
7. **MCP surface:** add a thin `[McpServerTool(Name = "xxx", ReadOnly = …)]` method in `TelegramTools` with an honest `[Description]`, and register the tool in `Composition.AddTelegramTools`.
8. **Docs:** README tools table, `tgmcp.example.jsonc`, `CHANGELOG.md` (Unreleased), and this wiki.

## Testing with the fake client

`Harness` (in `Fakes.cs`) wires the real `PolicyEngine`, `ToolRunner`, tools and event processor to:
- `FakeTelegram`: chats and messages in memory, recorded sends, injectable failures;
- `MemoryAudit` (can simulate failures), `MemoryDraftStore`, `FakeNotifier`, `MemoryEventState`;
- a `FakeTimeProvider`.

```csharp
var h = new Harness(("Enabled", "true"), ("Features__Read", "true"), ("Chats__0__Id", "111"), ("Chats__0__Read", "true"));
h.Telegram.Add(new TgChat(111, "Friend", ["friend"], ChatKind.Private), Harness.Msg(111, 1, "hi"));
var result = await h.Read.RunAsync("111", 10, 0, ct);
Assert.False(result.IsError);
Assert.Equal("ok", h.LastAudit.Reason);
h.Time.Advance(TimeSpan.FromMinutes(1));   // rate limits, windows
```

The policy in tests uses env-style pairs (`Chats__0__Id`). `PolicyConfigLoaderTests` covers the JSON file path.

## Conventions

- File-scoped namespaces, `sealed` classes, constructor injection, no static mutable state, a `CancellationToken` on every async API.
- Logging goes through `[LoggerMessage]` source generation, to **stderr only**: stdout is the MCP channel.
- English only. Never log or audit message text, titles or queries.
- Placeholder data in tests and docs: `-1001234567890`, `example_channel`, `Alice`.

## Releases and versioning

- Semantic Versioning. The version lives in `Directory.Build.props` (`<Version>`). Changes are collected under `[Unreleased]` in `CHANGELOG.md` (Keep a Changelog format).
- Work happens on `development`. A release merges `development` into `main`, moves the changelog section under a version heading, and tags `vX.Y.Z`.
- Pushing a `vX.Y.Z` tag runs `.github/workflows/release.yml`: tests, an amd64 smoke test, then a signed multi-arch image on GHCR with an SBOM and provenance.
