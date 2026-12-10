# support-api-v6 — Logging and monitoring

The production task checks `/v6/support/health` every 30 seconds with a 5-second timeout, 3 retries and a 120-second startup period.

Correlate ticket ID, outbox state, recipient resolution and publication result. Mask transcript text, attachment capabilities and addresses in evidence.

## Locating and preserving evidence

In ECS, select the running revision and its application container. Resolve the log driver and destination from that revision. For awslogs, use the configured CloudWatch log group and the affected task’s stream. Compare UTC events with task replacement and the start of the release.

Capture a narrow UTC interval, revision, status trend and redacted event reference. Confirm alarm routing, thresholds and log retention against the active production configuration when supplying audit evidence.

## Gateway response alerts

For traffic attributed to this service by the Status monitor, the documented service alarm requires at least 20 requests and a 5xx rate of at least 5% in two consecutive five-minute periods. Use the live listener mapping to confirm coverage. The threshold applies to Gateway responses. Internal worker failures and individual 4xx responses require separate investigation.

## Production observation

At 05:43 UTC on 10 December 2026, the active application task definition specified the awslogs driver. The application log group had no expiry configured in CloudWatch. The data owner should reconcile this setting with the retention policy for member and operational data. The setting describes this log group. Downstream exports and archived copies have independent retention.

## References and evidence

- [Production task probe](https://github.com/topcoder-platform/support-api-v6/blob/c8df992f62becfce685198202a760a2e10a71092/deploy/prod-healthcheck.json)
- [src/tickets/tickets.controller.ts](../src/tickets/tickets.controller.ts) · [src/notifications](../src/notifications)
- [Production target selection](https://github.com/topcoder-platform/support-api-v6/blob/c8df992f62becfce685198202a760a2e10a71092/deploy/prod.json)
- [Status monitor alarm definitions](https://github.com/topcoder-platform/status-api-v6/blob/67b88107003718c40fc643eb4d43568c5894c400/monitoring/README.md) · [Reviewed service catalog](https://github.com/topcoder-platform/status-api-v6/blob/67b88107003718c40fc643eb4d43568c5894c400/config/prod-resource-catalog.json)
- [Restricted CloudWatch log groups](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups)
