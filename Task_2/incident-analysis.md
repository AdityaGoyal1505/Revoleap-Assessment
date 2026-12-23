
# Task 2 — Incident Analysis

## 1. Incident Summary

At 14:00 UTC, Lambda worker concurrency was increased from 20 to 100. The downstream Partner API has a stated capacity of approximately 50 requests per second. Each message takes around one second to process and makes one Partner API call.

When the Partner API returns HTTP 429 (Too Many Requests), the current Lambda handler immediately re-enqueues the same message and returns success. This acknowledges the original message even though delivery has failed.

This retry behavior can create a rapid retry loop, increase duplicate processing, and put additional pressure on the Partner API.

## 2. Observed Metrics

| UTC | Incoming/s | Sent/s | Oldest Message Age | Partner 429/s | DLQ Total |
|---|---:|---:|---:|---:|---:|
| 13:55 | 30 | 30 | 8s | 0 | 0 |
| 14:05 | 80 | 48 | 146s | 31 | 4 |
| 14:15 | 35 | 22 | 410s | 65 | 39 |
| 14:20 | 35 | 21 | 530s | 68 | 61 |

**Metric interpretation:** The backlog calculation below assumes that `Sent/s` represents successful deliveries, not total Partner API attempts. HTTP 429 responses may include retry attempts and therefore do not necessarily represent unique messages.

## 3. Key Observations

- The oldest message age increased from 8 seconds to 530 seconds, exceeding the permitted 120-second limit.
- At 14:20 UTC, incoming traffic is 35 messages/second while successful delivery is 21 messages/second.
- Assuming these figures represent incoming messages and successful deliveries, the backlog is growing by approximately 14 messages/second.
- Partner API 429 responses increased significantly, indicating downstream rate limiting.
- DLQ total increased from 0 to 61, showing that some messages are reaching the dead-letter queue.
- Lambda errors being low or near zero would not prove successful delivery because the handler may be acknowledging messages after failed Partner API requests.

## 4. Likely Root Cause

The most likely cause is a combination of excessive Lambda concurrency and unsafe retry handling.

1. Increasing concurrency from 20 to 100 allowed more requests to reach the Partner API simultaneously.
2. The Partner API has an approximate capacity of 50 requests/second, so excess requests may receive HTTP 429.
3. Instead of applying controlled backoff, the Lambda handler immediately re-enqueues rejected messages.
4. It then returns success, acknowledging the original message.
5. This can create repeated processing and additional queue load without guaranteeing successful delivery.

The concurrency increase is a strong suspected trigger, but the exact request rate and retry contribution must be confirmed from logs and Partner API metrics.

## 5. How to Verify the Hypothesis

Check the following before treating the hypothesis as confirmed:

- Inspect Lambda logs for HTTP status codes, message IDs, timestamps, and retry attempts.
- Check SQS message receive counts and message age.
- Confirm the Partner API's actual rate limit, its scope, and whether it provides a `Retry-After` header.
- Compare total API attempts with successful deliveries.
- Check whether 429 responses continue when request volume is below the confirmed Partner API limit.
- Review DLQ messages to identify their failure reasons and whether they represent repeated delivery attempts.

## 6. Immediate Mitigation — First 15 Minutes

| Time | Action |
|---|---|
| 0–3 min | Declare the incident, notify the incident lead, freeze further concurrency increases, and communicate the impact. |
| 3–7 min | Identify the faulty retry behavior. If a tested feature flag or safe rollback is available, disable immediate re-enqueue-and-acknowledge logic. Otherwise, pause or restrict message consumption with incident lead approval while preparing a safe fix. Do not acknowledge failed deliveries. |
| 7–11 min | Reduce Lambda concurrency and introduce controlled retries with exponential backoff and jitter. Respect the Partner API's `Retry-After` header when provided. |
| 11–15 min | Monitor successful delivery rate, incoming rate, oldest-message age, 429 responses, and DLQ growth. Communicate the mitigation status. |

The concurrency setting must be treated as a temporary protective control, not as a complete rate limiter. A shared rate limiter should control aggregate requests across all Lambda executions.

## 7. Capacity Considerations

With an approximate one-second processing time, concurrency of 20 gives a theoretical processing capacity of about 20 messages/second, assuming one message per execution and no additional overhead.

At an incoming rate of 35 messages/second, that capacity would still allow the backlog to grow by approximately 15 messages/second.

Therefore:

- Protect the Partner API by keeping aggregate requests below its confirmed rate limit, with some safety headroom.
- If safe delivery capacity is below incoming traffic, apply backpressure or reduce message ingress where possible.
- Once the Partner API is healthy, successful delivery throughput must exceed incoming traffic to drain the backlog.
- Use a shared rate limiter rather than relying only on Lambda concurrency.

## 8. Recovery Priorities

1. Stop the immediate re-enqueue-and-acknowledge retry loop.
2. Protect the Partner API with controlled request rate and concurrency.
3. Retry transient failures using exponential backoff, jitter, and `Retry-After` when available.
4. Ensure idempotency to prevent duplicate external deliveries.
5. Inspect DLQ messages and identify permanent failures.
6. Replay eligible messages only after the underlying issue is fixed and replay is approved.
7. Monitor queue age and successful delivery throughput until normal operation is restored.

See `architecture-flow.md` for the proposed retry and delivery architecture, and `incident-runbook.md` for operational recovery steps.
