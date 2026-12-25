# Messaging, queues and event-driven architecture

A queue delays work; an event announces something that happened; a stream keeps ordered records within partitions for consumers to process. Do not add a message broker merely to make a system look distributed. A modular application can use synchronous calls and durable database-backed jobs when those meet the requirements.

## Select the right tool

| Requirement | Evaluate first | Considerations |
| --- | --- | --- |
| Immediate validation and response | HTTP/REST or in-process call | Clear timeout and failure contract; a queue is unnecessary for simple immediate requests. |
| Deferred email, PDF, import, scheduled work | Durable database-backed job worker | Fewer components; ensure locking, retries, scheduling, monitoring and recovery. |
| Portable work queues or flexible routing | RabbitMQ | Exchanges, bindings, queues and acknowledgements; evaluate managed vs self-operated deployment, HA, upgrades, capacity and support. |
| Azure-hosted business commands and durable integration events | Azure Service Bus | Managed broker with queues and topics/subscriptions; compare available tier features, sessions, dead-letter handling, duplicate detection and costs. |
| Basic Azure work queue | Azure Queue Storage | Simple background processing; evaluate visibility timeouts, retries, message limits and operational needs. |
| React to resource or integration events | Azure Event Grid | Event routing and notification; define delivery, deduplication and failure handling. |
| High-volume telemetry or replayable event stream | Azure Event Hubs or Apache Kafka | Partition keys, retention, replay, consumer offsets and processing; not a direct substitute for every task queue. |
| Managed AWS-based queues / pub-sub | SQS / SNS | Assess infrastructure alignment, ordering, visibility, DLQ and quotas. |
| UI status updates | Polling, Server-Sent Events or WebSockets | A broker can serve backend delivery but doesn't itself solve client authorization or real-time UX. |

### RabbitMQ versus Azure Service Bus

| Decision criterion | RabbitMQ | Azure Service Bus |
| --- | --- | --- |
| Good fit | Self-managed or managed portable broker; routing between workloads | Azure-oriented managed durable application messaging |
| Routing | Exchanges, routing keys, bindings, multiple queue types | Queues and topics/subscriptions, subscription filters |
| Reliability | Publisher confirms and consumer acknowledgements; configure queue type and durability | Settlement/lock handling, dead-letter queues, optional duplicate detection and session ordering where supported |
| Operational burden | Self-hosting requires upgrades, health, security, backups/topology, quorum and capacity planning; managed services vary | Azure operates broker infrastructure; customer remains responsible for capacity, tier, security, contracts and application failure behavior |
| Local development | Local container/instance where supported | Use an approved emulator where supported or an isolated development namespace; verify emulator limitations |
| Choose when | Routing, portability or existing RabbitMQ investment justifies it | Azure integration, operational simplicity and supported broker features justify it |

Neither broker provides guaranteed exactly-once business effects. Publisher confirmation is not proof that a consumer committed its work. Duplicate detection is bounded and does not eliminate all duplicate-processing scenarios. Check the chosen version, SDK and tier for feature behavior.

## Design workflow

1. Classify messages: command (do something), event (a fact), telemetry (a measurement).
2. Define ownership, message schema/version, message ID, correlation ID, tenant identity, timestamp and partition/order key where needed. Do not include unnecessary sensitive data.
3. Decide durability, expected message size, throughput, maximum acceptable age, duplicate handling, ordering scope and delivery/replay/recovery needs.
4. Calculate producer and sustainable consumer rates. For example, 300 jobs/minute in and 200/minute out creates a backlog of 100/minute during that interval. After intake returns to 100/minute, a 1,000-job backlog takes about 10 minutes to clear at 200/minute consumption, assuming steady rates and no retries. This is an arithmetic illustration, not a benchmark.
5. Define consumer concurrency/prefetch or equivalent limits, timeouts, bounded retries with backoff/jitter, poison-message handling and dead-letter investigation/replay.
6. Use an outbox where the business write and event intent must commit atomically; use idempotent consumers or an inbox record for duplicate protection. Do not assume local DB + broker publishes form one atomic transaction.
7. Ack/complete only after durable processing; design for failure between commit and acknowledgement. Distinguish retryable errors, permanent invalid messages and explicit compensation.
8. Monitor queue depth, oldest age, publish/consume rates, processing duration, retry/DLQ counts, failures and saturation. Alert on user-impacting latency/age, not just queue size.
9. Test duplicates, delayed deliveries, crashes, broker outages, out-of-order events, poison messages, downstream saturation, authorization and recovery.

## Example: SaaS commerce order and notification

An authorized customer creates an order. The application records the order and a pending event atomically in its authoritative database. A relay publishes the committed event. A fulfillment consumer records an idempotent status update; a separate notification consumer sends a message. Payment reconciliation is based on the provider's authorized records; an email failure must not cancel an otherwise successful order.

```mermaid
flowchart LR
    U["Customer"] --> API["Order API"]
    API --> DB[("Order + outbox transaction")]
    DB --> R["Outbox relay"]
    R --> B["RabbitMQ OR Azure Service Bus"]
    B --> F["Fulfillment consumer"]
    B --> N["Notification consumer"]
    F --> DB
    B -. failed delivery .-> DLQ["Dead-letter handling"]
```

Use queues for one logical consumer group; use separate subscriptions or queues when independent consumers need their own copy. Business invariants remain in owning modules. A simple single-app version can start with durable local jobs; split only when required.

## Decision record

Record the reason to use a broker, alternatives (including no broker), chosen provider and tier, delivery semantics, topology, security, message contract, recovery, load test, cost and revisit triggers. Follow the [ADR template](../../templates/ARCHITECTURE_DECISION.md).

## Further reading

- [RabbitMQ acknowledgements and publisher confirms](https://www.rabbitmq.com/docs/confirms)
- [RabbitMQ quorum queues](https://www.rabbitmq.com/docs/quorum-queues)
- [Azure Service Bus queues and topics](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-queues-topics-subscriptions)
- [Azure Event Grid, Event Hubs and Service Bus comparison](https://learn.microsoft.com/en-us/azure/event-grid/compare-messaging-services)
- [Queue-based load leveling](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling)
