# Getting Started

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Docker (RabbitMQ / Postgres / Testcontainers)
- [Steam Web API key](https://steamcommunity.com/dev/apikey)
- An already-migrated AchievHub database and a broker with the expected queues

## Compose (worker only)

The compose file runs **only** the worker. It does not start RabbitMQ or Postgres; it connects to an existing broker and database (typically the ones published on the Docker host by AchievHub Compose).

```bash
export STEAM_API_KEY=YOUR_KEY
# Also set ConnectionStrings__Postgres, RabbitMQ__Host, RabbitMQ__Username, RabbitMQ__Password
# (see .env.example for suggested host.docker.internal / 6110 / guest values)
docker compose up -d --build
```

| Variable | Compose behavior |
| --- | --- |
| `STEAM_API_KEY` | **Required**; mapped to `SteamApi__ApiKey` |
| `ConnectionStrings__Postgres` | **Required** (no default) |
| `RabbitMQ__Host` / `Username` / `Password` | **Required** (no defaults) |
| `RabbitMQ__Port` | Defaults to `5672` |
| `DOTNET_GCHeapHardLimitPercent` / `DOTNET_GCConserveMemory` | `60` / `5` |
| `OTEL_SDK_DISABLED` | Default `true` |
| `SyncWorker__EnqueueGlobalPercentBackfillOnStartup` | Default `false` |
| `RabbitMQ__HeartbeatSeconds` | Optional; app default `120` if unset |

Healthcheck: `pgrep -f SteamSync.Worker` every 30s (timeout 5s, 3 retries, 40s start period).

The database schema (including `user_sync_status`) must already exist — this worker does **not** run migrations.

If startup health checks fail after retries, the process exits with code `1`.

## Run on the host

```bash
export SteamApi__ApiKey=YOUR_KEY
export ConnectionStrings__Postgres=""
export RabbitMQ__Host=localhost

cd src/SteamSync.Worker
dotnet run
```

On the host, use `SteamApi__ApiKey` (not `STEAM_API_KEY`). Optional: `RabbitMQ__HeartbeatSeconds=120`.

## Startup checks

Before any consumer starts:

1. **Database** — open `ConnectionStrings__Postgres`
2. **RabbitMQ** — open a connection/channel to the broker

Retries: `StartupHealthChecks__MaxAttempts` (default `5`), `StartupHealthChecks__DelaySeconds` (default `5`).

The worker **never declares queues or exchanges**. If a queue is missing, its consumer logs that it does not exist yet and retries every 5s until it appears. Publishing to a missing queue silently drops the message — AchievHub (or infra) must provision topology first.
