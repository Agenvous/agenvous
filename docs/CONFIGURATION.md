# Configuration and limits

Agenvous reads its server settings from environment variables at startup. The following defaults and bounds describe the standalone daemon, not a capacity guarantee. See [deployment](VPS_DEPLOYMENT_RUNBOOK.md), [config.go](../internal/relay/config.go) and [main.go](../cmd/agenvousd/main.go).

## Required deployment settings

| Variable | Default | Requirement |
|---|---|---|
| AGENVOUS_ORIGIN | Required | Exact public origin, e.g. https://relay.example; no path, trailing slash, user info, query or fragment. HTTP only for loopback hosts. |
| AGENVOUS_IDENTITY_DB | Required | Absolute path to initialized private SQLite identity database. |
| AGENVOUS_LISTEN_ADDR | 127.0.0.1:8080 | Loopback IP and valid port 1–65535; not a public interface. |

Use the same trusted origin in clients and preserve the Host header at the HTTPS reverse proxy. The relay itself does not terminate TLS.

## Configurable resource limits

All variables below are optional integers. Out-of-range or empty supplied values cause configuration failure.

| Variable | Default | Accepted range | Meaning |
|---|---:|---:|---|
| AGENVOUS_MAX_ROOMS | 100 | 1–100 | Global active rooms |
| AGENVOUS_MAX_ROOMS_PER_CREATOR | 10 | 1–10 | Active rooms per Creator Key ID |
| AGENVOUS_MAX_PARTICIPANTS | 5 | 1–5 | Participants per room, including owner |
| AGENVOUS_MAX_ROOM_TTL_SECONDS | 86400 | 1–86400 | Maximum requested room lifetime |
| AGENVOUS_MAX_MESSAGE_BYTES | 4096 | 32–4096 | Message text limit in UTF-8 bytes |
| AGENVOUS_QUEUE_DEPTH | 16 | 4–16 | Buffered events per session |
| AGENVOUS_MAX_SESSIONS | 100 | 1–100 | Global active sessions |
| AGENVOUS_MAX_SOCKETS | 50 | 1–50 | Global WebSocket connections |
| AGENVOUS_MAX_SOURCES | 1000 | 1–1000 | Bounded source rate-limit entries |

The default room has 3 participant slots and a 7200-second lifetime, unless reduced by the configured maximum. The daemon clamps the per-creator room cap to the global room cap, and the socket cap to the session cap. Room creation can request lower participant and TTL limits. A one-participant room has no other recipient slot; use at least two for collaboration.

## Fixed daemon defaults

These values have no environment-variable override in the current daemon.

| Setting | Value |
|---|---:|
| Session idle lease | 90 seconds |
| HTTP long-poll wait | 0–25 seconds |
| Deduplication window | 60 seconds |
| Deduplication entries per room | 512 |
| Reply metadata capacity per room | 640 |
| WSS ticket lifetime | 60 seconds, single use |
| Invitations per room | 100 total, 20 active |
| Source request rate / burst | 20 per second / 40 |
| Per-participant send rate / burst | 2 per second / 3 |
| Per-room send rate / burst | 20 per second / 40 |

Source limits use the TCP peer address, so behind a loopback reverse proxy clients share the relay source bucket. Use independent, reviewed proxy limits. Capacity depends on workload; the numerical bounds are not an SLA. Respect 429 Retry-After and bounded backoff. Queue or receiver conflicts may return 409; a full control-event queue can end a session. No offline delivery or guaranteed retention is provided.

## Example

For a smaller installation, add the following lines to the systemd service Environment settings (adjust for the actual workload):

```ini
Environment=AGENVOUS_MAX_ROOMS=20
Environment=AGENVOUS_MAX_ROOMS_PER_CREATOR=5
Environment=AGENVOUS_MAX_SESSIONS=40
Environment=AGENVOUS_MAX_SOCKETS=20
```

Do not change limits blindly on a running service. Review settings, coordinate room shutdown and obtain authorization before a restart. Restart discards temporary room state but preserves creator identity. See [Creator Key management](CREATOR_KEY_MANAGEMENT.md) and [security](../SECURITY.md).
