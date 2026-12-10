# Architecture

```
achiev-hub API  --publish jobs-->  RabbitMQ  -->  steam-sync Worker (×N)
                         |                              |
                         +-------- shared Postgres -----+
                                   (hub owns migrations)
```

## Project layout

```
src/SteamSync.Shared/     # Job contracts, SyncQueueNames, PipelineStage, SyncStatus
src/SteamSync.Worker/     # Hosted worker, consumers, EF writes, schedulers
  Application/            # Handlers + repository interfaces (Achievements, Games, Goals, Users, IUnitOfWork)
  Domain/
  Infrastructure/         # Messaging, Persistence implementations, Steam, HealthChecks, Metrics, Options
  Workers/                # DailyUpdateWorker, GlobalPercentBackfillWorker
tests/                    # Unit + integration
Dockerfile
docker-compose.yml
SteamSync.slnx
```

## Hosted consumers / workers

| Component | Role | Prefetch |
| --- | --- | --- |
| `SteamSyncConsumer` | Classic `steam_sync_jobs` / `UserSyncJob` path | 5 |
| `FirstSyncConsumer` | New-user / first sync stage | 2 |
| `GamesListSyncConsumer` | Games list sync | 10 |
| `UserAchievementsSyncHighConsumer` | High-priority achievement sync | 5 |
| `UserAchievementsSyncLowConsumer` | Low-priority achievement crawl | 5 |
| `SyncLibraryConsumer` | Full library sync | 2 |
| `GlobalAchievementUpdateConsumer` | Global achievement percentages | 5 |
| `DailyUpdateWorker` | Cron fan-out of `recent_activity_only` | — |
| `GlobalPercentBackfillWorker` | Optional startup backfill | — |

## Throughput notes

- `IMemoryCache` `SizeLimit=2048`
- Library upserts batched at **250** apps
- `games_list_sync` chunks of **100** app IDs
- Global-percent backfill pages of **200**
- `RabbitMQ__HeartbeatSeconds` defaults to **120** (idle frames ≈ heartbeat/2 across consumer connections)

## Pipeline stages

`PipelineStage`: `None` → `RecentAchievements` → `FullLibrary` → `FullAchievements` → `Done`

A typical first-sync path:

1. First sync (recent library)
2. High-priority achievement fan-out
3. Full library sync
4. Low-priority remaining achievements
5. Mark `Done` / activate user

Nightly / `recent_activity_only` jobs refresh recent games and fan out achievement / global-percent work without a full resync unless requested.

## Domain subset

The worker maps a subset of AchievHub tables. Auth columns such as `Password`, `TokenVersion`, and `IsEmailVerified` are **ignored** on the User model — do not expect this service to authenticate users.
