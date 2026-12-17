# ADR-0003: HashId URL Obfuscation for Customer and Support Records

## Status
Accepted

## Context
Customer and technical support edit pages (`/techsupport/{hash}`) are accessed frequently by agents via browser URLs. Exposing raw auto-incrementing integer primary keys in URLs allows users to guess or enumerate adjacent customer records and reveals total record volume.

## Decision Drivers
- Prevent sequential ID enumeration in browser URLs
- Keep database primary keys as fast auto-incrementing integers for joins and indexing
- Avoid adding a separate UUID column and index to every legacy table

## Considered Options
- Migrating primary keys or adding public UUID columns across CRM tables
- Encoding and decoding integer IDs at the routing boundary using `vinkla/hashids`

## Decision
The application uses `vinkla/hashids` (`^13.0`) wrapped in `App\Helpers\HashId` (keyed with `config('app.key')` and a minimum length of 10 characters) to encode record IDs in links and decode them in controllers such as `TechSupportController`.

## Consequences
### Positive
- Eliminates sequential ID guessing in URLs while preserving integer foreign keys and fast database joins.
- Zero schema changes required to obfuscate existing records.
### Negative / Trade-offs
- HashIds are tied to `APP_KEY`; rotating `APP_KEY` invalidates previously bookmarked or shared URLs.
- Obfuscation is not a substitute for authorization—controllers must still enforce role and ownership checks after decoding.
