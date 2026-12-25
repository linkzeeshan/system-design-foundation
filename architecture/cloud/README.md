# Cloud and infrastructure selection

Use the simplest supported infrastructure that meets the business's availability, capacity, security and total-cost constraints. Start locally and propose cloud resources; provisioning and spending require project-owner authorization. Azure examples are not mandatory and can be mapped to other providers.

## Azure-oriented service map

| Need | Candidate choices | When to add |
| --- | --- | --- |
| Web API / traditional full-stack app | App Service, Container Apps, VM | Managed web app vs containers vs OS control; compare minimum recurring cost, cold starts, network and operational skills |
| Event-driven or scheduled jobs | Functions, Container Apps jobs, worker process | Irregular work and execution/runtime constraints; compare a simple background worker |
| Container orchestration | Container Apps; AKS when Kubernetes capabilities are necessary | Do not deploy AKS merely for a small MVP; evaluate operational skills and workload needs |
| SQL database | Azure Database for PostgreSQL/MySQL, Azure SQL | Compare compatible features, region, capacity, backups, restore and pricing |
| Document / key-value / cache | Managed MongoDB-compatible option, Cosmos DB, managed Redis offering | Match exact access patterns and compatibility; avoid extra stores without justification |
| Files and large objects | Blob Storage | Secure access, lifecycle, deletion, metadata and recovery |
| Work queues and integration | Service Bus, Queue Storage, Event Grid, Event Hubs; RabbitMQ if appropriate | See [messaging guide](../messaging/README.md) |
| Authentication | Microsoft Entra ID / External ID or approved identity provider | Workforce vs customer identity; role and tenant model |
| Secrets and service access | Key Vault, managed identities | Least privilege, rotation, no secret commits |
| Edge routing and content delivery | Front Door, CDN, Application Gateway | Global routing, caching, regional layer-7 needs, or WAF features based on requirements |
| API management | API Management or framework-native gateway controls | Partner APIs, policies, contracts, usage and governance when justified |
| Logs, traces and metrics | Azure Monitor, Application Insights or approved OpenTelemetry backend | Start with essential business and infrastructure signals; control retention, privacy and ingestion cost |
| Search / AI | DB search, Azure AI Search, Microsoft Foundry | See [database guide](../databases/README.md) and [AI guide](../ai/README.md) |
| Infrastructure as code / CI-CD | Bicep, Terraform, GitHub Actions, Azure DevOps | Reproducible environment, protected credentials, review and safe rollback |

## Three candidate stages

1. **Local**: one modular application, appropriate database, synthetic data, development identity and optional local job worker; automated tests.
2. **Small production**: one managed app deployment, managed primary database, secrets, essential monitoring, backup and recovery. Add media, identity or messaging like any other justified capability. Agree on redundancy and SLO; this is not a universal architecture.
3. **Measured growth**: add stateless replicas, CDN/cache, independently scaled workers, search/read replicas or specialized stores only for specific measured needs. If strong fault isolation, independent ownership or Kubernetes-specific requirements emerge, revisit the architecture.

```mermaid
flowchart LR
    C["Web / mobile"] --> E["HTTPS edge"]
    E --> A["Managed application"]
    A --> DB[("Managed database")]
    A --> ID["Identity / secrets"]
    A --> M["Metrics / audit"]
    A -. optional .-> O["Object storage"]
    A -. optional .-> B["Broker / worker"]
    A -. optional .-> AI["AI feature"]
```

## Infrastructure decision checklist

- Compare at least two viable hosting approaches by total cost, team proficiency, supported runtime and maintenance.
- Record region and environment separation, access boundaries, availability zones/regions if required, backup and restore, network policy, capacity quotas and monitoring.
- Estimate baseline, peak and growth scenarios using actual service units, quote date, region and traffic assumptions. Include DNS, certificates, build minutes, data retention, egress, backups, support and operational time where relevant.
- Define infrastructure as code or equivalent repeatable configuration; use CI with scoped credentials and release approval.
- Validate deployment with migration rehearsal, smoke tests, rollback/roll-forward, security checks and recovery tests before production.

See the [Azure compute decision guide](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree), [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/pillars/) and [performance guide](../performance/README.md).
