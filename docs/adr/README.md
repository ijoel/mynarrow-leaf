# Architecture decision records

Each file records one decision: the context, what we chose, and what follows from it. Agents read these before planning or scoping work (see `AGENTS.md`).

## Statuses

- **Proposed**: under discussion. Don't build on it yet.
- **Accepted**: binding until superseded.
- **Superseded by ADR-NNNN**: kept for history. Read the newer one.

## Writing one

1. Copy `0000-template.md` to the next number, `NNNN-short-title.md`.
2. Keep it to a page. Link to the architecture brief or other docs for detail.
3. Add it to the index below.
4. Don't change an accepted decision. Supersede it with a new ADR.

## Index

| ADR | Title | Status |
|---|---|---|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-react-router-8-on-cloudflare-workers.md) | React Router 8 framework mode on Cloudflare Workers | Accepted |
| [0003](0003-shared-d1-with-user-scoped-repositories.md) | Shared D1, with ownership enforced by user-scoped repositories | Accepted |
| [0004](0004-better-auth-with-passkeys-first.md) | Better Auth with passkeys first | Accepted |
| [0005](0005-per-user-durable-objects-for-live-updates.md) | Per-user Durable Objects for live Inbox updates | Accepted |
| [0006](0006-automatic-dev-user-with-real-sessions.md) | Automatic dev user with real sessions | Accepted |
| [0007](0007-per-worktree-data-isolation.md) | Per-worktree data isolation | Accepted |
| [0008](0008-vite-vitest-playwright-with-wrangler.md) | Vite, Vitest and Playwright alongside Wrangler | Accepted |
| [0009](0009-tailwind-shadcn-base-ui.md) | Tailwind and shadcn/ui on Base UI | Accepted |
| [0010](0010-remote-mcp-server-as-a-third-way-in.md) | Remote MCP server as a third way in | Proposed |
