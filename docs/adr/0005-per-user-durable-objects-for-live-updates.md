# ADR-0005: Per-user Durable Objects for live Inbox updates

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

The slice after `first-upgrade` has this bar: an open Inbox shows a newly captured item, including one captured over MCP, without a reload.

## Decision

We will give each user one Durable Object, addressed with `idFromName(user.id)`, that holds that user's open Inbox tabs over hibernating WebSockets. After a write succeeds in D1, the service layer notifies the user's object, which pushes the change to every open tab. The WebSocket upgrade goes through the same identity middleware as every other request, so the object is chosen from the server-side user id, never from a client-supplied one. The object only relays: D1 stays the record.

## Consequences

- MCP and web captures update open tabs the same way.
- Hibernation keeps idle connections cheap.
- Needs a `durable_objects` binding and a migration entry in `wrangler.jsonc`.
- It gives each user an object that could later own their data (see ADR-0003, alternatives).

## Alternatives considered

- Server-sent events from the Worker: no fan-out across Worker instances without a coordinator.
- Polling: simple, but adds latency and load, and doesn't meet "without a reload" well.
