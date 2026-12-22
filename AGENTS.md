# Narrowleaf: notes for agents

Narrowleaf is a personal Getting Things Done app: React Router 8 (framework mode) on Cloudflare Workers, D1, Better Auth, Tailwind and shadcn/ui on Base UI.

## Before you plan or scope any work

1. Read `docs/adr/README.md`, then every ADR whose topic touches the work. Accepted ADRs are binding.
2. If the work would contradict an accepted ADR, stop and say so before planning. Don't work around it quietly.
3. If the work makes a new architectural decision (a new dependency, data store, auth flow, service boundary, or a change to how data is isolated), propose a new ADR with status `Proposed` as part of the plan. Use `docs/adr/0000-template.md`.
4. Never edit the decision of an accepted ADR. To change one, write a new ADR that supersedes it, and set the old one's status to `Superseded by ADR-NNNN`.

## Scratch space: `tmp/`

- `tmp/` belongs to the current worktree and Git ignores it (except `tmp/.gitkeep`). Keep scratch notes, plans, checklists and command output there.
- Never put anything in `tmp/` that another worktree or a teammate needs. Durable knowledge goes in `docs/`.

## Rules that hold everywhere

- The server decides who the user is. Never accept a user id from a request, form, URL or MCP tool input.
- All task data goes through a user-scoped repository such as `tasksFor(db, userId)`. No other code queries user-owned tables. See ADR-0003.
- Dev shortcuts replace sign-in, never authorization. There is no `if (dev)` in loaders, actions, services or repositories. See ADR-0006.
- Commands act on the current worktree's own data only. See ADR-0007.

## Reference

- `docs/adr/`: architecture decision records
- `docs/architecture-steel-thread.html`: local snapshot of the architecture brief. The live artifact is newer.
- `getting_things_done_application_design_ideas.pdf`: David Allen's 1994 sketches
