# Configuration

Names only — put secrets in environment variables or a local `.env` (see `.env.example`). Do not commit live keys.

| Variable | Description | Typical default |
| --- | --- | --- |
| `SteamApi__ApiKey` | Steam Web API key (**required** on host) | — |
| `STEAM_API_KEY` | Compose-only alias; mapped to `SteamApi__ApiKey` | — |
| `ConnectionStrings__Postgres` | Shared AchievHub DB (also accepts `DefaultConnection` in DI) | Suggested: host port `6110` |
| `RabbitMQ__Host` / `Port` / `Username` / `Password` / `Url` / `VirtualHost` | Broker | Port default `5672`; host/user/password required in Compose |
| `RabbitMQ__HeartbeatSeconds` | AMQP `RequestedHeartbeat` | `120` |
| `SyncWorker__Concurrency` | Steam API concurrency gate | `3` |
| `SyncWorker__BatchSize` | Achievement crawl batch size | `25` |
| `SyncWorker__SchemaTtlDays` | How long game schemas are considered fresh | `14` |
| `SyncWorker__NightlyCron` | UTC cron for nightly fan-out | `0 0 * * *` |
| `SyncWorker__MaxStoreEnrichPerLibrarySync` | Max Store API enrich calls per library sync | `5` |
| `SyncWorker__MaxAttempts` | Sync attempt budgeting | `3` |
| `SyncWorker__EnqueueGlobalPercentBackfillOnStartup` | Seed global-percent backfill on boot | `false` |
| `SyncWorker__GlobalPercentTtlHours` | Freshness for global percentages | `24` |
| `StartupHealthChecks__MaxAttempts` | Startup retries | `5` |
| `StartupHealthChecks__DelaySeconds` | Delay between retries | `5` |
| `StartupHealthChecks__TimeoutSeconds` | Per-check timeout | `10` |
| `DOTNET_ENVIRONMENT` | Hosting environment | — |
| `DOTNET_GCHeapHardLimitPercent` / `DOTNET_GCConserveMemory` | Container GC tuning | Compose: `60` / `5` |
| `OTEL_SDK_DISABLED` | Disable OpenTelemetry SDK | Compose default `true` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OTLP endpoint (exporter registered only when set) | — |

## RabbitMQ heartbeat

`RabbitMQ:HeartbeatSeconds` / `RabbitMQ__HeartbeatSeconds` defaults to **`120`**. The worker sets `RequestedHeartbeat` from this value (falls back to `120` if unset or ≤ 0). Idle AMQP keepalive frames land roughly every **heartbeat / 2** (~60s at the default). The worker opens multiple consumer connections, so idle egress scales with connection count. Keep the same value as AchievHub when tuning.

## Host vs Compose API key

- **Compose**: set `STEAM_API_KEY`; compose remaps it to `SteamApi__ApiKey`.
- **Host `dotnet run`**: set `SteamApi__ApiKey` directly — there is no automatic `STEAM_API_KEY` binding in the worker.
