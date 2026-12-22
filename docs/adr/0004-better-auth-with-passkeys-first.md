# ADR-0004: Better Auth with passkeys first

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

The first release (`private-list`) needs real sign-in at the live URL. The requirements defer email sign-in. Password hashing can exceed the Workers Free plan's CPU limit. The isolation and smoke checks need synthetic users (Alex, Sam) that tests can sign in as.

## Decision

We will use Better Auth inside the Worker, storing users and sessions in our D1 through the Drizzle adapter, with the passkey plugin as the only sign-in method at first. Sign-up is passkey-first and uses a random WebAuthn user handle. Only `app/auth/` imports Better Auth; the rest of the app reads `userContext`. App tables reference our `user.id`, never a provider's id. GitHub or other providers can be linked later as extra `account` rows on the same user, only while signed in, never by matching email.

## Consequences

- No passwords to hash or reset, no email sender needed, and signature checks are cheap enough for the Free plan.
- Playwright's virtual authenticator can automate sign-in for Alex and Sam.
- Passkeys are bound to the relying-party ID, so the production domain must be fixed before `private-list`. `RP_ID` is set per environment.
- Losing every device means losing the account until recovery exists (second passkey prompt first, recovery codes later).

## Alternatives considered

- Magic link: ruled out because the requirements defer email sign-in.
- Email and password: needs Workers Paid for hashing, plus a reset flow.
- Hosted providers (Clerk, WorkOS): another vendor, and user identity would live outside our D1.
