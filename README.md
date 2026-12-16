# Topcoder Support API v6

NestJS service for member support tickets, replies, per-user read state, staff
assignment, closure, and durable email/Slack notifications.

## Routes

The service mounts all operations below `/v6/support`:

- `GET /v6/support/health` — database readiness
- `POST /v6/support/attachments` — upload one authenticated member attachment
  through the Support API
- `POST /v6/support/tickets` — open a ticket for the authenticated member
- `GET /v6/support/tickets` — list the member's tickets, or all tickets for a
  user with the `Topcoder Support Team` role
- `GET /v6/support/tickets/:ticketId` — get an authorized ticket timeline
- `POST /v6/support/tickets/:ticketId/responses` — add a member reply, or an
  assigned Support Team reply
- `POST /v6/support/tickets/:ticketId/read` — mark the ticket and current
  replies read
- `POST|DELETE /v6/support/tickets/:ticketId/assignees/me` — assign or
  unassign the current Support Team user
- `POST /v6/support/tickets/:ticketId/close` — close a ticket assigned to the
  current Support Team user

Interactive OpenAPI documentation is served at
`/v6/support/api-docs`.

Member visibility is always derived from the authenticated JWT. A member
cannot expand visibility by supplying another member ID or a staff-only filter.
Role checks for `Topcoder Support Team` are case-insensitive, while preserving
the role as one multi-word value.

## Opportunities: Contact the team contract

The Opportunities challenge-detail **Contact the team** dialog uses the
existing ticket-creation operation; it must not introduce another support
route:

```http
POST /v6/support/tickets
Authorization: Bearer <Topcoder member JWT>
Content-Type: application/json
```

```json
{
  "challengeId": "9f20b3ef-b052-4a0f-bfec-9a92ff385b0b",
  "description": "## Submission issue\n\nMy upload stalls after screening. [Diagnostic details](https://example.com/diagnostic)."
}
```

The JSON body contains only:

- `description` (required): Markdown text, trimmed by the API, from 1 through
  50,000 characters.
- `challengeId` (optional): the current v5 numeric or v6 UUID challenge ID, at
  most 64 characters and containing only letters, numbers, `_`, or `-`.

There is intentionally no subject, category, or files field. The Platform UI
should omit those controls and fields. Images or other assets inserted by the
Markdown editor are represented by their uploaded URLs in `description`.
`POST /v6/support/tickets` remains a JSON-only operation and does not accept
multipart uploads or attachment metadata. Unknown fields such as `subject`,
`category`, or `files` are rejected with HTTP 400. A client that includes an
attachment must first use the separate upload operation below, then place its
returned canonical Filestack URL in the Markdown description.

A successful request returns HTTP 201 with the newly created authorized ticket
detail. The ticket is open, owned by the JWT member, marked read for that member,
and initially has no replies or assignees:

```json
{
  "id": "82982c2e-c9b2-4874-823d-5ef53e6569a4",
  "memberUserId": "123456",
  "memberHandle": "member_handle",
  "memberHandleColor": "#2D7E2D",
  "challengeId": "9f20b3ef-b052-4a0f-bfec-9a92ff385b0b",
  "description": "## Submission issue\n\nMy upload stalls after screening. [Diagnostic details](https://example.com/diagnostic).",
  "status": "OPEN",
  "openedAt": "2026-08-13T01:23:45.000Z",
  "updatedAt": "2026-08-13T01:23:45.000Z",
  "latestActivityAt": "2026-08-13T01:23:45.000Z",
  "responseCount": 0,
  "hasUnread": false,
  "assignees": [],
  "readBy": [
    {
      "userId": "123456",
      "readAt": "2026-08-13T01:23:45.000Z"
    }
  ],
  "responses": []
}
```

Expected failure responses are:

- HTTP 400 for a missing, blank, non-string, or over-length `description`; an
  invalid `challengeId`; malformed JSON; or any unrecognized body field.
- HTTP 401 for a missing or invalid bearer token, or a human token without a
  user ID.
- HTTP 403 for a machine-to-machine token. This is a member-authored workflow.
- HTTP 5xx when a required Identity, database, or notification-enqueue
  dependency fails. The UI should keep the Markdown draft available for retry.

Notification delivery after the database commit is retried asynchronously and
does not turn an otherwise successful HTTP 201 response into a failure.

## Attachment upload contract

Support attachments follow the same server-mediated shape as forum media
uploads. The browser sends one authenticated multipart request to Support API;
Support API validates the file and passes its bytes to the official Filestack
client's hosted multipart upload flow. Filestack selects its default hosted
storage; Support API does not set a bucket, container, path, region, or custom
storage location. The browser never uploads directly to S3 and never receives a
Filestack key, policy, signature, presigned URL, or storage target.

```http
POST /v6/support/attachments
Authorization: Bearer <Topcoder member JWT>
Content-Type: multipart/form-data; boundary=<browser-generated boundary>
```

The multipart body must contain exactly one `file` part. The file must be
non-empty and no larger than 2 MiB (2,097,152 bytes). The allowlist covers PNG,
JPEG, GIF, WebP, BMP, TIFF, plain text and logs, CSV, JSON, XML, PDF, common
Microsoft Office formats, and ZIP, GZIP, TAR, RAR, and 7z archives. The declared
MIME type must match the filename extension. Active or executable formats such
as SVG, HTML, JavaScript, and binaries are rejected.

A successful request returns HTTP 201:

```json
{
  "filename": "screenshot.png",
  "handle": "s7tdGfE5RRKFUxwsZoYv",
  "key": "a1RyBxiglW92bS2SRmqM_screenshot.png",
  "mimetype": "image/png",
  "size": 8331,
  "url": "https://cdn.filestackcontent.com/s7tdGfE5RRKFUxwsZoYv"
}
```

`key`, `mimetype`, and `size` are optional response metadata. The provider URL
is accepted from Filestack only when it is a direct HTTPS URL on
`cdn.filestackcontent.com` containing one valid handle path segment. Redirects,
transform paths, credentials, ports, query strings, fragments, and other hosts
are rejected. Provider failures are mapped to bounded 502 or 503 errors without
logging or returning uploaded content, provider bodies, request URLs, or the
Filestack API key. The complete hosted multipart flow uses
`OUTBOUND_HTTP_TIMEOUT_MS` as its deadline with a twenty-second maximum,
ensuring a stalled provider returns a retryable 503 before the public API
gateway can replace it with an opaque 504.

Provider throttling (HTTP 429) and provider HTTP 5xx responses also return 503;
other provider rejections return 502. Neither status exposes provider bodies.

The Node HTTP adapter in `filestack-js@3.51.6` is patched through pnpm's
`patchedDependencies` (`patches/filestack-js@3.51.6.patch`). Its upload body
streams use `stream.pipeline` so asynchronous write errors, including
`ECANCELED` during deadline cancellation, reject the request instead of
terminating the API process. The patch also checks response cancellation before
clearing the request reference. Both Docker dependency stages copy the patch
before installation. Keep this patch when upgrading the SDK until the upstream
transport handles these cases; `filestack-http.spec.ts` exercises the installed
adapter, cancellation, interrupted responses, and a complete 2 MiB body.

### ECS outbound network access

The ECS task must be able to complete HTTPS connections to
`upload.filestackapi.com` and the regional `upload-<region>.filestackapi.com`
endpoints selected by Filestack. In an AWS Network Firewall domain allowlist,
the `.filestackapi.com` suffix covers these endpoints. The task also needs
access to the storage endpoint returned by Filestack; the current dev app
selects an S3 host covered by the existing `.amazonaws.com` allowlist entry.

A permitted TCP connection alone does not establish HTTPS connectivity. A
firewall can drop the TLS handshake based on its server name before the upload
request is sent. This produces the bounded 503 response after
`OUTBOUND_HTTP_TIMEOUT_MS`, even for tiny files. Check Network Firewall alert
logs for blocked `upload.filestackapi.com` TLS traffic before increasing the
timeout. Verify changes with an upload from the ECS network, since a successful
upload from a developer machine does not exercise the same firewall rules.

## Data model and unread behavior

Prisma owns a dedicated PostgreSQL `support` schema. The initial migration
creates tickets, chronologically ordered responses, many-to-many assignees,
ticket read states, response read receipts, and a notification outbox.
Closed ticket responses include the stored closer user ID for audit display.

An absent receipt means unread. List responses compare the caller's
`lastReadAt` with the latest request, response, or close activity. Opening or
writing a response marks that content read for its author. Loading a ticket
does not mutate state; clients explicitly call the `read` operation after a
successful load.

## Notifications

Notification intents are committed in the same database transaction as the
domain change. A multi-instance-safe outbox worker attempts delivery after the
commit and retries failed intents with capped exponential backoff.

- A new ticket emails all users currently assigned the
  `Topcoder Support Team` role and posts to Slack.
- A Support Team reply emails the member who opened the ticket.
- A ticket-owner reply to a closed ticket atomically reopens it, emails the
  Support Team, and posts to Slack.
- Closing a ticket emails the member and posts to Slack.
- Assigning a ticket to a Support Team member posts to Slack only, so the rest
  of the team sees who picked the ticket up.

Slack messages are multi-line: an event headline, the challenge as a link to
`CHALLENGE_APP_BASE_URL/challenges/{challengeId}` when the ticket has one, the
support ticket link, and — for a new ticket — the request body as a sanitized,
bounded plain-text preview that keeps the author's own line and paragraph breaks
so separate paragraphs and list items do not run together.

Email is published through Bus API v6 to Kafka topic
`external.action.email`. `tc-bus-api-wrapper` appends `/bus/events`, so
`BUSAPI_URL` must be the API base ending in `/v6`, not an `/eventBus` or full
event URL. The outbound M2M client needs `write:bus_api`; role-recipient lookup
also needs `read:roles`.

Slack is posted from the ECS-hosted service using `chat.postMessage`, following
the existing Topcoder Leave API pattern. Both HTTP status and Slack's response
body `ok` flag are checked. Notification intents must commit atomically with the
ticket mutation; post-commit delivery failures are retried without changing the
successful ticket response. Logs exclude markdown, addresses, and secrets.

## Local development

Node.js 26.13.1 is the development and build runtime. Run `nvm use` in this
project before invoking pnpm so the local toolchain matches the container
build stages. Production uses Alpine 3.24's Node.js package at version 26.5.1
or newer.

```bash
nvm use
cp .env.example .env
pnpm install
pnpm prisma:migrate:deploy
pnpm start:dev
```

The Platform UI local proxy expects this service at port `3014`; set
`PORT=3014` locally if Platform UI is also running. The container defaults to
the ECS-configured port (normally `3000`).

Validation commands:

```bash
pnpm lint
pnpm test --runInBand
pnpm build
```

## Configuration

See `.env.example` for the complete list. Secrets such as
`AUTH0_CLIENT_SECRET` and `SLACK_BOT_KEY` must be stored as encrypted values and
must never be committed.

Attachment upload requires server-side `FILESTACK_API_KEY` for a Filestack app
with application security disabled. Policy/signature mode is deliberately not
supported because a delivery credential embedded in ticket Markdown must not
also grant upload authority. If either `FILESTACK_SECURITY_POLICY` or
`FILESTACK_SECURITY_SIGNATURE` is configured, the endpoint fails closed with
HTTP 503.
The current Support ECS task and DEV Support/common SSM paths do not provide
this API-key name. Before deployment, operations must create a SecureString
parameter under `/config/support-api-v6/appvar/FILESTACK_API_KEY` in each
environment. A missing or unsupported configuration fails closed with HTTP
503; credentials are never accepted from request data.

The four SendGrid dynamic-template IDs are:

- `SENDGRID_SUPPORT_NEW_TICKET_TEMPLATE_ID`
- `SENDGRID_SUPPORT_REPLY_TEMPLATE_ID`
- `SENDGRID_SUPPORT_REOPENED_TEMPLATE_ID`
- `SENDGRID_SUPPORT_CLOSED_TEMPLATE_ID`

Every template receives `ticketId`, `ticketUrl`, member/actor handles,
challenge context, and a bounded plain-text preview. The full markdown body is
not written to application logs. Known placeholder values such as `REPLACE_ME`
are rejected before Bus API publication.

Reopened-template data contains `ticketId`, `ticketUrl`, `memberHandle`,
`challengeId`, `responsePreview`, and `reopenedAt`. Notification failures retain
only outbox ID, channel, type, attempt, status, and a sanitized integration code;
provider messages, response bodies, addresses, markdown, and secrets are not
written to the database or logs.

## Deployment

CircleCI validates the service while building its image, then invokes the
shared Topcoder deployment suite with `APPNAME=support-api-v6` and platform
`FARGATE`. It reads:

- `/config/support-api-v6/deployvar`
- `/config/support-api-v6/appvar`
- `/config/common/global-appvar`

The pipeline deploys to an existing ECS service; it intentionally does not
provision infrastructure. Before the first deployment, operations must provide
the ECR repository, ECS service/task family, target group, database and secret,
and SSM values. The production image installs Alpine 3.24's dynamically linked
Node.js package (at least 26.5.1-r0) and OpenSSL libraries (at least 3.5.8-r0),
while npm and pnpm remain in build-only stages. These package constraints are
minimum security versions rather than exact pins because Alpine repositories
replace older package revisions when updates are published. Container startup
applies pending Prisma migrations before the API process starts; Prisma's
advisory lock keeps concurrent ECS task starts safe. API Gateway must map
`/v6/support` to the target group.

Serving Platform UI at `support.topcoder.com` is a separate infrastructure
step: configure DNS, certificate, CloudFront alternate domain and SPA fallback,
the authentication return URL, and API CORS. Use
`SUPPORT_APP_BASE_URL` per environment so notification links never point from a
development event to production. `CHALLENGE_APP_BASE_URL` sets the Work app host
used for Slack challenge links and defaults to `https://work.topcoder.com`.

## Shared authentication and bus client (v6 refresh)

This branch uses `tc-core-library-js` **4.0.0-rc.1**. Use its named
`createJwtVerifier` / `createJwtAuthenticator`, `createM2MClient`, and
`createBusApiClient` exports for shared authentication and bus API publishing.
Service-specific roles, scopes, sessions and ownership checks remain in this service.
The former bus wrapper dependency and local JWT cryptography must not be reintroduced.

RSA verification requires an exact configured issuer and audience (`JWT_AUDIENCE`
for client tokens, `AUTH0_AUDIENCE` for machine/API tokens, or this service's explicit
issuer-policy settings). HMAC secrets must be at least 32 bytes; no default secret
is supplied. Expiry is enforced. Machine identity comes from the shared verifier,
not the presence of scopes. Supply real development credentials through the service's
existing environment configuration before deployment.

Bus publishers use `createBusApiClient(config).postEvent(event)` with the existing
event envelope and optional key. Configure `BUSAPI_URL` for v6 and the existing
OAuth credentials/token provider. The client uses bounded HTTPS requests and does
not retry POSTs automatically. Application retry/outbox behavior remains local.

See the [core migration guide](https://github.com/topcoder-platform/tc-core-library-js/blob/v4.0.0-rc.1/MIGRATION.md)
for the API mapping, compatibility requirements, and rollout scope.

## Production technical and security runbook

[Service overview and runbook contents](docs/runbook-01-service-overview.md)
