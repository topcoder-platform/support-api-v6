# support-api-v6 — Service overview

Manages member support tickets, replies, assignments, read state and notification delivery. Ticket ownership and staff permissions govern access to the transcript.

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

Reviewed against [`develop@2a1f7167`](https://github.com/topcoder-platform/support-api-v6/tree/2a1f7167b2c70a4e89c51fbb9ce927ce0eba1860) and [`master@c8df992f`](https://github.com/topcoder-platform/support-api-v6/tree/c8df992f62becfce685198202a760a2e10a71092) on 10 December 2026. The release job identifies the artifact deployed for a particular run.

## Runbook

- [Architecture diagram](runbook-02-architecture.md)
- [Service flow](runbook-03-service-flow.md)
- [Data flow and classification](runbook-04-data-classification.md)
- [API and Swagger reference](runbook-05-api-reference.md)
- [Authentication and authorization](runbook-06-authentication-authorization.md)
- [Secrets and certificate management](runbook-07-secrets-certificates.md)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
- [Known risks and security exceptions](runbook-13-risks-exceptions.md)

## References and evidence

- [README.md](../README.md) · [.nvmrc](../.nvmrc)
- [Production workflow](https://github.com/topcoder-platform/support-api-v6/blob/c8df992f62becfce685198202a760a2e10a71092/.circleci/config.yml) · [Production target selection](https://github.com/topcoder-platform/support-api-v6/blob/c8df992f62becfce685198202a760a2e10a71092/deploy/prod.json) · [Production deployment job](https://app.circleci.com/workflow/892f0e78-f1d9-452b-a9af-e1b5be5685ac/job/e3c82409-7ded-4cd9-a551-4949a07f1d05) · [Merged production PR](https://github.com/topcoder-platform/support-api-v6/pull/45)
