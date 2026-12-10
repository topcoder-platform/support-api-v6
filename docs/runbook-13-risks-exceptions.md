# support-api-v6 — Known risks and security exceptions

## Operational risk

A missing notification does not establish a missing ticket. Check the ticket timeline, outbox disposition and recipient resolution before asking staff to recreate it.

## Exception status

Formal acceptance requires the restricted Security exception register. No approval identifier, expiry or residual-risk sign-off for this scenario was established by this source review.

## Accountability

The service owner tracks mitigation and closure evidence. Security maintains any formal acceptance, affected environment and artifact, compensating control, review date and expiry. Confirm current status in that register for the audit period.

## References and evidence

- [src/tickets/tickets.controller.ts](../src/tickets/tickets.controller.ts) · [src/notifications](../src/notifications)
- [README.md](../README.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
