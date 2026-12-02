# ms-event

Internal gRPC microservice that owns volunteering events, their requirements and tags on the Volontariapp platform.

## Overview

- Owns the lifecycle of an event: creation, update, state changes, deletion, requirements and tags.
- Reachable only over gRPC (no public HTTP API). The api-gateway and other services call it with the internal token minted by the gateway; `GrpcInternalGuard` rejects calls without it.
- Business logic, entities and repositories live in the shared package `@volontariapp/domain-event` (npm-packages); this repository wires them into NestJS controllers.
- Participation (registrations, wishes) is not stored here: it lives in ms-social, which ms-event queries for the "participated" and "wished" event lists.
- Event covers are files managed by ms-storage: on create and update, ms-event reserves the cover with `ConfirmFileAttachment` before writing. If ms-storage is unavailable, the event is saved with `cover_status = PENDING` and the attachment completes asynchronously.
- Writes follow the transactional outbox pattern (see [Asynchronous messages](#asynchronous-messages)).

## gRPC API

Contracts are defined in [proto-registry](https://github.com/Volontariapp/proto-registry) and consumed through `@volontariapp/contracts-nest`.

| Service | Methods |
| :--- | :--- |
| `EventCommandService` | `CreateEvent`, `UpdateEvent`, `ChangeEventState`, `ManageRequirements`, `DeleteEvent` |
| `EventQueryService` | `GetEvent`, `GetEventsByIds`, `SearchEvents`, `ListRequirements`, `GetUserCreatedEvents`, `GetUserParticipatedEvents`, `GetUserWishedEvents` |
| `TagCommandService` | `CreateTag`, `UpdateTag`, `DeleteTag` |
| `TagQueryService` | `GetTags` |

Event ids are deterministic: `CreateEvent` derives the id with UUID v5 from the organizer id and the request `idempotencyKey` (namespace `EVENT_ID_NAMESPACE`), so a retried creation does not create a duplicate.

## Asynchronous messages

ms-event never publishes to Redis itself. It writes rows to its own `event_queue` and `jobs_outbox` tables in the same transaction as the business change; the outbox runners relay them.

- Domain events written by `@volontariapp/domain-event`: `event.created`, `event.deleted`, `event.finished`, `event.cover_replaced`.
- Change data capture through PostgreSQL triggers (migration `src/migrations/domain/1776786226146-SetupEventTriggers.ts`): `event.changed` (updates only), `requirement.changed`, `tag.changed`, `event.tag_linked`.
- Fallback jobs: when a command fails with a non-client error, `withFallback` (`src/modules/event/controllers/commands/base.command.controller.ts`) writes a `fallback` job (for example `FALLBACK_CREATE_EVENT`, `FALLBACK_UPDATE_TAG`) to `jobs_outbox` so a worker can retry it.

## Getting started

### Prerequisites

- Node.js >= 24.14.0
- Yarn 4 (`corepack enable`)
- PostgreSQL with PostGIS: service `postgres-event` of `ci-tools/docker-compose.yml` (port 5434)
- The internal public key at `certs/internal.pub` (distributed by `yarn meta certs` from the [meta](https://github.com/Volontariapp/meta) workspace)

### Install and run

```bash
yarn install

# Run migrations, then start in watch mode with config/local.config.json
yarn migration:run:local
yarn start:local
```

With the default config, gRPC listens on `localhost:5003` (`MS_EVENT_URL`) and HTTP (health check) on port 3003.

```bash
curl http://localhost:3003/health
```

### Other commands

```bash
yarn build            # compile to dist/
yarn lint             # ESLint with --fix
yarn test             # unit tests (Jest)
yarn test:cov         # unit tests with coverage
yarn migration:generate src/migrations/domain/<Name>
yarn migration:revert:local
```

`start:*`, `migration:run:*` and `migration:revert:*` exist for `local`, `dev`, `test` and `prod` and select the config file through `NODE_ENV`.

## Configuration

Configuration is loaded from `config/<env>.config.json` over `config/default.config.json`, then overridden by the environment variables mapped in `config/custom-env-vars.json`. It is validated at startup by `CustomConfig` (`src/config/base-config.ts`).

| Variable | Purpose |
| :--- | :--- |
| `PORT` | HTTP port (health check), default 3003 |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`, `DB_MAX_POOL_SIZE`, `DB_SSL` | PostgreSQL connection |
| `LOGGER_LEVEL`, `LOGGER_FORMAT` | Logger level and format (`text` or `json`) |
| `AUTH_INTERNAL_PUBLIC_KEY_PATH` | Public key used to verify the internal token |
| `MS_EVENT_URL` | gRPC bind address of this service |
| `MS_SOCIAL_URL` | ms-social (participation queries) |
| `MS_STORAGE_URL` | ms-storage (cover attachment) |
| `MS_USER_URL`, `MS_POST_URL`, `MS_WS_URL` | Other service addresses required by the shared config |
| `GEOCODING_GOOGLE_MAPS_API_KEY`, `GEOCODING_OSM_USER_AGENT` | Geocoding provider (OpenStreetMap first, Google Maps as fallback) |
| `EVENT_ID_NAMESPACE` | UUID namespace for deterministic event ids |

`custom-env-vars.json` also maps `AUTH_ACCESS_TOKEN_*` and `AUTH_REFRESH_TOKEN_*` variables from the shared auth config; ms-event only needs the internal public key.

## Project structure

```text
src/
├── main.ts                 # bootstrap: config, logger, gRPC microservice, HTTP health
├── app.module.ts           # global guard, validation pipe, exception filter
├── config/                 # CustomConfig, data source for TypeORM CLI
├── grpc/                   # gRPC clients to other services
├── migrations/
│   ├── common/             # outbox tables shared by every service (jobs_outbox, event_queue, job_audit)
│   └── domain/             # ms-event schema and triggers
├── modules/event/          # controllers (commands, queries), DTOs, transformers, clients
└── common/cache/           # in-memory cache statistics
config/                     # per-environment JSON config
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for design notes.

## Testing and CI

CI (`.github/workflows/ci.yml`) uses the reusable workflows of [ci-tools](https://github.com/Volontariapp/ci-tools): lint, build and unit tests, a Docker smoke test, image build and push, and the end-to-end suite across services (versions listed in `e2e-matrix.json`). On `main`, the image tag is pushed to the [deploy](https://github.com/Volontariapp/deploy) repository, which ArgoCD syncs to the cluster.

## Related repositories

- [proto-registry](https://github.com/Volontariapp/proto-registry): gRPC contracts
- [npm-packages](https://github.com/Volontariapp/npm-packages): `@volontariapp/domain-event` and shared packages
- [api-gateway](https://github.com/Volontariapp/api-gateway): public REST entry point
- [ms-social](https://github.com/Volontariapp/ms-social), [ms-storage](https://github.com/Volontariapp/ms-storage)
- [outbox-runners](https://github.com/Volontariapp/outbox-runners), [workers-runners](https://github.com/Volontariapp/workers-runners), [post-processors-runner](https://github.com/Volontariapp/post-processors-runner)
- Organization: https://github.com/Volontariapp

## License

See [LICENSE](LICENSE).
