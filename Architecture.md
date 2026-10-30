# Architecture

TgMcp is a .NET 11 Generic Host application with four layers and one executable (`tgmcp`).

```mermaid
flowchart TB
    subgraph Server["TgMcp.Server (composition root)"]
        MCP["MCP stdio host<br/>TelegramTools ([McpServerTool])"]
        CLI["CLI: login, config check,<br/>drafts / approve / reject"]
        Loader["PolicyConfigLoader<br/>(JSON file + TGMCP_ env)"]
        EvSvc["ChannelEventService<br/>McpChannelNotifier"]
        Audit["JsonlAuditSink"]
    end
    subgraph App["TgMcp.Application (use cases)"]
        Runner["ToolRunner pipeline"]
        Tools["read / search / download /<br/>send_message tools"]
        Events["InboundEventProcessor"]
        Drafts["DraftCommands"]
        Ports(["ports: ITelegramClient, IInboundMessageSource,<br/>IAuditSink, IDraftStore, IMediaStore,<br/>IEventStateStore, IChannelNotifier"])
    end
    subgraph Domain["TgMcp.Domain (pure)"]
        Policy["PolicyConfig (merge + validation)<br/>PolicyEngine (decisions)"]
    end
    subgraph Infra["TgMcp.Infrastructure.Telegram"]
        Td["TdTelegramClient / TdSession<br/>(TDLib via TDLib.Api)"]
        Stores["FileDraftStore, FileMediaStore,<br/>FileEventStateStore, LoginFlow"]
    end
    MCP --> Tools --> Runner
    CLI --> Drafts --> Runner
    EvSvc --> Events
    Runner --> Policy
    Events --> Policy
    Tools --> Ports
    Events --> Ports
    Td -.implements.-> Ports
    Stores -.implements.-> Ports
    Audit -.implements.-> Ports
    Loader --> Policy
```

- **Domain** has no I/O. It validates the merged configuration and answers "may this call run, and with which effective permissions?" (`Decision`: source, rule, missing need, `sinceDays`, `topics`, `write`, `notify`).
- **Application** holds the tools and depends only on Domain and ports. It is fully unit-tested against fakes.
- **Infrastructure.Telegram** is the only place that touches TDLib.
- **Server** wires everything together, owns stdio and the CLI, and loads the policy.

## Request pipeline

Every tool call (and `approve`) goes through `ToolRunner`:

```mermaid
sequenceDiagram
    participant C as MCP client
    participant T as Tool
    participant R as ToolRunner
    participant P as PolicyEngine
    participant G as Telegram (TDLib)
    participant A as Audit
    C->>T: tools/call
    T->>R: RunAsync(tool, globalNeeds, body)
    R->>A: IsAvailable? (else deny, no Telegram call)
    R->>R: global rate limit (token bucket)
    R->>P: CheckSwitches(enabled, features.x)
    R->>G: EnsureReady (lazy start, not logged in -> error)
    R->>G: resolve chat folders (only if folder denies exist)
    R->>T: body: resolve chat, P.Check(chat, needs), work
    T->>G: getChatHistory / searchMessages / sendMessage ...
    R->>A: Write(one record, no content) (else withhold result)
    R-->>C: result or error (deny -> "denied by policy")
```

Errors are mapped once:
- `TelegramUnavailableException` → "Telegram unavailable: …";
- `TelegramCallException` → "telegram error code: message";
- `ArgumentException` → "bad argument: …";
- I/O errors → "local storage error".

## TDLib adapter

- **One client per process.** `TdSession` owns a `TdClient` with log verbosity 1 (TDLib logs to stderr, never stdout). It sends `SetTdlibParameters` automatically (device model "TgMcp", message database on, encryption key from the env).
- **One update stream.** `TdClient` delivers responses and updates on a single receive loop. Requests become `Task<T>` (`ExecuteAsync`). `TdSession` routes the updates it cares about:
  - `updateAuthorizationState` (login state machine);
  - `updateChatFolders` (folder denies);
  - `updateNewMessage` (a bounded channel for events);
  - `updateMessageSendSucceeded` / `Failed`, which complete the pending send keyed by `(chat, temporary id)`.
- **Timeouts and FLOOD_WAIT.** Every call goes through `Retry.RunAsync`:
  - 30 s timeout per attempt (5 min for downloads);
  - up to 3 attempts;
  - on `429` / `FLOOD_WAIT_N` it waits exactly N seconds, up to 60 s per wait and 120 s in total; beyond that it fails with a clear error instead of hammering Telegram.
- **Lazy start.** Without events, TDLib starts on the first tool call. It refuses to start without credentials, and returns "not logged in" when no session exists. If another process holds the database lock, the `SetTdlibParameters` error is turned into an explicit "database in use" message.
- **Mapping.** Messages are mapped to `TgMessage` (sender name and username, bot flag, topic id, reply-to id, media description). Chat lookups are cached for 1 minute; sender names for the lifetime of the process.

## Events service

`ChannelEventService` (a hosted background service) runs only when `events.enabled` is true:

1. starts TDLib eagerly, retrying every minute while not logged in;
2. waits until the MCP client has initialized (`McpServer.ClientInfo`);
3. runs catch-up from `events-state.json`;
4. reads `updateNewMessage` from the bounded channel and calls `InboundEventProcessor.HandleAsync`;
5. every 15 s, flushes the "N more messages dropped" summary once a 1-minute window has passed.

`InboundEventProcessor` applies the gates, the token bucket, formatting and the audit record, then calls `McpChannelNotifier`. The notifier sends `notifications/claude/channel` through the SDK's `McpServer.SendNotificationAsync`. The `claude/channel` capability is declared in `McpServerOptions.Capabilities.Experimental` (as a `JsonElement`) only when events are enabled. `ServerInstructions` are always sent.
