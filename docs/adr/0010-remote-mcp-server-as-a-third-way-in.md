# ADR-0010: Remote MCP server as a third way in

- **Status:** Proposed
- **Date:** 2026-12-22

## Context

Later, anyone should be able to add Narrowleaf to Claude as a remote MCP server, connect through OAuth, and manage their whole task system from Claude. The MCP authorization spec makes the MCP server an OAuth 2.1 resource server that publishes RFC 9728 protected resource metadata. Clients prefer client ID metadata documents and fall back to dynamic client registration, and they use PKCE.

## Decision (proposed)

Shape the code now so MCP is a new way in, not a rewrite:

- Business logic lives in services (`app/services/*.server.ts`) that take a **principal**, `{ userId, scopes, via }`, not a `Request`. Route actions and MCP tools are thin callers.
- Browser sessions get every scope. MCP tokens get only the scopes the user granted, such as `tasks:read` and `tasks:write`. Services check scopes.
- MCP tools follow the domain's verbs (`capture`, `list_inbox`, `complete_task`, later `clarify`) and never take a user id as input.
- Every service write notifies the user's Durable Object (ADR-0005), so a capture from Claude appears live.

When the MCP slice starts, decide the two open questions:

- **Authorization server:** Better Auth's `mcp()` plugin, built on its OAuth 2.1 provider with the JWT plugin (leaning this way: one identity system and the same passkey consent screen), or `@cloudflare/workers-oauth-provider` v1.
- **Handler:** the Agents SDK's `createMcpHandler` (McpAgent is deprecated for new servers; leaning this way), or the MCP TypeScript SDK's streamable HTTP transport.

## Consequences

- The first release must keep business logic out of route modules. Review for this from `persistent-list` on.
- Settings later needs a connected-apps list with revoke, plus per-token rate limits.
- New Better Auth tables (OAuth clients, tokens, consents, keys) arrive with the MCP slice.
