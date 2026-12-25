# Reusable AI prompts

Give the assistant [AI_SYSTEM_DESIGN_MASTER.md](../../AI_SYSTEM_DESIGN_MASTER.md) and the completed [project brief](../../templates/PROJECT_BRIEF_TEMPLATE.md). These prompts assume that context.

## Start a new project

Use the [complete project initialization prompt](PROJECT_INITIALIZATION.md) as your first message. It includes the database-selection ADR, design approval and local-first development workflow.

## Design
> Inspect the relevant repository and brief. Propose the simplest viable design with a workload model, architecture diagram, alternatives, module and data boundaries, contracts, risks, evidence and costs. Label unknowns and request approval for material decisions. Do not implement until the direction is approved.

## Database decision
> Use the [Database Selection Guide](../../architecture/databases/README.md). Compare viable primary databases against actual data, access patterns, tenant isolation, integrity, team skills, costs and recovery goals. Record the chosen store, rejected alternatives, schema, indexes, supporting stores and validation plan in an ADR. Do not add infrastructure without a justified requirement.

## Technology and pattern selection
> Use the [architecture patterns](../../architecture/patterns/README.md), [messaging](../../architecture/messaging/README.md), [AI](../../architecture/ai/README.md) and [cloud](../../architecture/cloud/README.md) guides. Compare no new infrastructure against relevant tools (including RabbitMQ, Azure Service Bus and Microsoft Foundry when applicable). Document use/no-use decisions, ownership, alternatives, cost, validation and failure handling.

## Performance and security design
> Use the [performance](../../architecture/performance/README.md) and [security](../../architecture/security/README.md) guides. Model workload, define service and recovery targets, threat model assets and trust boundaries, and plan meaningful tests. Report assumptions versus observed evidence.

## Build
> Implement one approved local end-to-end slice. Reuse existing capabilities, keep business rules in their owning modules, test correctness and access control, and update the documentation. Report actual test results and blockers.

## Review
> Identify correctness, security, reliability, cost and maintainability risks. Cite concrete code, configuration or test evidence. Prioritize fixes and propose the smallest safe changes.

## Scale
> Use observed workload, latency, errors, saturation and cost. Identify the bottleneck, compare optimization, vertical and horizontal scaling, and propose a validation experiment before spending or adding complexity.

## Release
> Prepare release readiness, cost and recovery plans, migrations, monitoring, test evidence and rollback. Wait for authorized approval before any external deployment or production change.
