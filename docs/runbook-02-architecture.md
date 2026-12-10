# support-api-v6 — Architecture diagram

Manages member support tickets, replies, assignments, read state and notification delivery. Ticket ownership and staff permissions govern access to the transcript.

```mermaid
flowchart LR
    inputNode["Members and support staff"] -->|"HTTPS"| serviceNode["support-api-v6 on ECS"]
    serviceNode -.->|"store tickets and notification outbox"| dep0["PostgreSQL"]
    serviceNode -.->|"request notifications"| dep1["Bus API"]
    serviceNode -->|"Upload ticket attachment"| media["Attachment provider"]
```

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

## References and evidence

- [src/tickets/tickets.controller.ts](../src/tickets/tickets.controller.ts) · [src/notifications](../src/notifications) · [prisma/schema.prisma](../prisma/schema.prisma)
- [Production target selection](https://github.com/topcoder-platform/support-api-v6/blob/c8df992f62becfce685198202a760a2e10a71092/deploy/prod.json)
- [Restricted infrastructure evidence](https://github.com/topcoder-platform/v6-services-iac/blob/dee28e8a34b08f5c049c863f49560f96f01b7ae7/services/support-api-v6/deploy/prod-baseline.json)
