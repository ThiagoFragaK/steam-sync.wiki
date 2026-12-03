# Getting Started

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Docker (RabbitMQ / Postgres / Testcontainers)
- [Steam Web API key](https://steamcommunity.com/dev/apikey)
- An already-migrated AchievHub database and a broker with the expected queues

## Compose (worker only)

The compose file runs **only** the worker. It does not start RabbitMQ or Postgres; it connects to an existing broker and database (by default, the ones published on the Docker host by AchievHub Compose).

```bash
export STEAM_API_KEY=YOUR_KEY
docker compose up -d --build
```

| Variable | Default in compose |
| --- | --- |
| `ConnectionStrings__Postgres` | Postgres on the Docker host, port `6110` (`host.docker.internal`) |
| `RabbitMQ__Host` / `Port` / `Username` / `Password` | RabbitMQ on the Docker host, port `5672`, `guest` / `guest` |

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

## Startup checks

Before any consumer starts:

1. **Database** — open `ConnectionStrings__Postgres`
2. **RabbitMQ** — open a connection/channel to the broker

Retries: `StartupHealthChecks__MaxAttempts` (default `5`), `StartupHealthChecks__DelaySeconds` (default `5`).

The worker **never declares queues or exchanges**. If a queue is missing, its consumer logs that it does not exist yet and retries every 5s until it appears. Publishing to a missing queue silently drops the message — AchievHub (or infra) must provision topology first.
