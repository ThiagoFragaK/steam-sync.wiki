# Relationship to AchievHub

| Concern | Owner |
| --- | --- |
| EF migrations / schema | **AchievHub** |
| RabbitMQ topology declare | **AchievHub** (at API startup) |
| Publishing sync jobs | **AchievHub** API |
| Consuming jobs / writing Steam data | **steam-sync** |
| Auth / cookies / JWT | **AchievHub** only |
| Goal CRUD UI | **AchievHub**; worker may refresh goal progress after achievement sync |

## Shared infrastructure (local Docker)

Typical AchievHub Compose ports used by this worker:

| Service | Port |
| --- | --- |
| Postgres | `6110` |
| RabbitMQ AMQP | `5672` |
| RabbitMQ management | `15672` |

## Docs

- [AchievHub wiki](https://github.com/ThiagoFragaK/achiev-hub/wiki)
- [AchievHub repository](https://github.com/ThiagoFragaK/achiev-hub)
- [steam-sync repository](https://github.com/ThiagoFragaK/steam-sync)
