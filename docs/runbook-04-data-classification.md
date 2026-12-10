# support-api-v6 — Data flow and classification

## Personally identifiable information (PII)

**Tickets and attachments.** Ticket owners, responders and assignees are identified by user IDs or handles. Ticket and reply text and uploaded attachments can include names, contact details, screenshots or other personal documents provided by a member. Apply ticket visibility to transcript exports and attachment links. [schema.prisma](../prisma/schema.prisma) · [tickets.controller.ts](../src/tickets/tickets.controller.ts) · [attachments.controller.ts](../src/attachments/attachments.controller.ts)

**Notifications.** Email delivery resolves recipients for member or staff notifications. Keep addresses, ticket excerpts and attachment capabilities within the authorized support and delivery workflows. [notification-outbox.service.ts](../src/notifications/notification-outbox.service.ts)

## Data in motion

Derive the member from the bearer token. Create the ticket or reply and persist its state, including relevant read and assignment metadata. Notification work is durable in the outbox. A delayed email or Slack notification is investigated separately from the committed ticket timeline.

| Boundary | Data or operation | Handling |
| --- | --- | --- |
| Business data | Ticket text, attachment links, member identities, staff replies and recipient data | Restricted support correspondence. |
| Ticket, reply and outbox tables | Member-owned ticket timeline, staff assignments and delivery state | Keep transcripts and attachment links in the restricted support case. |
| Member, staff and notification recipients | Role-filtered responses and selected notification content | Verify ownership and recipient selection independently. |
| Diagnostic record | Time, operation, status and redacted correlation reference | Internal operational data. Restrict access to any identifier that can be joined back to a person. |
| Authentication boundary | Credentials, tokens and signed capabilities used by this workload | Restricted. Keep values out of URLs shared for support, exports and scan evidence. |

## Persistence and disclosure

Member visibility follows the authenticated identity. Topcoder Support Team membership authorizes staff operations. Closing a ticket requires the applicable staff assignment.

Use the classifications above as engineering handling guidance. The data owner supplies the applicable retention period and deletion schedule for each production store and export.

## References and evidence

- [prisma/schema.prisma](../prisma/schema.prisma) · [src/tickets/tickets.controller.ts](../src/tickets/tickets.controller.ts) · [src/notifications](../src/notifications)
- [Architecture diagram](runbook-02-architecture.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
