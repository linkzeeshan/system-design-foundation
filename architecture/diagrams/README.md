# Reusable diagrams

These are starting examples, not mandated infrastructure. Label trust boundaries, data ownership and dependencies for the actual product.

## Context and containers

```mermaid
flowchart LR
    Customer["Customer"] --> Client["Web or mobile client"]
    Staff["Staff"] --> Client
    Client -->|HTTPS| API["Modular application"]
    API --> DB[("Relational database")]
    API -. optional files .-> Storage[("Object storage")]
    API -. optional integrations .-> Provider["External provider"]
```

## Durable transaction example

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant D as Database
    participant R as Outbox relay
    participant W as Worker
    U->>A: Submit with request key
    A->>A: Authenticate and authorize
    A->>D: Atomic record and event intent
    D-->>A: Commit
    A-->>U: Confirmation and status
    R->>D: Read committed event
    R->>W: Deliver durable work
    W->>W: Deduplicate and process safely
    W->>D: Record allowed outcome
    U->>A: Request current status
    A-->>U: Authorized state
```

## Scaling decision

```mermaid
flowchart TD
    A["Measured service target missed"] --> B["Identify slow or saturated component"]
    B --> C["Optimize code, query, indexes or workload"]
    C --> D{"Target met in repeat test?"}
    D -- Yes --> E["Keep simpler design"]
    D -- No --> F["Compare larger resource, replicas or isolation"]
    F --> G["Test cost, performance and correctness"]
    G --> D
```

A reliable design also needs failure cases: test conflicting requests, authorization failures, missing dependencies, recovery, and read/write consistency. Use the [Handbook](../../books/professional-handbook/System_Design_Handbook.md) for context, component, data and deployment views.
