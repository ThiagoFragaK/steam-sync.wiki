# Development

## Tests

```bash
dotnet test

# Unit (Moq + EF InMemory)
dotnet test tests/SteamSync.Worker.Tests

# Integration (Docker required for Testcontainers)
dotnet test tests/SteamSync.IntegrationTests
```

## CI

`.github/workflows/ci.yml` restores and builds `SteamSync.slnx` on .NET 10, then runs tests with a filter that **excludes** IntegrationTests (those need Docker / Testcontainers locally).

## Contract sync with AchievHub

When changing:

- Queue names in `SyncQueueNames`
- Job DTOs / `JobType` strings
- `PipelineStage` / `SyncStatus` semantics

update **both** this repo and AchievHub’s mirrored publisher contracts in the same change set. Integration tests and AchievHub’s topology declaration are the practical sources of truth for broker arguments.

## Maintenance notes

- Repository interfaces + `IUnitOfWork` exist under Application; prefer them over growing `SteamSyncService` DbContext usage.
- `SteamSyncService` remains the large orchestration type for Steam API + library/achievement sync; prefer incremental splits when touching sync paths.
- Dockerfile runs as non-root (`USER $APP_UID`).
