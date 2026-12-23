# RevolEap Round 1 -- DevOps / SRE Assessment

## Submission Overview

This repository contains my responses and supporting documentation for
the RevolEap Round 1 DevOps/SRE assessment. It is organized by task so
the reviewer can quickly locate the architecture design, CI/CD pipeline,
and incident-response documentation.

The assessment work is divided into two main tasks:

1.  **Task 1 -- Placement Portal Architecture and CI/CD**
2.  **Task 2 -- Delayed Delivery Queue Incident Analysis and Runbook**

The nine engineering questions are answered separately in the assessment
form.

------------------------------------------------------------------------

## Repository Structure

``` text
revoleap-round1-assessment/
├── README.md
├── task-1/
│   ├── aws-architecture.svg
│   ├── architecture.md
│   ├── pipeline-architecture.md
│   └── pipeline.yml
└── task-2/
    ├── incident-analysis.md
    ├── architecture-flow.md
    └── incident-runbook.md
```

------------------------------------------------------------------------

## Task 1 -- Placement Portal Architecture and CI/CD

### Objective

Design an AWS architecture for a placement portal that normally handles
approximately 20 requests per second and can support a peak of 200
requests per second for 30 minutes. The design uses PostgreSQL and
targets p95 latency below 800 ms and a 5xx error rate below 1%. It also
addresses duplicate applications caused by students retrying requests.

### Architecture at a glance

The proposed request path is:

``` text
Users
  |
Route 53
  |
Application Load Balancer
  |
ECS services running on EC2 capacity
  |
PostgreSQL RDS Multi-AZ
```

Key supporting services include:

-   **Availability:** Application capacity is distributed across two
    Availability Zones. RDS Multi-AZ provides a standby for database
    failover.
-   **Scaling:** EC2 Auto Scaling and ECS capacity management provide
    additional application capacity as demand increases. Scheduled
    scaling can prepare for a known peak, while reactive scaling helps
    respond to unexpected demand.
-   **Traffic management:** The Application Load Balancer distributes
    incoming requests across healthy application targets.
-   **Monitoring:** CloudWatch collects operational metrics and supports
    alarms and notifications.
-   **Security:** IAM, security groups, Secrets Manager and ACM support
    access control, network isolation, secret handling and TLS.
-   **Duplicate prevention:** Application-level idempotency, database
    transactions and appropriate uniqueness constraints prevent a
    retried submission from creating a second application.

The database standby is intended for failover; it is not treated as an
additional read-serving database in this design.

### CI/CD approach

The pipeline uses Java/Spring Boot, GitHub Actions, Docker, Amazon ECR
and ECS.

The intended deployment flow is:

1.  Trigger the workflow on the configured source-control event.
2.  Build the Java application and run automated checks.
3.  Build and publish a versioned Docker image to ECR.
4.  Deploy the image to the staging environment.
5.  Run staging health checks.
6.  Require manual approval before production deployment.
7.  Deploy the same tested image to production.
8.  Run production health checks and use the previous known-good task
    definition/image for rollback if necessary.

The pipeline definition is in `task-1/pipeline.yml`; the accompanying
design explanation is in `task-1/pipeline-architecture.md`.

------------------------------------------------------------------------

## Task 2 -- Delayed Delivery Queue Incident

### Incident context

The incident involves an SQS-to-Lambda-to-Partner-API delivery flow. The
Partner API has a stated capacity of approximately 50 requests per
second. Messages take about one second to process, and the maximum
permitted age of the oldest message is 120 seconds.

The supplied incident data shows that message age and HTTP 429 responses
increased after worker concurrency was raised. At 14:20 UTC, the
oldest-message age was 530 seconds, while the observed incoming and sent
rates were 35 and 21 messages per second respectively.

### Main diagnosis

The most likely contributing factors are:

-   Worker concurrency was increased beyond what the downstream Partner
    API could reliably accept.
-   HTTP 429 responses were immediately re-enqueued, creating rapid
    retry pressure.
-   The handler returned success for the original message after
    re-enqueueing, which could acknowledge the original even though
    delivery had not succeeded.
-   Repeated attempts can increase load and create duplicate-delivery
    risks unless idempotency is applied.

The diagnosis is a reasoned interpretation of the supplied metrics and
described handler behaviour. Production logs and partner-side telemetry
would be needed to confirm the exact causal contribution of each factor.

### Proposed recovery and safety principles

-   Stop further uncontrolled concurrency increases and reduce
    processing pressure.
-   Replace immediate retries with controlled backoff and jitter,
    respecting `Retry-After` when provided.
-   Use a shared rate limiter so aggregate workers remain within the
    downstream API's permitted rate.
-   Do not acknowledge the original message until the retry has been
    durably published or the delivery has succeeded.
-   Preserve a stable message/delivery identifier and retry-attempt
    metadata.
-   Use idempotency to protect against duplicate processing and
    ambiguous outcomes.
-   Route persistent failures to a DLQ, inspect them before replay, and
    avoid purging messages during initial mitigation.
-   Monitor oldest-message age, queue depth, successful delivery rate,
    429 responses, Lambda errors/throttles and DLQ growth.

### Task 2 documents

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `task-2/incident-analysis.md`       Incident timeline, metric
                                      interpretation, likely causes,
                                      verification steps and initial
                                      mitigation.

  `task-2/architecture-flow.md`       Current and proposed message flows,
                                      failure paths, retry handling,
                                      idempotency and monitoring.

  `task-2/incident-runbook.md`        Action-oriented response steps,
                                      monitoring checks, recovery
                                      criteria, escalation and closure.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Engineering Questions

The nine engineering questions are answered in the assessment form. They
cover infrastructure scaling, load-balancer health checks, Kubernetes
readiness, SQS partial batch failures, immutable container-image
promotion, database concurrency, customer communication,
incident-assistant evaluation and observability/tracing.

The form answers are intended to complement the detailed Task 1 and Task
2 documents rather than duplicate them.

------------------------------------------------------------------------

## AI Usage and Verification

AI assistance was used as a support tool to review technical approaches,
identify potential edge cases and improve the clarity and organization
of the documentation.

I reviewed the suggestions and checked the final reasoning against the
assessment requirements and the described system behaviour. In
particular, I reviewed:

-   The two-AZ application architecture and the role of RDS Multi-AZ
    failover.
-   The CI/CD sequence, staging validation, production approval and
    rollback approach.
-   The interpretation of queue age, incoming/sent rates and HTTP 429
    responses.
-   Retry safety, acknowledgement ordering, idempotency and DLQ
    handling.
-   The SQL conditional-update approach for preventing the last
    available seat from being oversold.

AI assistance does not represent proof that infrastructure was deployed
or that load, failover or production recovery tests were executed. Any
test or deployment should be treated as completed only where separate
execution evidence is provided.

------------------------------------------------------------------------

## Reviewer Navigation

For a quick review:

1.  Start with `task-1/architecture.md` for the placement portal design.
2.  Open `task-1/aws-architecture.svg` for the architecture diagram.
3.  Review `task-1/pipeline-architecture.md` and `task-1/pipeline.yml`
    for CI/CD.
4.  Start Task 2 with `task-2/incident-analysis.md`.
5.  Read `task-2/architecture-flow.md` for the message-flow changes.
6.  Finish with `task-2/incident-runbook.md` for the operational
    response procedure.
