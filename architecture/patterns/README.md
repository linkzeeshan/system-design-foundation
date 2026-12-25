# Architecture pattern catalog

A pattern is a solution to a recurring problem, not a component every system must contain.

| Pattern | Use when | Trade-off and validation |
| --- | --- | --- |
| Modular monolith | One team owns several related business capabilities | Shared deployment; test module boundaries and transactional correctness |
| Vertical slices | Features benefit from nearby handlers, validation and tests | Keep shared business rules consistent |
| Ports and adapters | External providers change or complicate tests | Avoid interfaces for everything; use contract tests |
| Cache-aside | Repeated reads are expensive | Staleness and invalidation; measure hit rate and latency |
| Queue and worker | Work can be deferred or arrives in bursts | Backlog and duplicates; test retries and processing age |
| Transactional outbox | Business write and asynchronous intent must commit together | Relay overhead and duplicate deliveries; test crash recovery |
| Idempotency | Retried commands must not repeat side effects | Scoped unique key, authorization, conflict and concurrency tests |
| Circuit breaker | A failing dependency threatens other requests | Tune recovery and avoid retry storms |
| Bulkhead | A noisy workload can exhaust shared resources | Isolate resources based on measured contention |
| Saga / compensation | Distributed business process needs recoverable steps | Compensation may not undo irreversible side effects |
| CQRS | Distinct read/write needs justify separate models | Synchronization and consistency burden |
| Microservices | Independent deployment, ownership or isolation is proven necessary | Network and operations cost; define data ownership, contracts, SLOs |

For extended explanation, see [Handbook](../../books/professional-handbook/System_Design_Handbook.md). Always document an [ADR](../../templates/ARCHITECTURE_DECISION.md).

## Architecture and application design techniques

| Pattern / technique | Use when | Avoid or validate |
| --- | --- | --- |
| Layered architecture | Clear boundaries between presentation, application and persistence simplify a product | Avoid mechanical pass-through layers |
| Clean / hexagonal architecture | Domain rules need isolation from volatile frameworks or external providers | Apply selectively; simple CRUD may need fewer layers |
| Domain-driven design (DDD) | Complex business terminology, invariants and bounded contexts need shared understanding | Avoid forcing rich domain models onto trivial CRUD |
| REST / resource API | Standard HTTP clients need interoperable contracts | Define authorization, pagination, versioning, errors, idempotency |
| GraphQL | Clients genuinely need flexible graph-shaped queries | Validate authorization per resource, depth/cost limits, N+1 and caching |
| gRPC | Controlled clients need typed efficient internal RPC | Verify browser/client compatibility, failure handling and versioning |
| Webhooks | External systems must receive asynchronous notifications | Authenticate signatures, prevent replay, use idempotency, retries and delivery records |
| Polling / SSE / WebSockets | Need progress or real-time updates | Start with simplest tolerable update behavior; test connection count and slow clients |
| API gateway / BFF | Multiple backends or client-specific aggregation/policy justify it | Avoid a separate gateway for no demonstrated requirement |
| Strangler migration | Incremental replacement of legacy functionality reduces migration risk | Plan data ownership, compatibility, routing and rollback |
| Optimistic concurrency | Concurrent writes occasionally conflict | Detect conflicts and resolve safely; do not silently overwrite |
| Pessimistic locking | Short correctness-critical operations require serialization | Measure locks, deadlocks, contention and timeout |
| Pagination | Large result sets | Compare cursor vs offset and stable order; apply authorization |
| Rate limiting / throttling | Fair-use, quotas, dependency protection or abuse controls | Decide per-user/tenant limits and failure behavior |
| Retry with backoff and jitter | Temporary remote errors can safely succeed on another attempt | Bound retries; don't retry permanent or non-idempotent side effects blindly |
| Timeout and cancellation | Calls can stall or users cancel work | Propagate cancellation and define uncertain outcomes |
| Publish/subscribe | Independent consumers need their own event copy | Event versioning, duplicate handling and lag |
| Competing consumers | Work can be processed in parallel | Tune concurrency; account for ordering and idempotency |
| Claim check | Messages carry large documents or files | Store payload securely; message contains authorized reference and lifecycle policy |
| Materialized view | Repeated expensive queries have tolerable staleness | Refresh strategy, authoritative source and index cost |
| Event sourcing | Domain requires reconstructable event history and accepts modeling/replay complexity | Normal audit records and CRUD are often sufficient; consider privacy/deletion and event evolution |
| Feature flags | Controlled releases and reversible feature rollout | Secure targeting, expiration and removal; not a substitute for access control |

## Code-level design patterns

These are implementation patterns, not architecture choices. Prefer a standard language or framework facility over custom code when it already meets requirements.

| Pattern | Example | Use or avoid |
| --- | --- | --- |
| Strategy | Choose an approved pricing, shipping or notification policy | Use for genuinely interchangeable behavior; simple conditional often enough |
| Factory | Construct a configured payment provider or parser | Use when construction varies; avoid wrappers for one trivial constructor |
| Adapter | Normalize external payment/search provider behind a small contract | Isolate volatile integrations without hiding intentional provider differences |
| Dependency injection | Supply domain service or gateway implementation | Use framework DI and clear lifetimes; avoid service locator and generic indirection |
| Repository | Encapsulate domain aggregate persistence with meaningful operations | Do not wrap ORM methods mechanically; preserve query efficiency and transactions |
| Unit of work | Keep one coherent business change in a transaction | Many ORMs already provide this; do not rely on one transaction across external services |
| Observer | Notify interested local components of a change | Keep ownership explicit; distinguish local events from durable integration events |
| Decorator | Add cross-cutting logging or safe retry around an interface | Avoid hidden security or retry behavior; test order and failure semantics |
| Facade | Offer a simple API over a complex subsystem | Keep real business rules in owning modules |
| State | Model order lifecycle transitions | Validate permitted transitions and concurrency; enums plus rules may be simpler |
| Command | Represent an explicit action, handler and validation | Use for business actions and vertical slices; not every method needs a command object |
| Mediator | Central dispatch when many handlers benefit from decoupling | Avoid unnecessary hidden indirection |
| Builder | Construct complex immutable configuration/objects | Prefer clear types and defaults for small objects |
| Specification | Reuse a real domain predicate across contexts | Confirm query translation and avoid hidden inefficient evaluation |
| Singleton | One shared stateless component/lifetime per process when appropriate | Prefer managed DI lifetimes; global mutable state is risky and not cluster-wide |

## Example: start small, evolve on proof

A fragrance-commerce SaaS can begin with modules for catalog, identity/tenancy, inventory, orders, payment integration and notifications. Use relational constraints and transactional order logic, a provider adapter, explicit role checks and vertical slices. Start with SQL indexes and a job worker when needed. If sustained queue age, search relevance, independent deployments or throughput reveal a bottleneck, evaluate the matching specialized pattern and test it. Do not start with every pattern above.

See [database selection](../databases/README.md), [messaging](../messaging/README.md), [performance](../performance/README.md), [security](../security/README.md), [AI](../ai/README.md) and [cloud](../cloud/README.md). For further reading: [Azure Architecture Center cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/).
