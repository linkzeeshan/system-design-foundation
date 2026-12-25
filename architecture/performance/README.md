# Performance, scalability and reliability

Users care whether critical journeys work quickly and reliably, not the number of servers or lines of code. Define the targets, estimate resources, test, and improve the limiting component. No user-count threshold alone determines a database, cloud service or architecture.

## Capacity model (illustrative)

Definitions: daily active users (DAU), business actions per user/day, requests per action, peak-to-average multiplier, payload size, read/write mix, and heavy concurrent background work.

Assume 10,000 DAU, 20 API requests per user per day, and a peak factor of 8:
- 200,000 API requests/day; average approximately 2.31 RPS over 24 hours.
- Estimated peak approximately 18.52 RPS (round to 19). Add burst and growth scenarios; real traffic distribution can differ substantially.
- If requests average 250 ms in steady state, about 4.6 in-flight requests at 18.52 RPS (Little's Law). This does not represent all concurrent signed-in users or establish latency percentiles.
- Assume 2 KB stored per successful new business record, 10,000 records/day: approximately 20 MB/day of logical new records. Indexes, updates, logs, replicas, backups and retention are extra. Measure physical growth.

| Active users/day | Assumed requests per user | Average RPS | Estimated peak (8x) |
| ---: | ---: | ---: | ---: |
| 1,000 | 20 | 0.23 | 1.85 |
| 10,000 | 20 | 2.31 | 18.52 |
| 100,000 | 20 | 23.15 | 185.19 |
| 1,000,000 | 20 | 231.48 | 1,851.85 |

These are workload estimates, not benchmarks or guarantees. Validate event distribution, retries, polling, background jobs and concentration during business hours.

## Improvement ladder

| Symptom / requirement | First investigation | Possible technique after measurement |
| --- | --- | --- |
| Slow SQL or high DB CPU | Execution plan, indexes, query volume, N+1, locks | Query/index tuning, efficient projection, pagination, batching, connection pooling |
| Repeated expensive reads | Hit rate opportunity and freshness | Cache-aside with TTL/invalidation; tenant-safe cache keys; local cache before distributed cache when sufficient |
| Large media or global static assets | Payload size, bandwidth, origin distance | Compression, image sizes, object storage, CDN |
| High API CPU | Profiling, work size, unnecessary serialization | Optimize code; scale stateless replicas if needed |
| Burst of background jobs | Producer/consumer rate, backlog age | Bounded worker concurrency and queue/load leveling; autoscale within budget |
| Heavy analytics slow transactions | Query isolation and read staleness | Reporting replica, asynchronous pipeline or warehouse |
| Slow external provider | Timeouts, dependency latency and failures | Bounded retries, circuit breaker, fallback, bulkheads |
| A single component hits limits | Resource saturation and cost | Vertical scale, replicas, isolation or partitions when appropriate |
| Cross-region availability requirement | Business SLOs, regulation, failure model | Multi-zone/region only after recovery, consistency and cost analysis |

## Design targets

For each critical journey, agree on an SLI and SLO (e.g. authorized successful checkout latency p95 below an agreed threshold and availability measured over a stated window). Specify RPO/RTO for recoverable data and service interruption. Percentile targets are not interchangeable with averages. Determine what counts as an error or successful user outcome.

## Load and failure test plan

1. Build representative anonymized/synthetic data and workload mix, including reads, writes, searches, expensive jobs and concurrent tenants.
2. Define baseline, gradual ramp, sustained peak, burst, long duration/soak, recovery and failure cases. Use k6, JMeter, Locust or other suitable tools against an authorized environment.
3. Record test configuration, runtime versions, dataset, resources, RPS, latency p50/p95/p99, errors, resource saturation, database query/lock metrics, queue age and cost drivers.
4. Observe bottleneck, choose the smallest plausible improvement, repeat comparable test, compare actual results, and preserve evidence. Test failover, restoration, migrations, timeouts and overload control as relevant.
5. Do not load-test public or production systems without permission. Local results do not guarantee cloud capacity.

```mermaid
flowchart TD
  A["Define workload and targets"] --> B["Test / observe"]
  B --> C{"Targets met?"}
  C -- Yes --> D["Keep design; monitor"]
  C -- No --> E["Find bottleneck"]
  E --> F["Optimize or scale smallest component"]
  F --> B
```

## Reliability and operational readiness

Use health checks, structured logs, metrics and distributed traces, alerts tied to business impact, backup/restore drills, deployment rollback, and documented incident responsibilities. Label assumptions and known limitations. Use error budgets or other agreed policies to decide when to prioritize reliability. Multi-zone hosting, failover and replicas do not replace backups or restore testing.

## Cost model

For each environment identify compute hours, database capacity, storage and I/O, broker operations, traffic/egress, observability retention, AI requests/tokens if used, backups, licensing and operations. Quote current region/prices, distinguish configured minimums from usage, and record peak and growth scenarios. Optimize cost per successful business transaction, not just invoice size.

## Sources

- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/pillars/)
- [Performance efficiency checklist](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist)
- [Reliability testing](https://learn.microsoft.com/en-us/azure/well-architected/reliability/testing-strategy)
