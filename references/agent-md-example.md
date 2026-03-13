# Example agent.md

```md
# Agent Notes

## Project Snapshot
- Node.js API for subscription billing with PostgreSQL and Stripe integration.
- Express routes stay thin; business rules live in services and persistence lives in repositories.
- Webhook processing must remain idempotent because Stripe can retry events.

## File Map
- `src/server.ts` — role: app bootstrap and middleware wiring | connects to: route modules, env loader | last significant change: registered metrics middleware before API routes.
- `src/routes/subscriptions.ts` — role: subscription HTTP endpoints and input validation | connects to: `src/services/subscription_service.ts`, auth middleware | last significant change: added pause and resume endpoints.
- `src/services/subscription_service.ts` — role: billing business logic | connects to: Stripe client, `src/repositories/subscription_repo.ts` | last significant change: unified proration handling for plan changes.
- `src/repositories/subscription_repo.ts` — role: database access for subscription records | connects to: PostgreSQL pool, service layer | last significant change: added lookup by external customer id.

## Key Flows
- Subscription update: route -> validation -> subscription service -> repository + Stripe -> HTTP response.
- Stripe webhook: webhook route -> signature verification -> subscription service -> repository updates.

## Recent Changes
- 2026-03-13: Added pause/resume subscription support, updated proration logic, and documented webhook idempotency assumptions.

## Constraints / Notes
- Never bypass webhook signature verification.
- Keep webhook handlers idempotent; duplicate events are expected.
- Repository methods should stay free of Stripe-specific logic.
```
