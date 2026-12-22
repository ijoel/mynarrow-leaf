# ADR-0009: Tailwind and shadcn/ui on Base UI

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

The UI stack was set up front: Tailwind, shadcn/ui and Base UI. The requirements say every screen works at phone width and from the keyboard, with visible focus. shadcn/ui now defaults to Base UI primitives; styles named `base-*` select them.

## Decision

We will use Tailwind v4 and shadcn/ui, initialised with a `base-*` style so every component sits on Base UI. Component source lives in `app/components/ui` and is ours to change.

## Consequences

- Keyboard behaviour and focus handling come from Base UI primitives, and Playwright checks them.
- Components copied from Radix-based registries need a Base UI equivalent, or an ADR that allows the exception.
