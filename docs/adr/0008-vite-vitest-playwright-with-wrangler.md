# ADR-0008: Vite, Vitest and Playwright alongside Wrangler

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

We want Vite for dev and builds, Vitest for unit and integration tests, and Playwright for browser tests, without fighting Wrangler.

## Decision

The tools split the work, and none of them conflict:

- **Vite + `@cloudflare/vite-plugin`** runs `vite dev` inside workerd and produces the build. It reads the same `wrangler.jsonc`.
- **Wrangler** handles what Vite doesn't: `wrangler d1 migrations apply` (local, preview, production), `wrangler types` for the `Env` type, secrets, and `wrangler deploy` of the built output.
- **Vitest + `@cloudflare/vitest-pool-workers`** runs tests inside workerd with real local D1 and Durable Object bindings and isolated storage per test file. The persistence check and the Sam isolation check live here.
- **Playwright** drives a real browser against a dev server started for the test run (see ADR-0007): the 390px phone check, keyboard completion, passkey sign-in through the virtual authenticator, and the live smoke check against the production URL.

## Consequences

- One config file (`wrangler.jsonc`) describes bindings for dev, tests and deploy.
- `@cloudflare/vitest-pool-workers` supports only certain Vitest versions. Pin both and upgrade them together.
- Unit tests that don't need bindings can run in Vitest's normal Node pool for speed. Anything touching D1, auth or Durable Objects runs in the Workers pool.

## Alternatives considered

- `wrangler dev` instead of Vite: React Router 8 framework mode expects Vite, and the old React Router Cloudflare proxy is gone.
- Jest: no Workers pool, so tests would run in Node.
