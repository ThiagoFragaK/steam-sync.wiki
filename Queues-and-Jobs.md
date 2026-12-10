# Queues and Jobs

Message contracts live in `SteamSync.Shared`. AchievHub mirrors queue names and job JSON shapes — keep both sides in sync when changing messages.

## Job types

| JobType | Behavior |
| --- | --- |
| `full_library_resync` | Full owned library + priority achievement sync + crawl |
| `recent_activity_only` | Recent games + fan-out achievement / global-percent jobs |
| `user_sync` | Single-game achievements when `AppId` is set; otherwise recent activity |
| `first_sync` | First-sync pipeline entry |
| `games_list_sync` | Games list stage |
| `user_achievements_sync` | Per-user achievement sync (high/low queues) |
| `sync_library` | Full library stage |
| `global_achievement_update` | Global unlock percentages for an app |

## Queues and dead letters

| Queue | DLX | DLQ |
| --- | --- | --- |
| `steam_sync_jobs` | `steam_sync_dlx` | `steam_sync_jobs_dlq` |
| `first_sync` | `first_sync_dlx` | `first_sync_dlq` |
| `games_list_sync` | `games_list_sync_dlx` | `games_list_sync_dlq` |
| `user_achievements_sync_high` | `user_achievements_sync_high_dlx` | `user_achievements_sync_high_dlq` |
| `user_achievements_sync_low` | `user_achievements_sync_low_dlx` | `user_achievements_sync_low_dlq` |
| `sync_library` | `sync_library_dlx` | `sync_library_dlq` |
| `global_achievement_update` | `global_achievement_update_dlx` | `global_achievement_update_dlq` |

On failure the consumer retries up to `SyncWorker__MaxAttempts`, then publishes to the dead-letter topology for that queue family.

`PublishGlobalAchievementUpdateAsync` skips re-enqueue for the same `AppId` for **6 hours** (in-process memory-cache dedupe).

## Topology ownership

- **AchievHub API** declares topology at startup.
- **steam-sync** never declares queues or exchanges.
- Multiple workers are fine; each message is acked once after success or final failure.
