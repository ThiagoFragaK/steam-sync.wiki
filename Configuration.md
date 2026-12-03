# Configuration

Names only — put secrets in environment variables or a local `.env` (see `.env.example`). Do not commit live keys.

| Variable | Description | Typical default |
| --- | --- | --- |
| `SteamApi__ApiKey` / `STEAM_API_KEY` | Steam Web API key (**required**) | — |
| `ConnectionStrings__Postgres` | Shared AchievHub DB (also accepts `DefaultConnection` in DI) | Compose: host port `6110` |
| `RabbitMQ__Host` / `Port` / `Username` / `Password` / `Url` / `VirtualHost` | Broker | `localhost` / `5672` / `guest` |
| `SyncWorker__Concurrency` | Steam API concurrency gate | `3` |
| `SyncWorker__BatchSize` | Achievement crawl batch size | `25` |
| `SyncWorker__SchemaTtlDays` | How long game schemas are considered fresh | `14` |
| `SyncWorker__NightlyCron` | UTC cron for nightly fan-out | `0 0 * * *` |
| `SyncWorker__MaxStoreEnrichPerLibrarySync` | Max Store API enrich calls per library sync | `5` |
| `SyncWorker__MaxAttempts` | Sync attempt budgeting | `3` |
| `SyncWorker__EnqueueGlobalPercentBackfillOnStartup` | Seed global-percent backfill on boot | — |
| `SyncWorker__GlobalPercentTtlHours` / `GlobalPercentTtlDays` | Freshness for global percentages (check appsettings vs options — naming may differ) | — |
| `StartupHealthChecks__MaxAttempts` | Startup retries | `5` |
| `StartupHealthChecks__DelaySeconds` | Delay between retries | `5` |
| `StartupHealthChecks__TimeoutSeconds` | Per-check timeout | `10` |
| `DOTNET_ENVIRONMENT` | Hosting environment | — |
| `DOTNET_GCHeapHardLimitPercent` / `DOTNET_GCConserveMemory` | Container GC tuning | — |
| `OTEL_SDK_DISABLED` / `OTEL_EXPORTER_OTLP_ENDPOINT` | OpenTelemetry export | — |
