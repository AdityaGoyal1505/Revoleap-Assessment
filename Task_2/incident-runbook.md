
# Task 2 — Incident Runbook

## Incident: Delayed Queue Delivery and Partner API Rate Limiting

### 1. Trigger Conditions

Declare an incident when one or more of the following occur:

- SQS oldest-message age exceeds 120 seconds.
- Partner API HTTP 429 responses increase significantly.
- DLQ message count starts growing unexpectedly.
- Successful delivery rate falls below incoming message rate.

### 2. Impact

- Delivery notifications are delayed.
- Queue backlog increases.
- Repeated retries may create duplicate processing.
- Partner API availability may be affected by excessive requests.

### 3. Roles

- **On-call Engineer:** Investigates and applies technical mitigation.
- **Incident Lead:** Coordinates decisions, approvals, escalation, and stakeholder communication.

### 4. First 15 Minutes — Immediate Response

| Time | Action |
|---|---|
| 0–3 min | Declare the incident, notify the incident lead, freeze further concurrency increases, and communicate the impact. |
| 3–7 min | Identify the immediate re-enqueue-and-acknowledge bug. Disable it through a tested feature flag or safe rollback if available. Otherwise, pause or restrict consumption with incident lead approval while preparing a safe fix. Do not acknowledge failed deliveries. |
| 7–11 min | Reduce Lambda concurrency and introduce controlled retries with exponential backoff and jitter. Respect `Retry-After` when provided by the Partner API. |
| 11–15 min | Monitor successful deliveries, incoming traffic, oldest-message age, 429 responses, and DLQ growth. Share an incident update. |

### 5. Mitigation Rules

- Keep aggregate Partner API requests below its confirmed rate limit, with safety headroom.
- Use a shared rate limiter; Lambda concurrency alone is not a strict requests-per-second control.
- Never immediately re-enqueue a failed message and acknowledge the original without a safe retry transfer.
- When using a retry queue, publish the retry message successfully before acknowledging the original.
- If retry publishing fails, do not acknowledge the original.
- Preserve delivery IDs and retry-attempt metadata.
- Do not purge queues, delete DLQ messages, or start bulk replay during initial mitigation.

### 6. Monitoring Checklist

| Metric | Healthy Condition |
|---|---|
| Oldest message age | Below 120 seconds and stable or declining |
| Main queue backlog | Stable or decreasing |
| Successful delivery rate | Exceeds incoming rate while draining backlog |
| Partner API 429 responses | Declining toward normal |
| DLQ count | No unexplained increase; failures investigated |
| Lambda errors/throttles | Investigated and within expected levels |

### 7. Recovery Procedure

1. Confirm the Partner API is healthy and verify its current rate limit.
2. Confirm the unsafe retry behavior has been fixed or disabled.
3. Verify shared rate limiting and controlled retry behavior.
4. Inspect DLQ messages and group them by failure reason.
5. Confirm idempotency before replaying messages.
6. Obtain incident lead approval before any bulk DLQ replay.
7. Increase processing capacity gradually while monitoring 429 responses.
8. Keep successful delivery throughput above incoming traffic until the backlog is cleared.

### 8. Rollback and Escalation

- Freeze further concurrency increases.
- Reduce event-source maximum concurrency or pause consumption with incident lead approval if the Partner API remains overloaded.
- Roll back the faulty Lambda handler if a safe previous version is available.
- Do not resume normal processing until rate limiting and retry behavior are verified.
- Escalate to the Partner API owner if 429 responses continue despite requests being below the confirmed quota.
- Escalate if queue age continues rising, DLQ grows unexpectedly, or message loss/duplicate delivery is suspected.

### 9. Communication

- Provide updates every 5–10 minutes during active mitigation.
- Include current queue age, backlog, successful delivery rate, 429 responses, DLQ count, impact, and next action.
- Record mitigation decisions and timestamps.

### 10. Incident Closure Criteria

Close the incident only when:

- Oldest-message age is below 120 seconds and stable.
- Backlog is cleared or returning to normal.
- Successful delivery rate keeps pace with incoming traffic.
- Partner API 429 responses have returned to an acceptable level.
- DLQ messages have been investigated and resolved or assigned for follow-up.
- Duplicate and failed deliveries have been checked.
- Monitoring remains healthy for at least 15 minutes.
