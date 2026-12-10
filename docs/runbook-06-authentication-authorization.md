# support-api-v6 — Authentication and authorization

## Trust decision

Member visibility follows the authenticated identity. Topcoder Support Team membership authorizes staff operations. Closing a ticket requires the applicable staff assignment.

## Verification

For an authorized test identity, compare the requested operation, caller class and target resource with the policy in the linked implementation. Verify an allowed case and the corresponding denial in a controlled environment. Retain the policy revision and outcome. Omit credentials, raw claims and personal identifiers from audit evidence.

## References and evidence

- [src/auth/authenticated.guard.ts](../src/auth/authenticated.guard.ts) · [src/auth/auth.middleware.ts](../src/auth/auth.middleware.ts) · [src/tickets/tickets.controller.ts](../src/tickets/tickets.controller.ts)
- [Data flow and classification](runbook-04-data-classification.md)
