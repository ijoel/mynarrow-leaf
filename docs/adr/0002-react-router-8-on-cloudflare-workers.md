# ADR-0002: React Router 8 framework mode on Cloudflare Workers

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

The stack was set up front: React, React Router 8, deployed to Cloudflare. React Router 8 removed its own Cloudflare dev proxy in favour of `@cloudflare/vite-plugin`. That plugin doesn't support SPA mode or prerendering.

## Decision

We will run React Router 8 in framework mode with server rendering, as a single Cloudflare Worker that serves pages, auth endpoints and (later) `/mcp`. Static assets come from Workers Static Assets. Dev and build use Vite with `@cloudflare/vite-plugin`, so local dev runs in workerd. The Worker enables the `nodejs_compat` flag.

## Consequences

- Loaders and actions run on the server, so every data access goes through server-side identity checks.
- Local dev matches production's runtime, including D1 bindings.
- No SPA or prerendered pages. Every page needs the Worker.
- Server dependencies must run in workerd: no filesystem, Node APIs only through `nodejs_compat`, and a bundle size cap.

## Alternatives considered

- SPA plus a separate API Worker: two deploys and two auth surfaces. Also blocked by the plugin's lack of SPA support.
