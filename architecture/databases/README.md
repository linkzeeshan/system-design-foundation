# Database Selection Guide

**Start with the business, not the database brand.** Use one dependable primary store when possible. Add another data store only if its specialized behavior is necessary and justifies the additional operational cost and consistency risks.

This guide helps an architect or AI assistant choose storage for SaaS, marketplaces, e-commerce, learning platforms, mobile applications, IoT, internal tools and other products.

## 1. The short rule

For a typical multi-tenant SaaS with users, subscriptions, permissions, transactions, relationships and reporting, evaluate **PostgreSQL first**, alongside a familiar relational alternative such as MySQL or SQL Server. PostgreSQL is a practical starting candidate, not a universal winner. Choose with evidence, operational skills and requirements.

## 2. Business-to-database map

| Product or requirement | Candidates to evaluate | Why / trade-off |
| --- | --- | --- |
| SaaS CRM, ERP, subscriptions, HR, booking, LMS | PostgreSQL, MySQL, SQL Server | Relationships, integrity constraints, transactions and structured queries; compare team skills and hosting. |
| E-commerce, orders, inventory, billing | PostgreSQL, MySQL, SQL Server | Transactional updates, unique identifiers, audit and reporting. Payments still need reconciliation and idempotency. |
| Existing .NET enterprise system | SQL Server, PostgreSQL | Existing integrations, expertise, licensing and migration cost may outweigh new features. .NET is not tied to SQL Server. |
| Existing MySQL application, CMS or established MySQL operations | MySQL (InnoDB) | Familiar relational ecosystem and lower migration/operational friction; verify capabilities against needs. |
| Content management, product catalogs with diverse attributes | PostgreSQL JSONB, MySQL JSON, MongoDB | Flexible document-like fields. MongoDB can fit naturally self-contained aggregates; retain controlled schema and validation. |
| Offline-first or embedded local app | SQLite | In-process local persistence and simple setup; synchronization and multi-device conflict handling require a separate design. |
| Concurrent shared multi-user web application | PostgreSQL, MySQL, SQL Server | Client/server deployment with managed transactions and concurrent access. Test limits, workload and connection pools. |
| Session/TTL cache, rate limiting | Redis or a compatible managed key-value store | Fast ephemeral access. Define expirations, eviction and failure behavior; don't treat a cache as authoritative by default. |
| Full-text, typo tolerance, ranking, facets | Primary database search first; Elasticsearch/OpenSearch if justified | Search service introduces index synchronization, security, freshness and rebuild work. |
| Images, videos and documents | Object storage + metadata in primary DB | Store large binary files economically with access policies, object lifecycle and backup strategy. |
| Analytics and BI | Primary DB for modest queries; replica or analytical warehouse/ClickHouse if necessary | Isolate heavy analytical scans when transactional latency is affected; pipelines add freshness and operational concerns. |
| Telemetry, monitoring, IoT | PostgreSQL for suitable workloads; TimescaleDB or dedicated time-series store if warranted | Time-range scans, ingestion, retention and aggregation; model write rates and cardinality. |
| Relationship traversal, fraud or knowledge graph | Relational joins first; graph DB such as Neo4j if traversal dominates | Optimize for complex traversals only when the query patterns justify a graph model. |
| Embedding similarity or semantic search | PostgreSQL with pgvector or dedicated vector store if necessary | Benchmark relevance, retrieval latency, indexing and resource usage; keep business records in the authoritative store. |
| Serverless document/event workloads | DynamoDB, Cosmos DB, or a managed relational/document DB | Compare access patterns, partition strategy, regional constraints, throughput pricing and consistency guarantees. |
| Global high-availability transactions | Regional relational baseline, distributed SQL only if required | Cross-region consistency and latency introduce real complexity and cost. Define precise recovery requirements first. |

These are candidate sets, not claims about relative speed or price. Verify provider-specific features, licensing, supported versions and regional availability when making a decision.

## 3. PostgreSQL vs MySQL vs MongoDB

| Criterion | PostgreSQL | MySQL (InnoDB) | MongoDB |
| --- | --- | --- | --- |
| Primary model | Relational tables | Relational tables | BSON documents |
| Natural fit | Related records, constraints, complex queries, mixed structured/JSON fields | Established relational applications, familiar teams, traditional web workloads | Aggregates commonly read/written together; varied document attributes |
| Integrity | Relational constraints, transactions | Relational constraints and transactions with InnoDB | Document validation, unique indexes, atomic document updates; multi-document transactions exist |
| Flexible fields | JSON/JSONB; JSONB indexing options | Native JSON; evaluate appropriate JSON indexes/generated columns | Documents with flexible shapes; schema validation is available |
| Relationships | Foreign keys and joins | Foreign keys and joins | Embedding or references; design around access patterns and consistency |
| Main design caution | Index and query tuning, connection management, vacuum/storage maintenance | Index/query tuning, connection management, storage engine and version differences | Document growth, duplication, consistency across documents, indexing and access-pattern-driven modeling |
| Select when | The relational/document-hybrid approach meets business needs with manageable complexity | Existing MySQL skills or platform give a better total cost and the needed features are supported | Document-shaped data and access patterns provide a demonstrated benefit |

MongoDB is not automatically faster or more scalable than SQL. PostgreSQL JSONB and MySQL JSON may avoid a second database when only some attributes are flexible. Conversely, using JSON for everything can undermine the integrity and predictable queries that relational data needs. Benchmark the actual design with representative data.

## 4. Decision tree

```mermaid
flowchart TD
    A["What does the business need to store?"] --> B{"Related records and integrity-critical transactions?"}
    B -- Yes --> C["Evaluate PostgreSQL, MySQL, SQL Server"]
    B -- No --> D{"Mostly local / embedded / offline?"}
    D -- Yes --> E["Evaluate SQLite"]
    D -- No --> F{"Self-contained document aggregates?"}
    F -- Yes --> G["Compare MongoDB with relational JSON"]
    F -- No --> H["Evaluate relational or workload-specific store"]
    C --> I["Model queries, data growth, security and costs"]
    E --> I
    G --> I
    H --> I
    I --> J{"One primary store meets requirements?"}
    J -- Yes --> K["Choose one; validate with tests"]
    J -- No --> L["Identify exact unmet requirement"]
    L --> M["Compare specialized storage, costs and consistency"]
    M --> K
```

## 5. Example: multi-tenant fragrance commerce SaaS

Imagine a platform used by many perfume shops. It has a 25,000-item fragrance catalog, customers, store-specific inventory, orders, payments, staff roles, images, and search. These are illustrative requirements, not verified production figures.

### Proposed start

- PostgreSQL for tenants, memberships, stores, product catalog, product notes, inventory, orders, order items, payment references and audit records.
- Structured columns/tables for prices, stock, fragrance names and searchable notes. JSONB for optional, non-critical, variable product attributes; index only query-relevant fields.
- Object storage for images and media. Save the object identifier and metadata in PostgreSQL.
- Use relational search/indexes first; compare a dedicated search engine only if measured relevance, filtering or latency targets cannot be met.
- Do not add MongoDB solely because customers search 25,000 products. Document storage is a valid alternative if the proven access patterns and integrity needs support it.
- No separate Redis cluster until caching or other key-value functionality has a justified benefit.

```mermaid
flowchart LR
    U["Web / mobile / kiosk"] --> API["Modular application"]
    API --> DB[("PostgreSQL: source of truth")]
    API --> OBJ["Object storage: media"]
    API -. "if justified" .-> CA["Cache"]
    DB -. "rebuildable index / events" .-> SE["Search service if justified"]
```

### Tenant isolation and correctness

Use a shared database with a tenant identifier for tenant-owned rows as one candidate; evaluate separate schemas or databases when stronger isolation, regulation, customer contracts, restore boundaries or operational needs justify them. A global public catalog may be modeled separately from store-owned inventory and pricing. Do not trust a tenant ID supplied by a client without verifying authorization.

For shared tables, enforce tenant scope in every access path, including jobs, exports and cache keys. Use composite unique keys and foreign keys where appropriate so a tenant-owned row cannot accidentally reference another tenant's data. Consider database row-level security where supported, with testing of application/pool roles and policies; it does not replace application authorization. Test cross-tenant reads, writes, exports, search and admin access. Inventory and order creation need explicit concurrency and idempotency rules. Reconcile payment provider events; never assume an external call is part of the same local transaction.

## 6. Database decision record (required for each project)

Fill in the [ADR template](../../templates/ARCHITECTURE_DECISION.md) with these details:

1. Business requirements, authoritative entities, relationships, growth and retention.
2. Critical access patterns and expected read/write volumes, peak load and latency.
3. Integrity and consistency requirements; transaction boundaries and concurrency.
4. Tenant isolation, least privilege, sensitive data, encryption, retention and audit.
5. Primary storage recommendation and at least two viable alternatives where available; rationale and trade-offs.
6. Tables/documents, keys, constraints, indexes and representative queries.
7. Hosting and total cost: compute, storage, I/O, network, backups, licensing, operations and incident recovery. Record region, assumptions and quote date.
8. Local development, schema migration/rollback strategy, connection pooling, backups, point-in-time recovery where available, recovery drills and observability.
9. Benchmark and security validation plan; revisit triggers and migration risks.

### Scorecard (example, weights are adjustable)

Score each viable option 1–5 using requirement evidence. A mandatory capability that fails eliminates a candidate, regardless of its weighted score. Never invent scores or benchmark results.

| Criterion | Example weight |
| --- | ---: |
| Correctness / transaction needs | 25% |
| Query patterns / performance | 20% |
| Team proficiency / maintainability | 20% |
| Total operating cost | 15% |
| Security / isolation / recovery | 15% |
| Portability / growth path | 5% |

Weighted score = sum of criterion scores multiplied by fractional weights (range 1–5). Record uncertainty and use a small prototype or representative load tests to resolve it.

## 7. Scaling and adding storage

Measure query latency, database CPU/memory/I/O, active connections, locks, slow queries, storage growth, error rates and backup/restore behavior. Begin with projections, then validate actual load using representative concurrency and data distributions. For example, registered users alone do not tell you database QPS.

Optimize query plans, indexes, transaction sizes, connection pooling and application access patterns before adding new components. Consider a larger instance, read replicas with an explicit staleness policy, partitioning, or a specialized store only when the evidence supports the trade-off. Do not use replicas for operations requiring read-after-write correctness without a suitable strategy. Sharding and cross-region writes need an explicit partitioning and failure model.

For derived stores (caches, search indexes, analytical copies), name the source of truth and design synchronization, retries, lag/freshness, rebuilding and reconciliation. Avoid dual writes without a consistency plan. Test restore procedures rather than assuming backups are enough.

## 8. Official references

- [Microsoft Azure Architecture Center: data models](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/data-store-overview)
- [PostgreSQL: JSON types and JSONB indexing](https://www.postgresql.org/docs/current/datatype-json.html)
- [PostgreSQL: constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [MySQL: InnoDB and the ACID model](https://dev.mysql.com/doc/refman/8.4/en/mysql-acid.html)
- [MySQL: JSON data type](https://dev.mysql.com/doc/refman/8.4/en/json.html)
- [MongoDB: embedded data](https://www.mongodb.com/docs/manual/data-modeling/embedding/)
- [MongoDB: references](https://www.mongodb.com/docs/manual/data-modeling/references/)
- [MongoDB: transactions](https://www.mongodb.com/docs/manual/core/transactions/)

Return to the [first project prompt](../../ai-development/prompts/PROJECT_INITIALIZATION.md) or the [AI master](../../AI_SYSTEM_DESIGN_MASTER.md).
