# Decision trees

## Application style
- Do mandatory isolation, ownership or independent scale requirements exist?
  - No: evaluate a simple or modular monolith.
  - Yes: can one application plus replicas or a separate worker solve the problem?
    - Yes: prefer fewer deployables.
    - No: evaluate separate services, their ownership, contracts and operations.

## Data

For a detailed business-to-database comparison and decision record, see the [Database Selection Guide](../databases/README.md).
- Do you have relational records and correctness-critical transactions? Evaluate a relational database.
- Is information naturally document-shaped with access patterns that do not need joins? Compare a document store.
- Are data large files? Evaluate object storage with access policy and metadata.
- Is text search inadequate after database indexes and full-text search? Evaluate a dedicated index with a rebuild plan.
- Are reporting queries harming transactions? Compare query optimization, replica or analytical pipeline.

## Messaging

- Immediate response needed? Evaluate synchronous calls.
- Deferred simple job? Evaluate a durable worker.
- Durable routing/fan-out? Compare RabbitMQ and Azure Service Bus with the no-broker baseline.
- Replayable telemetry stream or reactive notifications? Evaluate Event Hubs/Kafka or Event Grid by requirements.

See [messaging guide](../messaging/README.md).

## AI

- Deterministic rules or conventional search sufficient? Do not add an AI platform.
- Model inference useful? Evaluate simple model API, then RAG or agent workflow only if justified. Consider Microsoft Foundry when Azure alignment and managed AI controls matter.

See [AI guide](../ai/README.md).

## Hosting
Compare managed application platform, VM, container service and serverless against the actual workload, operational skills, availability target, region, budget and limits. Do not choose Kubernetes or multi-region by habit. See [cloud service selection](../cloud/README.md).

## Scaling
Model expected load → test → locate the bottleneck → compare optimization and capacity → test again → record costs and results. A registered account count is not peak RPS. A workload estimate is not a performance guarantee. See [performance](../performance/README.md) and [security](../security/README.md) guides.

Use the [Project Brief](../../templates/PROJECT_BRIEF_TEMPLATE.md) and [ADR](../../templates/ARCHITECTURE_DECISION.md).
