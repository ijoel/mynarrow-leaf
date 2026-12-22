# ADR-0007: Per-worktree data isolation

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

Several git worktrees will run at once, often driven by different agents. Each needs its own data, so a migration, reset or test run in one worktree never affects another's dev data or test suite. Browsers ignore ports when sending cookies, so two dev servers on `localhost` overwrite each other's session.

## Decision

Each worktree gets its own:

- **Name:** a slug from its folder name.
- **Host and port:** `<slug>.localhost` on a port hashed from the slug. `pnpm run dev` sets `APP_URL` and `RP_ID` to match. Vite allows `.localhost` hosts.
- **Dev database:** local D1 in the worktree's own `.wrangler/state` (Miniflare's default). `pnpm db:reset` deletes it and re-runs migrations and the seed.
- **Unit and integration data:** Vitest runs in workerd through `@cloudflare/vitest-pool-workers`, with isolated storage per test file.
- **End-to-end data:** Playwright starts its own server with a fresh state folder per run, then migrates and seeds.
- **Scratch notes:** `tmp/`, which Git ignores.

Nothing local uses `remote: true` bindings or a shared `--persist-to` path. Only CI and the upgrade rehearsal touch the remote preview database.

## Consequences

- Worktrees can't sign each other out or corrupt each other's data.
- Every data command (`db:migrate`, `db:seed`, `db:reset`, `test`, `e2e`) acts on the current worktree only.
- A new worktree starts empty: run `pnpm db:migrate && pnpm db:seed`.
- A hash collision between two slugs' ports is possible; Vite then moves to the next free port.

## Alternatives considered

- One shared local database: worktrees break each other's tests.
- Docker per worktree: heavy, and adds nothing over Miniflare's per-folder state.
