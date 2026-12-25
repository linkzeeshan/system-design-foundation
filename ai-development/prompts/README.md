# Reusable AI prompts

Give the assistant [AI_SYSTEM_DESIGN_MASTER.md](../../AI_SYSTEM_DESIGN_MASTER.md) and the completed [project brief](../../templates/PROJECT_BRIEF_TEMPLATE.md). These prompts assume that context.

## Design
> Inspect the relevant repository and brief. Propose the simplest viable design with a workload model, architecture diagram, alternatives, module and data boundaries, contracts, risks, evidence and costs. Label unknowns and request approval for material decisions. Do not implement until the direction is approved.

## Build
> Implement one approved local end-to-end slice. Reuse existing capabilities, keep business rules in their owning modules, test correctness and access control, and update the documentation. Report actual test results and blockers.

## Review
> Identify correctness, security, reliability, cost and maintainability risks. Cite concrete code, configuration or test evidence. Prioritize fixes and propose the smallest safe changes.

## Scale
> Use observed workload, latency, errors, saturation and cost. Identify the bottleneck, compare optimization, vertical and horizontal scaling, and propose a validation experiment before spending or adding complexity.

## Release
> Prepare release readiness, cost and recovery plans, migrations, monitoring, test evidence and rollback. Wait for authorized approval before any external deployment or production change.
