
# Task 2 — Queue Architecture and Retry Design

## 1. Current Architecture

```mermaid
flowchart TD
    A[Incoming Messages] --> B[Main SQS Queue]
    B --> C[Lambda Worker]
    C --> D[Partner API]

    D -->|HTTP 200 Success| E[Acknowledge Original Message]
    D -->|HTTP 429| F[Immediately Re-enqueue Same Message]
    F --> G[Return Success]
    G --> E

    B -->|Max Receive Count Exceeded| H[Dead Letter Queue]
```

### Problems in the Current Design

- Lambda concurrency was increased from 20 to 100 without accounting for the Partner API's approximate 50 requests/second capacity.
- HTTP 429 responses trigger immediate retries instead of controlled backoff.
- The handler returns success after re-enqueuing, acknowledging the original message even though delivery has not succeeded.
- Repeated retries can increase queue load, duplicate processing, and downstream API pressure.
- A message acknowledged after re-enqueue is no longer available for the original queue's redrive policy. Therefore, the DLQ does not necessarily capture that original failed delivery.
- Low Lambda error counts can hide delivery failures if the handler reports success after an unsuccessful API call.

## 2. Proposed Architecture

```mermaid
flowchart TD
    A[Incoming Messages] --> B[Main SQS Queue]
    B --> C[Lambda Worker]
    C --> D[Idempotency Check]
    D --> E[Shared Rate Limiter]
    E --> F[Partner API]

    F -->|Success| G[Record Successful Delivery]
    G --> H[Acknowledge Original Message]

    F -->|HTTP 429 / Transient Failure| I[Calculate Retry Delay]
    I --> J[Retry Queue]
    J -->|After Delay| B

    F -->|Permanent Failure| K[Dead Letter Queue]

    B -->|Receive Count Exceeded| K

    L[CloudWatch Metrics and Alarms] --> M[SNS Notifications]
    M --> N[On-call Engineer]
```

**Important message-safety rule:** For a transient failure, the Lambda worker must successfully publish the retry message to the retry queue before acknowledging the original message. If publishing fails, it must not acknowledge the original. If publishing succeeds but acknowledgement fails, the original may be processed again, so idempotency must prevent duplicate external delivery.

Permanent failures should be sent to the DLQ with the failure reason recorded. The original should only be acknowledged after the DLQ write succeeds.

## 3. Key Improvements

### A. Control Lambda Concurrency and API Request Rate

- Configure the Lambda SQS event source's maximum concurrency to limit the number of simultaneous executions.
- Start with a conservative concurrency setting and adjust using observed processing time and Partner API responses.
- Implement a shared rate limiter across Lambda executions to keep aggregate Partner API requests below the confirmed quota, with safety headroom.
- Do not treat Lambda concurrency as an exact requests-per-second limit.

### B. Implement Controlled Retries

For HTTP 429 and retryable transient failures:

- Respect the Partner API's `Retry-After` header when available.
- Otherwise, use exponential backoff with jitter.
- Example starting delays:

| Retry Attempt | Base Delay |
|---|---:|
| 1 | 2 seconds |
| 2 | 4 seconds |
| 3 | 8 seconds |
| 4 | 16 seconds |
| 5 | 32 seconds |

- Add random jitter to avoid many messages retrying simultaneously.
- Set a maximum retry count and route exhausted messages to the DLQ.
- Do not immediately re-enqueue and acknowledge a failed message.

### C. Idempotency and Duplicate Prevention

SQS Standard queues provide at-least-once delivery, so a message may be processed more than once.

- Assign each delivery a stable unique delivery ID.
- Store delivery state in a persistent idempotency store.
- Use an atomic conditional write or equivalent concurrency-safe operation so two Lambda executions cannot process the same delivery simultaneously.
- Distinguish between `PROCESSING` and `DELIVERED` states.
- Mark a delivery as successful only after the Partner API confirms acceptance.
- Use a partner-supported idempotency key or status lookup where available.

A local idempotency record alone cannot guarantee exactly-once external delivery if the Partner API accepts a request but the response is lost. Partner-side idempotency or status verification is needed to handle that uncertainty safely.

### D. Retry Queue and Message Safety

- Publish transient failures to a dedicated retry queue with the calculated delay.
- Acknowledge the original message only after the retry message is successfully published.
- Preserve the original delivery ID and relevant metadata in every retry.
- If publishing fails, leave the original unacknowledged so it can be retried.
- If publishing succeeds but acknowledgement fails, allow duplicate processing to be handled through idempotency.
- Configure the main queue's redrive policy and the retry queue's failure handling so messages cannot retry indefinitely.

### E. DLQ Handling

- Configure a maximum receive count for messages that repeatedly fail processing.
- Route permanent failures and exhausted retries to a DLQ.
- Preserve the message body, delivery ID, timestamps, and failure reason.
- Inspect DLQ messages before replay.
- Replay only after the underlying problem is fixed, idempotency is verified, and an authorized person approves the replay.

### F. Lambda and SQS Configuration

- Set the SQS visibility timeout longer than the Lambda function timeout, with an appropriate retry margin.
- Configure batch size based on processing behavior and downstream capacity.
- Handle partial batch failures where appropriate, so one failed message does not unnecessarily cause successful messages in the same batch to be retried.
- Ensure acknowledgement/deletion happens only after successful processing or safe transfer to the retry/DLQ path.

## 4. Monitoring and Alerting

Use CloudWatch metrics, Lambda logs, and Partner API response metrics to monitor:

| Metric | Purpose |
|---|---|
| ApproximateAgeOfOldestMessage | Detect delayed delivery |
| ApproximateNumberOfMessagesVisible | Track queue backlog |
| ApproximateNumberOfMessagesNotVisible | Track messages being processed |
| DLQ message count | Detect repeated or permanent failures |
| Lambda errors and throttles | Identify worker failures |
| Partner API HTTP 429 count | Detect rate limiting |
| Successful delivery rate | Measure actual business delivery |
| Retry attempts | Detect retry loops and repeated failures |

Create alarms for:
- Oldest message age exceeding 120 seconds.
- Sustained increases in Partner API 429 responses.
- Unexpected DLQ growth.
- Successful delivery throughput remaining below incoming traffic.
- Lambda errors or throttles increasing unexpectedly.

## 5. Recovery and Scaling Strategy

1. Stop unsafe immediate retries and protect the Partner API.
2. Reduce concurrency and apply shared rate limiting.
3. Restore controlled retry behavior.
4. Confirm Partner API health and the permitted request rate.
5. Increase processing capacity gradually while monitoring 429 responses.
6. Ensure successful delivery throughput exceeds incoming traffic until the backlog is cleared.
7. Inspect and safely replay eligible DLQ messages.

## 6. Assumptions and Validation

- The Partner API's stated 50 requests/second capacity and its scope must be confirmed.
- The availability and meaning of `Retry-After` and partner idempotency support must be verified.
- Retry delays shown above are initial design values and should be validated against partner guidance.
- Exact concurrency, batch size, visibility timeout, and maximum receive count should be finalized through testing.
- The shared rate limiter and persistent idempotency store are proposed components, not assumed existing services.
