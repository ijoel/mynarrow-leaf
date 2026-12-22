# ADR-0001: Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

Several people and coding agents will work on Narrowleaf, often in parallel git worktrees. Without a written record, agents re-decide settled questions or quietly contradict them.

## Decision

We will keep architecture decision records in `docs/adr/`, one decision per file, numbered, using `0000-template.md`. `AGENTS.md` tells every agent to read the relevant ADRs before planning or scoping work, and to propose a new ADR when work makes a new architectural decision.

## Consequences

- Plans can cite ADRs instead of re-arguing them.
- Changing a decision takes a new superseding ADR, which keeps the history readable.
- Someone has to keep the index in `README.md` current.
