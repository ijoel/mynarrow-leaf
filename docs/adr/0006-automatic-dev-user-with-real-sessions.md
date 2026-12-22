# ADR-0006: Automatic dev user with real sessions

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

In local development nobody should go through a passkey ceremony. But the data must stay multi-user, with the same authorization as production, so one user can never change another's data, even in dev. The course's steel thread starts with a seeded user Alex resolved on the server, before any auth library exists.

## Decision

- At `local-list` and `persistent-list`, the identity middleware resolves the seeded user Alex on the server, as the course describes.
- From `private-list` on, a dev-only middleware, `devAdopt`, runs first. If a request on a `*.localhost` host has no session, it creates a real Better Auth session for the dev user (Alex by default), sets the cookie and redirects. Every later request runs the production path: cookie, `getSession()`, `userContext`, then the scoped repository.
- `pnpm db:seed` creates Alex and Sam, each with a known task. The dev-only route `/dev/as/sam` switches the session.
- Three locks keep it out of production: the code lives in `app/dev/` and is imported only behind `import.meta.env.DEV`, with a build check that the bundle doesn't contain it; at runtime it also needs `env.DEV_ADOPT`, set only in `.dev.vars`, and a `.localhost` host; and the live smoke check confirms an anonymous request gets `/sign-in`.

## Consequences

- Dev skips the sign-in ceremony but never authorization. There is no `if (dev)` anywhere else.
- Isolation can be checked by hand in dev, as well as by the automated test.
- The session-creation call wraps Better Auth internals, so check it against the docs whenever Better Auth is upgraded.

## Alternatives considered

- Seeded identity forever, with no session: dev would skip the cookie and session path that production depends on.
- An auth-off flag: one misconfiguration away from an open production.
