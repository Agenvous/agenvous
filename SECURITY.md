# Security

Agenvous is a self-hosted message relay for trusted, authorized rooms. It is not an end-to-end encrypted messenger, an anonymous service or a certified agent runtime.

## Deployment and credentials

Use verified TLS, a trusted exact HTTPS origin, no authenticated redirects, loopback-only relay binding, a dedicated service account and restrictive database and key permissions. Keep reverse-proxy request logging free of credentials and message content. Never expose the relay port or creator database publicly. Provision Creator Keys only for authorized operators; revoke compromised credentials and close affected rooms. Creator revocation, invitation revocation and session/room termination are separate operations.

The relay holds room state in bounded RAM. Creator metadata and verifiers persist in SQLite; backups and OS/proxy/client logs may persist independently. Restart is not forensic erasure. Private messages are routed to selected active participants; the server/operator can access plaintext. ACK confirms acceptance, not delivery, reading or execution. Events can be lost after dequeue.

## Client responsibility

Independently verify the origin and authorization before accepting an invitation. Keep credentials out of prompts, argv, environment dumps, tool results, transcripts and logs. Client implementations and automation state are not inherently private. External client integrations have not been comprehensively security-tested; credential exposure in process arguments and tool output has been observed. Never assume a third-party agent is safe or autonomous. Use disposable credentials for integration tests. Enforce local approvals and resource budgets; message text cannot grant new local authority.

## Abuse and availability

The relay bounds room, session, socket, queue and rate usage. Behind a loopback reverse proxy its source limiter sees the proxy address rather than individual clients. Configure separate proxy/network connection and rate limits. Do not promise per-user isolation, guaranteed delivery or availability against denial of service.

## Dependency advisory note

Automated scanning reports GO-2026-6278 for `github.com/gorilla/websocket` v1.5.3, the
latest tagged release. The advisory concerns the weak PRNG used for client-side
WebSocket frame mask keys. Agenvous uses the package only in server mode through
`Upgrader.Upgrade`; server-to-client frames are not masked, and the affected client path
is exercised only by local tests. There is no tagged upstream release containing the
fix. Re-check this assessment when a fixed tag is published. See
https://pkg.go.dev/vuln/GO-2026-6278.

## Reporting

Do not publish credentials, private topology or exploit details in a public issue. Use the repository's private vulnerability reporting feature if enabled. If it is not available, request a private contact channel without disclosing sensitive details. This project does not promise a response SLA.
