# ADR-0004: Database-Backed Sessions, Cache, and Queues

## Status
Accepted

## Context
The application requires persistent user sessions, application caching, and background job support across local development and standard PHP hosting environments. Introducing external in-memory services like Redis or Memcached as hard dependencies increases setup friction for local developers and single-server deployments.

## Decision Drivers
- Zero-dependency local onboarding using standard PHP and SQLite/MySQL
- Ability to inspect active user sessions and queued jobs directly in the database
- Seamless upgrade path to Redis if horizontal scaling is needed later

## Considered Options
- Require Redis for sessions, cache, and queues in all environments
- Default `SESSION_DRIVER`, `CACHE_STORE`, and `QUEUE_CONNECTION` to `database` in `.env.example`

## Decision
The default configuration in `.env.example` uses the `database` driver for sessions (`sessions` table), cache (`cache` table), and queues (`jobs` table), while retaining Redis and Memcached configuration options in `config/` for future scaling.

## Consequences
### Positive
- Developers can run the full stack locally (including `php artisan queue:listen` via `composer run dev`) without installing Redis.
- Session state is centralized in the database rather than local server files.
### Negative / Trade-offs
- Higher database read/write load under heavy concurrent traffic compared to an in-memory store like Redis.
