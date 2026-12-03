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
  Application/
  Domain/
  Infrastructure/         # Messaging, Persistence, Steam, HealthChecks, Metrics, Options
  Workers/                # DailyUpdateWorker, GlobalPercentBackfillWorker
tests/                    # Unit + integration
Dockerfile
docker-compose.yml
SteamSync.slnx
```

## Hosted consumers / workers

| Component | Role |
| --- | --- |
| `SteamSyncConsumer` | Classic `steam_sync_jobs` / `UserSyncJob` path |
| `FirstSyncConsumer` | New-user / first sync stage |
| `GamesListSyncConsumer` | Games list sync |
| `UserAchievementsSyncHighConsumer` | High-priority achievement sync |
| `UserAchievementsSyncLowConsumer` | Low-priority achievement crawl |
| `SyncLibraryConsumer` | Full library sync |
| `GlobalAchievementUpdateConsumer` | Global achievement percentages |
| `DailyUpdateWorker` | Cron fan-out of `recent_activity_only` |
| `GlobalPercentBackfillWorker` | Optional startup backfill |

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
