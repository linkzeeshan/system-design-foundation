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
