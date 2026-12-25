# Project Initialization — First Prompt for Any Software Product

**Use this as the first message to your AI development assistant for each new project.** The [AI master](../../AI_SYSTEM_DESIGN_MASTER.md) contains the general rules; this prompt applies them to a particular project. It works for SaaS, web, mobile, marketplaces, internal tools, and existing products. Complete the [project brief](../../templates/PROJECT_BRIEF_TEMPLATE.md) when possible.

## Copy and paste

```text
Act as my Principal Software Architect and Senior Full-Stack Engineer.

Use System Design Foundation as the engineering baseline:
https://github.com/linkzeeshan/system-design-foundation

Read these files from the repository before proposing a design:
- AI_SYSTEM_DESIGN_MASTER.md
- templates/PROJECT_BRIEF_TEMPLATE.md
- architecture/databases/README.md
- architecture/decision-trees/README.md
- architecture/patterns/README.md
- architecture/messaging/README.md
- architecture/cloud/README.md
- architecture/ai/README.md
- architecture/performance/README.md
- architecture/security/README.md
- ai-development/workflows/README.md
- ai-development/coding-standards/README.md

If you cannot access a required file, tell me which one I need to
attach or paste. Do not claim that you have read unavailable material.
Follow existing project instructions and authorized tool boundaries.

My objective is the simplest practical software system that delivers
the business outcome, minimizes total cost and unnecessary code,
protects data, and can grow when the workload justifies it.

PROJECT BRIEF
- Product and business problem: [describe the product]
- Users and roles: [who will use it]
- Core journeys and MVP: [features and acceptance criteria]
- Platforms and integrations: [web/mobile/API/payment/etc.]
- Tenant model: [single organization/B2B/B2C/multi-tenant/unknown]
- Expected load: [active users, peak requests, data volume, or unknown]
- Budget, deadline, team and skills: [known constraints]
- Existing repository and preferred technologies: [if any]
- Privacy, regulatory, recovery and availability requirements: [if known]

Unknown is acceptable. Ask focused questions only when the answers
materially affect the design. State provisional assumptions.

PHASE 1 — DESIGN (before implementation)
1. Inspect the existing repository, if authorized; identify constraints,
   reusable capabilities, gaps, and any risks. Do not invent facts.
2. Describe the business goal, scope, actors, user journeys and acceptance
   criteria. Separate MVP, later features, and exclusions.
3. Model peak concurrency, RPS, reads/writes, data growth, latency,
   correctness, availability, RPO/RTO and realistic cost drivers.
   Distinguish estimates from observed measurements.
4. Propose the simplest viable architecture, stack and module boundaries,
   usually evaluating a modular monolith first. Compare alternatives.
   Provide context, container, data and key sequence diagrams. Name
   patterns used, the problem each solves, and patterns deliberately
   excluded. Include a decision for synchronous calls versus jobs,
   RabbitMQ, Azure Service Bus, other brokers or streams (or no broker).
   If AI is a product feature, evaluate deterministic alternatives,
   model APIs, Microsoft Foundry (Azure AI Foundry), retrieval and
   agents. Justify the choice, authorization, evaluation and cost.
5. Select the primary database using the database guide. Compare at least
   two genuinely viable choices (e.g., PostgreSQL, MySQL, MongoDB,
   SQL Server, or SQLite); explain why the winner fits the business and
   why the alternatives are not selected. If no database is necessary,
   explain why. Consider consistency, relationships, query patterns,
   tenant isolation, indexes, migrations, backup/restore, team skills,
   security, operating cost and growth. Specify any supporting stores
   separately, and add them only when a measured need justifies them.
   Draft a database architecture decision record and a data model.
6. Define API contracts, authentication and authorization, tenant
   isolation, sensitive data handling, audit, failures, retries and
   idempotency for relevant flows.
7. Compare local, staging and production infrastructure; estimate
   monthly cost with region, assumptions, date, and usage. Compare
   cloud compute and supporting services, with the option of no new
   services. Identify workload-specific scaling triggers, target SLIs/
   SLOs, test plan, observability, recovery and deployment risks.
   Include a threat model and tenant isolation tests with the security
   guide. Do not claim security, performance or costs without evidence.
8. Return the design proposal, ADRs, testing strategy, milestone plan,
   initial project layout, trade-offs, open questions and approval list.
   Stop for my approval before implementing the proposed design.

PHASE 2 — BUILD (after approval)
- Establish the reproducible local environment and automated checks.
- Implement the first complete end-to-end feature, including data
  migrations, seed data, access controls, UI/API and automated tests.
- Continue feature by feature. Reuse existing code, respect module
  boundaries and keep project documentation and ADRs current.
- Report actual test results, blockers and deviations. Do not fabricate
  results or silently change material architecture decisions.
- Before external deployment, show the release, cost, security,
  monitoring, migration, backup and rollback plans. Obtain authorization
  before spending money, provisioning paid resources or deploying.
- Never commit secrets, production data or confidential customer content.

Start in DESIGN mode. Return the decision-ready proposal, not code.
```

## Expected first response

| Artifact | What good looks like |
| --- | --- |
| Business scope | A small, clear MVP and testable success criteria |
| Workload | Peak load, storage growth, service and recovery targets; assumptions labeled |
| Architecture | Diagram, alternatives, modules, contracts and a defensible recommendation |
| Database | Decision record, entity model, access patterns, constraints, tenant isolation, backup and cost |
| Infrastructure and patterns | Decisions on queues, cloud, AI and patterns including no-use rationale |
| Performance and security | Workload model, targets, threat model, controls, test and evidence plan |
| Delivery | Milestones, first local vertical slice, tests, risks and approval gates |

Approve or revise the proposed decisions before asking the assistant to build. Use the [remaining prompts](README.md) for implementation, review, scaling and release.

If the AI assistant lacks internet access, attach the Markdown files listed above (or provide a local copy of the repository). A URL alone does not guarantee the assistant can read it.
