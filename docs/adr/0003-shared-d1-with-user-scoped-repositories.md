# ADR-0003: Shared D1, with ownership enforced by user-scoped repositories

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

The requirements say a user only ever sees and changes their own data: another person's task is refused even when its id is valid. D1 is SQLite and has no row-level security, so nothing in the database stops a query that forgets the owner.

## Decision

We will keep all users in one D1 database. Every user-owned table has `user_id NOT NULL`. The only code that touches a user-owned table is a repository built for one user, such as `tasksFor(db, userId)`, which adds `user_id = ?` to every query. A write that matches zero rows (someone else's id, or a missing one) becomes a 404, not a 403. Drizzle ORM with drizzle-kit migrations, and UUIDv7 ids.

The user id always comes from the server-side identity (session or token), never from a request, form, URL or tool input.

## Consequences

- One rule, one place to review. New tables get their own `…For(db, userId)` repository.
- An isolation test proves it: user Sam's own list loads in the same run, Sam gets 404 on Alex's known task, and Alex's row is unchanged.
- Migrations are expand-only, so the previous Worker still runs on the new schema.
- If we later move each user's data into their own Durable Object's SQLite (see ADR-0005), only the repositories change.

## Alternatives considered

- One Durable Object with its own SQLite per user: isolation by construction, but cross-user operations and migrations get harder. Revisit later.
- Postgres with row-level security via Hyperdrive: another vendor and slower edge reads, for a guarantee the repository layer and the test already give.
