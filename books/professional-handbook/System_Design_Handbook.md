# System Design Handbook
## A practical guide for engineers and AI development assistants

**Edition 1.0 | 25 December 2026 | Technology independent**

Use this handbook before starting any software product: a website, mobile app, business portal, SaaS platform, marketplace, booking system or internal tool. It provides a repeatable method for turning a business idea into working software that is affordable, secure, maintainable and able to grow.

**The central rule:** choose the simplest design that meets the agreed business, security, performance and reliability requirements. Add complexity only when a requirement or measurement justifies it.

### How to use this handbook
- **Learn:** read the simple explanation and diagrams first. Each technical rule answers a real design problem.
- **Design:** copy the Project Brief and Decision Record templates into the new project. Fill in known facts; label estimates and unknowns.
- **Build:** give the Markdown edition to the AI assistant alongside the project brief. Follow the stage gates and local development rules. Verify every claim before presenting it to clients.
- **Review:** revisit requirements, workload measurements and costs as the product grows. This handbook is a baseline, not a promise that one stack fits all projects.

### Contents
| Part | Subject |
|---|---|
| 01–03 | First principles, project flow and discovery |
| 04–06 | Capacity planning, diagrams and architecture selection |
| 07–09 | Code design, data, APIs and integration patterns |
| 10–12 | Reliability, security, infrastructure and economics |
| 13–15 | Development, testing, AI instructions and worked example |
| 16–17 | Client proposal, review templates and study references |
| 18–20 | Visual guide, technology examples and plain-English glossary |

**A note on scale:** one million registered accounts, one million daily users and one million simultaneous users are different workloads. Always design around measured or explicitly assumed traffic, not a headline user count.

<!-- PAGE -->
# 01 First principles

### Think of a supermarket
A customer enters, finds a product, pays and receives it. Shelves organize products, cash registers take payment and stock records track inventory. A software system is similar: each part has a job, information moves between parts, and the customer expects the whole experience to work.

| Principle | Practical rule |
|---|---|
| Simplicity | Prefer fewer moving parts, less custom code and well-supported tools. |
| Clear boundaries | Keep business capabilities separate inside a shared application. |
| Single source of truth | Assign authoritative ownership of each important piece of data. |
| Reuse deliberately | Share stable capabilities, not every line of code or every database. |
| Measure first | Fix the bottleneck shown by metrics or reproducible tests. |
| Design for failure | Assume dependencies can timeout, reject requests or become unavailable. |
| Security by design | Authenticate users and enforce authorization on the server. |
| Economics | Count engineering time, cloud charges, incident risk and maintenance. |

### Centralized does not mean one machine
Centralize policies, identity management, deployment standards and monitoring when useful. Avoid a single irreplaceable server, an unrestricted shared database, or cross-product dependencies that make independent releases impossible. A shared service is justified when reuse exceeds coordination and operational overhead.

### The architecture decision hierarchy
1. Clarify the business need and measurable service targets.
2. Reuse existing safe capabilities or established managed services where appropriate.
3. Start with the simplest architecture that satisfies those targets.
4. Run a targeted experiment if a choice is uncertain.
5. Record why the chosen option wins, what it costs and when to revisit it.

<!-- PAGE -->
# 02 The universal project flow

### Repeat this workflow for every product
```text
BUSINESS IDEA
    ↓
Discover needs and user journeys → agree scope
    ↓
Estimate workload, budget and risks → agree targets
    ↓
Compare architecture options → approve decisions
    ↓
Design data, interfaces, security and failure handling
    ↓
Build a local end-to-end slice → automate tests
    ↓
Validate performance, recovery and monthly cost
    ↓
Deploy safely → monitor → improve using evidence
```

| Stage | Required output before proceeding |
|---|---|
| Discover | Project brief, actors, MVP scope, acceptance criteria, assumptions |
| Size | Traffic model, peak load, data growth, SLO, RPO and RTO |
| Design | Context and container diagrams, data model, stack comparison, ADRs |
| Implement | Working local slice, migrations, instructions, automated tests |
| Validate | Security review, load test, recovery drill and cost estimate |
| Release | Approved release, rollback plan, monitoring and owner |
| Operate | Usage, latency, error, saturation and cost evidence; improvement backlog |

**Gate rule:** if a critical assumption is missing, ask a focused question or propose a clearly labeled provisional assumption. Do not quietly invent requirements. Low-risk implementation details can be resolved using these defaults. High-risk or irreversible choices need human approval.

### Definition of done
A feature is done when its acceptance criteria pass, permissions are tested, errors and retries are handled, and the feature can be deployed, observed and rolled back without relying on undocumented manual steps.

<!-- PAGE -->
# 03 Discover the business

### Project Brief template
Copy this section for a new project. Use one sentence per answer before adding detail. Do not select tools until the problem is clear.

| Question | Project answer |
|---|---|
| What problem are we solving? | [User problem and desired outcome] |
| Who uses the product? | [Customers, staff, admins, partners, tenants] |
| What are the main journeys? | [Discover, select, submit, pay, fulfil, support] |
| What is the first release? | [Must have / later / explicitly excluded] |
| Which platforms? | [Web, mobile, kiosk, API, offline] |
| What data matters? | [Entities, owner, sensitivity, retention, locality] |
| What load is expected? | [DAU/MAU, peak RPS, background work, growth] |
| What service quality? | [Latency, availability, correctness, recovery] |
| What are the constraints? | [Budget, team, deadline, skills, legacy] |
| What external systems? | [Payments, email, partners, identity, devices] |
| What must be approved? | [Security, regulated data, vendor cost, deployment] |

### Turn journeys into acceptance criteria
Example: a user submits a request, receives a unique reference, and can see its status. If they hit Submit twice, they must not create two records. If a notification fails, the saved request remains accessible.

Use one happy path and the important exceptions for each journey. Identify who can start, view, update, cancel or approve the transaction. Draw a state machine for workflows with meaningful stages.

**Output:** signed-off scope, a list of functional requirements and nonfunctional targets. A scope change updates the brief rather than silently expanding the project.

<!-- PAGE -->
# 04 Capacity and service targets

### A traffic model anyone can use
A shop might serve 1,000 customers in a day, but only 15 are waiting at once. Servers handle requests, not a count of accounts. Estimate reads, writes, uploads, messages and expensive jobs separately.

- Average RPS = active users per day × requests per user per day ÷ 86,400.
- Peak RPS = average RPS × estimated peak multiplier. Use actual hourly data when available; campaigns may have much sharper peaks.
- In-flight requests ≈ arrivals per second × mean response time in seconds, under stable conditions. It is not the number of logged-in users.
- Storage growth = new records/day × average bytes/record × retention days, then add indexes, replication, backup and object storage separately.

| Daily active users | Average RPS | Illustrative peak RPS |
|---:|---:|---:|
| 1,000 | 0.35 | 2.8 |
| 10,000 | 3.47 | 27.8 |
| 100,000 | 34.7 | 278 |
| 1,000,000 | 347.2 | 2,778 |

Example assumptions: 30 API requests per daily user and an 8× peak factor. These are scenarios, not measurements or sizing guarantees. A video or AI-heavy request can cost far more than a simple catalog read. Test with realistic data, query mix and burst behavior.

### Set service targets before buying infrastructure
| Metric | Example target to agree with client |
|---|---|
| Latency | p95 reference API ≤ 300 ms at agreed peak; measure end-user time too. |
| Availability SLO | 99.9% eligible successful requests per 30-day window; 0.1% error budget. |
| RPO | Maximum acceptable data loss, e.g. 15 minutes. |
| RTO | Maximum acceptable recovery time, e.g. 60 minutes. |
| Correctness | No duplicate accepted payments or cross-tenant exposure. |

All targets above are illustrative. Set thresholds per journey and confirm whether provider dependencies count toward the target. Higher guarantees usually cost more; never promise zero downtime.

<!-- PAGE -->
# 05 Architecture diagrams

Draw the big picture first, then zoom in. The C4 approach uses context, container, component and code views; use only the levels that help someone make a decision.

### System context
```text
Customers / Staff / Partners
             ↓ use
        PRODUCT SYSTEM ┬↔ Identity provider
                       └↔ Payment / email provider
```

Show people, system responsibilities, external dependencies and trust boundaries. A context diagram explains the system without choosing a programming language.

### Container view of a common starting architecture
```text
Web / Mobile / Kiosk
          ↓ HTTPS
     Edge / routing
          ↓
  Application API (modular)
     ↙           ↘
Relational DB   Object storage
      ↓ outbox  (files)
     Relay → Queue → Worker → External provider
```

The queue and worker are optional when background tasks require them. The database is authoritative for business records; files belong in object storage. A CDN can serve static assets. Deploy the API statelessly if horizontal scaling is required. Add a load balancer when multiple replicas exist, not automatically on every project.

### Other drawings to create only as needed
- **Module map:** boundaries and directions of dependencies; label who owns each data entity.
- **Sequence diagram:** step-by-step interactions for checkout, booking, onboarding or other critical flow. Include timeouts and errors.
- **Entity relationship diagram:** entities, keys, relationships, constraints and tenant scope.
- **Deployment view:** local, test and production environments, networks, instances, databases, backups and secrets.

<!-- PAGE -->
# 06 Choose the architectural style

A single building can have well-organized rooms. A modular monolith is one deployable application with clear internal rooms. Microservices move rooms into separate buildings, bringing separate releases but requiring reliable communication between them.

| Style | Choose when | Avoid or reconsider when |
|---|---|---|
| Simple monolith | Small scope; one team; basic CRUD | Business rules are becoming entangled. |
| Modular monolith | Multiple domains; small team; shared transactional needs | Independent releases or isolation are mandatory. |
| Web queue worker | Slow, delayed or bursty jobs must not block requests | Immediate synchronous answer is essential; overhead outweighs value. |
| Serverless | Irregular demand, event-driven jobs, little operations capacity | Long jobs, cold-start goals or sustained cost make it unsuitable. |
| Microservices | Proven need for independent deployment, scaling or isolation | One small team cannot operate many services; boundaries keep changing. |
| Event-driven services | Multiple independent consumers need asynchronous reactions | Strong immediate consistency or simple CRUD is the main need. |

### Decision tree
```text
Does a mandatory isolation or independent-scale need exist?
  No  → Start simple; modularize real business boundaries.
  Yes → Can one app plus separate worker / replicas solve it?
        Yes → Keep coarse-grained deployables.
        No  → Evaluate service split; record costs and failure modes.
```

For language/framework selection, shortlist two or three mature options. Score team proficiency, libraries, security support, latency/throughput, hosting cost, ecosystem and testability. A familiar stack is often cheaper to maintain, but do not ignore a requirement it cannot meet. Prefer one primary runtime unless interoperability or specialization genuinely requires another.

Frontend: choose a responsive web app for broad reach; cross-platform mobile for shared UI plus device features; native when platform-specific capabilities or experience justify it. Share API contracts and validation rules, not necessarily UI code.

<!-- PAGE -->
# 07 Code structure and software design

### Modules are named by business capability
A reusable starting layout is organized around real features, not a mandatory set of dozens of layers. For example: Accounts, Catalog, Transactions, Notifications and Reporting. Each feature owns its use cases, rules and tests; other features call a documented interface. Avoid reaching into another module's private tables or internals.

| Pattern or technique | Use it for | Cost or caution |
|---|---|---|
| Layered architecture | Simple separation of UI, application, data access | Cross-layer changes can become scattered. |
| Vertical slices | Keep one use case and its tests near each other | Guard against duplicating rules. |
| Ports and adapters | Isolate business rules from external SDKs and databases | Interfaces everywhere create ceremony. |
| Domain-driven design | Complex business vocabulary, rules and boundaries | Basic CRUD rarely needs aggregates or rich domain objects. |
| Dependency inversion | Replace volatile external implementations in tests | Avoid pointless abstractions around stable code. |
| Strategy | Multiple interchangeable business rules | A simple conditional may be enough for two stable cases. |
| Factory | Complex or variable object construction | Do not wrap every constructor. |
| Adapter | Translate external contracts into an internal contract | Do not leak provider details through domain types. |
| Repository | Encapsulate persistence when it genuinely improves boundaries | Do not hide useful ORM features or duplicate an ORM mechanically. |

### Maintainability rules
Keep public interfaces small and useful. Prefer meaningful names, short readable functions, explicit dependencies, typed or validated contracts, consistent errors and automated tests. Remove duplication of business rules; do not create a generic framework from two superficially similar features.

### Sharing across products
Extract proven, independently useful modules only after the use cases are stable. Version reusable packages, document breaking changes, and give each product its own configuration and data ownership. Share identity or observability platforms when appropriate; avoid a universal shared database or a core library that forces every product to release together.

<!-- PAGE -->
# 08 Data and search decisions

### Think of a library
The main catalog is the source of truth. A fast index helps you find books, while a short list of popular books avoids repeated lookups. If the list is outdated, the main catalog still decides what exists.

| Storage type | Typical use | Trade-off |
|---|---|---|
| Relational database | Orders, billing, bookings, inventory, relationships | Joins and transactions are powerful; schema changes need care. |
| Document database | Variable document-shaped records and access paths | Cross-document joins or invariants may be difficult. |
| Key value store | Sessions, keyed counters, ephemeral cache | Usually poor for complex querying. |
| Search index | Relevance, filters, text queries, autocomplete | Duplicate and potentially stale data; reindex plan needed. |
| Object storage | Images, video, exports, attachments | Metadata and access policy live elsewhere. |
| Analytical store | Heavy reporting and historical analytics | Adds pipelines, latency and operational cost. |

Start with a relational database for ordinary transactional applications. Model keys, constraints, ownership, transaction boundaries and indexes for known queries. NoSQL is a choice for a demonstrated access pattern, not a shortcut to scalability. Test query plans for slow paths; use database search first when it meets relevance and latency needs.

### Scaling data safely
1. Measure queries, eliminate N+1 reads and add appropriate indexes.
2. Improve query shape and connection pooling; scale compute/storage if appropriate.
3. Cache bounded, frequently read data when repeated reads justify it.
4. Add read replicas only when read pressure warrants them; plan for replica lag.
5. Partition or shard only after proving a single database cannot meet requirements and defining a good partition key, migration and routing strategy.

**Consistency:** keep authoritative financial or inventory invariants transactional. Search, analytics and notifications may be eventually consistent if the experience allows it. Treat cache entries and search indexes as rebuildable, not as the only copy of important data.

<!-- PAGE -->
# 09 APIs and integration patterns

### Use a clear contract
Start with HTTP JSON APIs for typical CRUD. Specify resource naming, request/response schema, auth, validation, status/error format, pagination, timeouts, versioning and limits. Consider GraphQL for proven client-driven query complexity and gRPC for tightly controlled performance-sensitive service communication. Use contract tests for external consumers; do not break existing clients silently.

| Pattern | Use when | Main caution |
|---|---|---|
| Cache-aside | Repeated reads are slow or expensive | Invalidation, TTL, stampedes, tenant-safe keys. |
| Queue load leveling | Incoming jobs burst faster than workers | Backlog must drain; durable queue and limits. |
| Competing consumers | Independent jobs require parallel processing | Duplicate delivery, ordering and concurrency. |
| Publish-subscribe | One event needs multiple independent reactions | Event schema/version, replay and ownership. |
| Transactional outbox | Saving data and publishing an event must not split | Relay can duplicate; consumer must be idempotent. |
| Idempotency | Retries must not repeat a side effect | Store unique scope/key plus durable outcome. |
| Saga / compensation | Multi-step distributed business process | Compensation is not a database rollback. |
| CQRS | Read and write shapes differ enough to justify separation | Added consistency and synchronization burden. |
| API gateway / BFF | Multiple backends or client-specific aggregation | Can become a bottleneck or business-logic dumping ground. |

### A safe transaction workflow
```text
Client → API: submit with unique request key
API → Database: save state and outbox together
Worker ← Queue / outbox: process with deduplication
Worker → Provider: use provider idempotency if supported
Provider → API: verified webhook or status lookup
API → Database: update allowed state; notify user
```

Use at-least-once delivery as a design assumption unless the actual broker semantics prove otherwise. Deduplicate, use valid state transitions and reconcile uncertain external outcomes. Never assume retries make every operation safe or that all events arrive in order.

<!-- PAGE -->
# 10 Reliability and observability

### Plan what happens when something breaks
A call can fail because of a network interruption, slow dependency, exhausted resources or invalid request. A resilient system limits the blast radius and tells users what happened instead of losing their work.

| Pattern | When to apply | Rule |
|---|---|---|
| Timeout | All remote calls | Bound wait times; propagate cancellation. |
| Retry with jitter | Transient, safe failures | Bounded attempts; backoff; never retry everything. |
| Circuit breaker | Dependency repeatedly fails | Stop pressure temporarily; recover carefully. |
| Bulkhead | Shared resources can cause cascading failure | Isolate pools or workloads; reserve capacity. |
| Rate limit / backpressure | Spikes or abusive traffic | Reject or delay gracefully; protect essential work. |
| Health check / load balancing | Multiple API replicas | Remove unhealthy replicas; avoid restart loops. |
| Graceful degradation | Noncritical dependency unavailable | Keep core flow where safe; show stale/unavailable status. |
| Dead-letter queue | Repeatedly unprocessable messages | Alert, investigate, repair and replay safely. |

### Track what a user experiences
Google SRE emphasizes latency, traffic, errors and saturation. Add business metrics: accepted requests, processing age, successful transactions, tenant usage and cost. Centralize structured logs, metrics and traces with correlation IDs. Avoid secrets and sensitive payloads in logs. Define alert thresholds from SLOs or dangerous conditions and assign an owner and action.

### Recover with evidence
Define backup schedules and retention based on RPO. Test restoration into a safe environment, measure RTO, and document dependency outage, database recovery and rollback steps. Run failure simulations in test environments. Record incident timelines, causes and remediation without blame. An untested backup is not a demonstrated recovery capability.

<!-- PAGE -->
# 11 Security and multi tenant design

### Identity is not authorization
Identity answers who someone is. Authorization answers which records and actions they may access. Validate both on the backend for every protected operation, including files, search, exports and background workers. Do not trust a tenant ID or role supplied by a browser without server-side verification.

| Control | Baseline expectation |
|---|---|
| Identity | Established identity provider where suitable; MFA for privileged users. |
| Authorization | Least privilege; deny by default; validate resource ownership. |
| Input and API | Server validation, safe parameterized database calls, abuse limits. |
| Secrets | Environment-specific secret store; no keys in source or logs. |
| Data | TLS, encryption at rest where applicable, retention and deletion rules. |
| Supply chain | Locked dependencies, vulnerability scanning, patch process. |
| Audit | Trace sensitive actions, permission changes and administrative access. |
| Verification | Threat model; select OWASP ASVS controls and test them. |

### Tenancy options and costs
- **Shared database:** tenant identifier on scoped tables, tenant-aware unique constraints and queries, server authorization; database row-level policies where suitable. Cheapest shared model in many workloads, but leakage and noisy neighbors must be addressed.
- **Separate schema/database per tenant:** stronger operational separation, more migration and provisioning work; isolation depends on actual permissions.
- **Dedicated deployment:** useful for strict isolation, residency or enterprise contracts, usually higher operations cost.

Test cross-tenant read, write, cache, search and export attempts. Apply tenant quotas, measure per-tenant resource usage and provide a controlled backup/restore plan. Keep shared reference data explicitly distinct from tenant-owned commercial data.

Privacy, payments and industry-specific retention or residency requirements depend on the jurisdiction and product. Identify them with qualified stakeholders; use a hosted/tokenized payment flow where appropriate rather than collecting sensitive payment credentials unnecessarily.

<!-- PAGE -->
# 12 Infrastructure and cost engineering

### Start with a modest deployment
For an ordinary small-team web or mobile backend, evaluate a managed application platform, managed relational database, object storage and hosted identity/payment providers. A VM can be economical for a steady workload if the team accepts patching, backups and operational responsibility. Containers help reproducible deployment; orchestration is justified by workload and team needs, not fashion.

| Decision | Compare |
|---|---|
| Compute | PaaS vs VM vs serverless vs managed containers; load profile, ops burden and commitments |
| Database | Managed vs self-hosted; availability, backups, restore, connection limits, price |
| Network | Region, latency, ingress/egress, CDN, private networking where required |
| Deployment | Single region vs multi-zone vs multi-region based on SLO and recovery needs |
| Delivery | Managed queue, search or cache only if the requirement warrants it |

### Cost worksheet for each demand scenario
| Cost driver | Quantity × unit price per period |
|---|---|
| Compute | Replica-hours, memory/CPU-hours or function usage |
| Database | Instance/compute, storage, IOPS, backup, replication |
| Network / media | Requests, storage and outbound GB |
| Integrations | Transactions, email/SMS, search, AI usage, subscriptions |
| Operations | Engineering hours, support, monitoring, incident response |

Monthly total = fixed platform costs + usage-based charges + operational labor + contingency. Use a provider calculator for the actual selected region, retention, usage and currency. Estimate current, expected and peak/growth scenarios. Include costs of migration and downtime risk. Cost per successful transaction = total cost divided by successful transactions in the same time period.

Configure budgets, billing alerts and spending guardrails. Review cost alongside latency, error rates and growth. Scale a bottleneck, not every component. Do not use unverified price estimates or guarantee a universal cost per million users.

<!-- PAGE -->
# 13 Local development and production readiness

### Build a small working path first
A minimal vertical slice runs from UI through API to persistent storage and back, with authentication, validation and one automated test. It proves important integration assumptions before implementing dozens of screens.

```text
repo/
  README.md          setup and run instructions
  AGENTS.md          project and engineering rules for AI
  docs/              brief, ADRs, diagrams, contracts, runbooks
  app/               feature modules or application source
  tests/             unit, integration, end-to-end and load tests
  infra/             reproducible environment definitions
  .env.example       placeholders only; no real secrets
```

Adapt names to the chosen framework instead of forcing identical folders. Use local dependencies or service emulators; make setup and database seed/migration repeatable. Preserve team tooling and the existing repo if one already exists. Keep development, test and production data/settings separate.

| Verification | Minimum evidence |
|---|---|
| Unit and integration | Business rules, real persistence and API contracts. |
| End to end | Important user journeys, auth and error states. |
| Security | Tenant isolation, access control, scanning, abuse cases. |
| Performance | Representative load, burst, soak and saturation; p50/p95/p99, throughput and errors. |
| Recovery | Backup restore, dependency outage, retry and duplicate tests. |
| Release | CI checks, migrations, staging smoke test, rollback/roll-forward plan. |

Measure a baseline and increase load until a target fails. Document the environment, dataset, request mix, test length, throughput, latency, error rates and bottleneck. Results from a laptop do not establish production capacity. Repeat on a representative environment under an approved test budget.

Use CI/CD, code review, versioned migrations and infrastructure as code when beneficial. Avoid destructive production operations without approval and a verified recovery plan. Keep a release owner, dashboard and runbook available before going live.

<!-- PAGE -->
# 14 Instructions for AI coding assistants

### Copy this operating agreement into AGENTS.md
You are working as a software engineer and system design assistant. Use the System Design Handbook and Project Brief as your design baseline. Read the existing repository instructions and inspect the current implementation before changing anything. Preserve existing behavior unless the project explicitly requires a change.

**Phase A — discover and propose.** Summarize the business problem, actors, key journeys, scope, traffic assumptions, nonfunctional requirements, budget and unknowns. Compare reasonable architecture and stack choices. Present recommended design, data model, API contracts, security boundaries, failure paths, workload model and indicative costs. Record important decisions as ADRs. Do not invent client facts, pricing, performance or permissions.

**Phase B — implement locally.** After design direction is agreed, create an incremental plan. Build one working vertical slice; run builds, tests and migrations in the local environment. Use established dependencies and least complexity. Add optional services only with concrete justification. Write tests for permissions, invariants, failure handling and duplicate requests. Keep secrets out of code; use placeholders and local test data.

**Phase C — verify and prepare.** Run applicable tests and document actual results, including failures, assumptions, untested areas and limitations. Propose load tests, security checks, estimated costs and a deployment plan. Maintain README, contracts, diagrams, ADRs and runbooks as the design changes. State when a claim is modeled rather than tested.

**Approval boundaries.** Ask before material changes to architecture, budget, data retention, security model, public exposure, production infrastructure, data migrations or irreversible actions. Never deploy externally, buy services, expose secrets, send customer data or alter production merely because the handbook recommends a technique. Honor the tool and environment's permissions and safety controls. Explain a blocker instead of claiming success.

### AI project handoff request
“Use our handbook and the project brief. First return a proposed system design and decision log with the simplest viable options compared. Once approved, implement one local vertical slice, verify it, update the documentation, and continue feature by feature. Show evidence; do not promise untested capacity.”

<!-- PAGE -->
# 15 Worked example of a reusable platform

### A digital service platform
An organization lets customers browse offerings and submit paid requests; staff fulfil them; partner businesses manage their own offerings. This pattern can represent commerce, bookings, training, repair services, marketplace orders or internal approvals. Do not assume that every future product needs payments or tenancy.

```text
Browse → Select → Submit → Confirm → Fulfil → Review
                       ↘ retry / cancel / investigate
```

### Proposed MVP design
- One modular API with Identity, Catalog, Transactions, Fulfilment and Reporting. Web/mobile clients share API contracts. Use server-side price and permissions checks; tenant-owned records remain scoped.
- One relational database with Accounts, Tenants, Offerings, Transactions, TransactionItems, StatusHistory and Outbox. Set unique request keys and domain invariants; use transactions for consistency.
- Use object storage for images/files if needed. Try indexed database search against a representative 25,000-item catalog before adding a separate search engine.
- A worker processes slow confirmations and notifications when useful. A verified payment callback updates the transaction once; the staff dashboard can reconnect and query saved pending work. Analytics never blocks checkout.

| Growth signal | Next decision |
|---|---|
| Search p95 outside target | Check query/index; evaluate text/relevance engine. |
| API CPU saturated under load | Profile; optimize; add stateless replicas if useful. |
| Queue age rises | Compare worker throughput to job arrival; scale/limit jobs. |
| Database contention | Optimize schema, locks, queries; evaluate scale/replicas. |
| One tenant dominates | Apply quotas; evaluate isolated resources or deployment stamp. |
| Failure affects critical journey | Isolate the dependency; test fallback and recovery. |

The same workflow can be adapted to a perfume institute with multiple portals, a QR code, a counter dashboard and seller tenants. The architecture remains a proposal until business rules, hardware interaction, payment contracts and measured traffic are known.

<!-- PAGE -->
# 16 Client proposal and design review

### Client facing proposal template
**Goal and scope:** [Business outcome, first release, exclusions, users].

**Proposed architecture:** [Diagram and simple description]; explain why this meets the required workload and budget, why alternatives were rejected, and which components are deferred.

**Cost and growth:** [Monthly estimate with region, pricing date and assumptions]; show low, expected and peak/growth scenarios plus operations and development effort. Define triggers for adding capacity. Treat quotes as estimates subject to usage and provider terms.

**Reliability and security:** [Agreed SLO, latency, privacy, recovery, data correctness, ownership]. Present test acceptance criteria instead of a promise of no outages.

**Delivery and evidence:** [Milestones, risks, dependencies, tests, load report, incident/rollback plan and ongoing support]. Obtain sign-off on scope, trade-offs and approvals.

### Architecture Decision Record template
| Field | Entry |
|---|---|
| ID / date / status | ADR-001 / [date] / proposed, accepted, superseded |
| Context | [Problem, constraints, assumptions and targets] |
| Alternatives | [At least feasible options and consequences] |
| Decision | [Chosen option and why] |
| Consequences | [Benefits, drawbacks, risk and cost] |
| Validation | [Experiment, tests, evidence, owner] |
| Revisit trigger | [Metric, changed requirement, time-based review] |

### Final design review checklist
- [ ] Scope, user journeys, acceptance criteria and SLO agreed.
- [ ] Capacity, cost and workload assumptions recorded and reviewed.
- [ ] Diagrams, domain boundaries, contracts and data ownership clear.
- [ ] Threat model, tenant controls, retries and recovery paths verified.
- [ ] Local reproduction, automated tests, load-test evidence and cost estimate available.
- [ ] Release/rollback, alerts, runbooks and operational ownership defined.

<!-- PAGE -->
# 17 Reference and learning guide

Use the following sources to understand the reasoning behind the rules and look up patterns in more depth. Read the relevant section when making a decision rather than memorizing a catalog of technologies.

| Topic | Study source |
|---|---|
| Manage complexity | John Ousterhout — A Philosophy of Software Design. https://web.stanford.edu/~ouster/cgi-bin/book.php |
| Architecture evolution | Martin Fowler — Monolith First. https://martinfowler.com/bliki/MonolithFirst.html |
| Data systems and trade-offs | Martin Kleppmann and Chris Riccomini — Designing Data-Intensive Applications. https://dataintensive.net/ |
| Diagram notation | Simon Brown — C4 model. https://c4model.com/ |
| Architecture patterns | Microsoft Azure Architecture Center — Cloud Design Patterns. https://learn.microsoft.com/en-us/azure/architecture/patterns/ |
| Cloud quality and cost | Azure Well-Architected Framework. https://learn.microsoft.com/en-us/azure/well-architected/ |
| Cost principles | AWS Well-Architected Framework. https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-design-principles.html |
| Reliability and SLOs | Google SRE Book. https://sre.google/sre-book/ |
| Security verification | OWASP ASVS. https://asvs.owasp.org/ |
| Observability | OpenTelemetry. https://opentelemetry.io/docs/what-is-opentelemetry/ |
| Multi-tenant trade-offs | Azure multitenant guidance. https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview |

### Practice as an architect
Design three different products using this same handbook: a transaction-heavy platform, a read-heavy searchable catalog and a real-time or asynchronous workflow. Compare alternatives and run experiments. Keep the diagrams, decision records, capacity model and genuine test results as evidence of your engineering decisions. A strong portfolio demonstrates reasoning, not just a list of patterns.

<!-- PAGE -->
# 18 Building blocks explained visually

### Load balancer
Think of a person directing customers to open checkout counters. A load balancer routes incoming requests to healthy application servers. Adding servers can increase capacity, but a shared database, network or other dependency can still be the bottleneck.
```text
                 ┌→ App server 1 ─┐
Users → Balancer ┤                ├→ Database
                 └→ App server 2 ─┘
```

### Cache
Imagine keeping the most-used books on a desk rather than walking to the shelves each time. Check a short-lived copy first; fetch the original when the copy is missing. Define when copies expire or are invalidated.
```text
Request → Cache lookup ┬→ Hit: return the copy
                       └→ Miss: database → update cache → reply
```

### Queue and worker
A restaurant takes orders quickly, then the kitchen prepares them. A durable queue gives workers a backlog to process. The customer receives an acknowledgement and can check progress. If new work arrives faster than it finishes for too long, the queue grows.
```text
Submit request → Save request → Queue → Worker → Complete
                          Customer checks status ↗
```

### Scaling up versus scaling out
Scaling up is like buying a bigger delivery van. Scaling out is like adding more vans and dividing the deliveries. Scale up may be operationally simpler; scale out can improve capacity and redundancy when work can be divided.
```text
Scale up:   [Small server] → [Larger server]
Scale out:  [Server] → [Server] + [Server] + [Server]
```

**When to add a component:** describe the problem, estimate its cost, test the smallest solution and compare with a baseline. Do not copy the entire diagram into every project without evidence.

<!-- PAGE -->
# 19 Technology selection examples

The examples here are not a fixed stack. Choose versions and service plans after checking official documentation, licensing, support, local developer experience and workload benchmarks.

| Need | Options to evaluate | Selection rule |
|---|---|---|
| General business backend | ASP.NET Core, Spring Boot, Node.js with TypeScript | Prefer team skill, maturity, testability and useful libraries. |
| Data science or ML integration | Python service or library | Use where domain libraries matter; keep transactional core simple. |
| Network-intensive service | Go, .NET, Java, Node.js | Benchmark the actual protocol, concurrency and memory use. |
| Web UI | React, Angular, Vue, server-rendered framework | Choose by UI complexity, team skill, accessibility and delivery cost. |
| Mobile UI | Flutter, React Native, native Swift/Kotlin, PWA | Compare offline/device needs, UX and platform costs. |
| Transaction store | PostgreSQL, SQL Server, MySQL | Compare schema needs, operations, licensing, migrations and hosting. |
| Indexed search | Database full-text search, OpenSearch/Elasticsearch, managed search | Start with built-in search if query quality and speed suffice. |
| Cache or messaging | Redis for caching; RabbitMQ or managed durable broker for messages | Verify delivery, durability, expiry, operations and limits. |
| Hosting | Azure/AWS/GCP managed platform, VM or container service | Compare actual pricing, reliability, regions, support and team effort. |

### The stack decision scorecard
Give each candidate a 1–5 score, with 5 meaning best fit. Agree weights before scoring using business priorities. An example weighting is: correctness/security 25%, team productivity 25%, total cost 20%, operations 15%, performance 10%, portability 5%. These weights are illustrative; a mandatory security, regulatory or performance requirement is an exclusion rule, not something a high average score can override.

Document the winning choice, alternatives and evidence in an ADR. Revisit the choice if requirements, support lifecycle or measurements change.

<!-- PAGE -->
# 20 Plain English glossary

| Term | Meaning in everyday language |
|---|---|
| Architecture | The plan of what parts a software system has and how they work together. |
| Frontend / backend | What the user sees / the server-side rules and processing. |
| API | An agreed way for one program to ask another for information or action. |
| Database / transaction | Organized records / a set of changes that should succeed together or fail together. |
| CRUD | Create, read, update and delete records. |
| SQL / NoSQL | Relational query language / a broad family of other data models. |
| Latency / throughput | Time for a request / how many requests finish per unit time. |
| RPS / DAU / MAU | Requests per second / daily active users / monthly active users. |
| p95 / p99 | The response time at or below which 95% / 99% of measured requests finish. |
| SLO / SLA | Measurable service objective / service-level agreement with a customer. |
| RPO / RTO | Maximum tolerable data loss measured in time / target time to recover. |
| Scalability | Ability to handle more work by using resources effectively. |
| Stateless / replica | No required local per-user state / an extra copy of a running service. |
| CDN | Network of nearby servers that delivers cacheable content. |
| Tenant | An organization or group whose information and permissions are separated. |
| Idempotency | Repeating the same intended operation does not repeat its side effect. |
| CQRS | Separate command and query models when write/read needs differ. |
| TTL / BFF | Time to live for cached data / backend for frontend. |
| MFA / TLS | Extra proof of identity / encrypted network connection protocol. |
| PaaS / VM | Managed application platform / virtual computer you operate. |
| CI/CD / IaC | Automated integration and delivery / infrastructure described as code. |
| MVP / ADR | Smallest useful first product / written record of a design decision. |

Use the glossary while reading. Learn the principle first, then the terminology. For any unfamiliar pattern, identify the problem it solves, the new complexity it creates, and the test that would justify its use.
