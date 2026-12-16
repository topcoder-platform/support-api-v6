# support-api-v6 — L1 troubleshooting guide

## Initial triage

1. Record the UTC onset, affected operation, observed status and scope of impact. Identify the last successful request or event without collecting its payload.
2. Compare desired and running ECS task counts, deployment events and the latest task probe for `/v6/support/health`. Determine whether the first failure coincided with a new task revision.
3. Correlate ticket ID, outbox state, recipient resolution and publication result. Mask transcript text, attachment capabilities and addresses in evidence.

## Ticket exists but no notification arrived

A missing notification does not establish a missing ticket. Check the ticket timeline, outbox disposition and recipient resolution before asking staff to recreate it.

If the affected state remains ambiguous, escalate to the service on-call with the revision, time window, correlation reference and dependency observations. Route suspected disclosure or incorrect authorization to Security through the restricted incident channel. Leave write retries, replay and rollback with the incident owner.

## Read-only ECS triage

With the production account and region selected, obtain the cluster and service from the linked target. This query returns rollout counts without fetching task environment values.

```bash
aws ecs describe-services --cluster "$ECS_CLUSTER" --services "$ECS_SERVICE" \
  --query 'services[].{desired:desiredCount,running:runningCount,pending:pendingCount,deployments:deployments[].[status,rolloutState,runningCount,desiredCount]}'
```

A healthy primary deployment with continuing business failures directs the investigation to the request or consumer path. Repeated task starts or a failed rollout directs it to the service events, stopped reason and application log stream.

## References and evidence

- [Production task probe](https://github.com/topcoder-platform/support-api-v6/blob/c8df992f62becfce685198202a760a2e10a71092/deploy/prod-healthcheck.json)
- [src/tickets/tickets.controller.ts](../src/tickets/tickets.controller.ts) · [src/notifications](../src/notifications) · [prisma/schema.prisma](../prisma/schema.prisma)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Production target selection](https://github.com/topcoder-platform/support-api-v6/blob/c8df992f62becfce685198202a760a2e10a71092/deploy/prod.json)
