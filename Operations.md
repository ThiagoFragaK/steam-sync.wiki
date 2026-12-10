# Operations

## Queue monitoring

1. Open http://localhost:15672 (default `guest` / `guest` when using AchievHub Compose).
2. Queues → watch Ready / Unacked depth on `steam_sync_jobs` and the pipeline queues.
3. On exhaustion of `SyncWorker__MaxAttempts`, messages land in the matching DLQ.
4. Alert guidance: queue depth > 100 or failure rate > 5% (pair with OpenTelemetry `jobs_failed_total` / `jobs_processed_total`).

## Observability

Meter name: `SteamSync.Worker`

| Metric | Meaning |
| --- | --- |
| `jobs_processed_total` | Successful jobs |
| `jobs_failed_total` | Failed jobs |
| `sync_duration_seconds` | Duration histogram |

OTLP exporter is registered only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set. Compose defaults `OTEL_SDK_DISABLED=true`.

Steam HTTP bodies for achievement/Steam responses are capped at **16 MiB**; oversized payloads fail that call.

Compose includes a process healthcheck (`pgrep -f SteamSync.Worker`).

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Jobs stuck in `Pending` | Worker not running / wrong RabbitMQ host / queue name mismatch |
| Status `Failed` + Steam errors | Invalid API key, private Steam profile, or rate limits |
| User stays Provisioning | Full sync never reached `Complete` (`LastFullSync` null) |
| API register 500 on enqueue | RabbitMQ unreachable from the API container |
| Consumer retries “queue does not exist” | Topology not declared yet (start AchievHub API or provision queues) |
| Job SteamId mismatch / binding failure | Handlers call `ResolveBoundSteamIdAsync` — job SteamId must match the account’s stored SteamId |
| Duplicate progress worries | Multiple workers are fine; each message is acked once after success or final failure |
| Silent job loss | Publisher targeted a queue that does not exist |
| Unexpected idle AMQP egress | Tune `RabbitMQ__HeartbeatSeconds` (default `120`; idle frames ≈ heartbeat/2 × connections) |

## Scaling

Run multiple worker instances against the same broker and database. Keep `SyncWorker__Concurrency` and Steam rate limits in mind when scaling out.
