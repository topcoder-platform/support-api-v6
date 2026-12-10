# support-api-v6 — Service flow

## Processing sequence

1. Derive the member from the bearer token. Create the ticket or reply and persist its state, including relevant read and assignment metadata.
2. Notification work is durable in the outbox. A delayed email or Slack notification is investigated separately from the committed ticket timeline.

## Failure at the boundary

A missing notification does not establish a missing ticket. Check the ticket timeline, outbox disposition and recipient resolution before asking staff to recreate it.

Correlate ticket ID, outbox state, recipient resolution and publication result. Mask transcript text, attachment capabilities and addresses in evidence.

## References and evidence

- [src/tickets/tickets.controller.ts](../src/tickets/tickets.controller.ts) · [src/notifications](../src/notifications) · [prisma/schema.prisma](../prisma/schema.prisma)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
