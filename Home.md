# steam-sync

Standalone **.NET 10** background worker that syncs Steam libraries and achievements into the shared [AchievHub](https://github.com/ThiagoFragaK/achiev-hub) PostgreSQL database.

Jobs are published as plain JSON messages on RabbitMQ and consumed via RabbitMQ.Client. AchievHub owns EF migrations and queue topology; this worker is a schema and queue **consumer**.

## What it does

- Pulls owned / recently played games from the Steam Web API
- Upserts games, playtime, and user–game links in Postgres
- Syncs achievement schemas and unlock progress per game
- Optionally enriches game metadata from the Steam Store (capped per job)
- Tracks per-user progress in `user_sync_status` (`Pending` → `Syncing` → `Complete` / `Failed`)
- Runs a daily cron that fans out `recent_activity_only` jobs for active users
- Refreshes goals after achievement sync where applicable

## Stack

| Piece | Choice |
| --- | --- |
| Runtime | .NET 10 Worker |
| Messaging | RabbitMQ.Client (JSON jobs) |
| Database | EF Core + Npgsql (shared AchievHub schema) |
| HTTP / resilience | `HttpClient` + Polly / standard resilience |
| Logging | Serilog |
| Metrics | OpenTelemetry (OTLP) |
| Scheduling | Cronos (`DailyUpdateWorker`) |

## Quick links

- [[Getting-Started]] — prerequisites, Compose, host run
- [[Architecture]] — diagram, consumers, pipeline stages
- [[Queues-and-Jobs]] — full queue / job matrix + DLQ
- [[Configuration]] — env var reference
- [[Operations]] — monitoring, alerts, troubleshooting
- [[Development]] — tests, CI, contract sync
- [[Relationship-to-AchievHub]] — shared DB and ownership

AchievHub wiki: [achiev-hub wiki](https://github.com/ThiagoFragaK/achiev-hub/wiki)
