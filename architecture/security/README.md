# Security and privacy by design

Security belongs in the initial design, local implementation, verification, release and ongoing operations. Requirements vary by data classification, business risks, jurisdiction and customer contracts. Confirm applicable obligations with qualified stakeholders; no product or checklist alone guarantees compliance.

## Security design matrix

| Concern | Design guidance | Verification |
| --- | --- | --- |
| Identity | Use a maintained identity provider/protocol (OIDC/OAuth where appropriate); MFA for privileged access; secure session lifecycle | Test expired, revoked, malformed and wrong-audience credentials and login abuse controls |
| Authorization | Deny by default; server-side function, role, ownership and object-level checks | Cross-user, cross-tenant, privilege escalation and administrative-action tests |
| Tenant boundaries | Derive scope from verified identity/membership; tenant-aware keys, queries, jobs, search, cache, files and quotas | Attempt access across each tenant boundary; test background and reporting flows |
| Data protection | TLS; appropriate encryption at rest, key/secrets management, backup access, retention/deletion and least privilege | Verify data flow, backups, restore, secret rotation and logging redaction |
| Injection and validation | Parameterized queries, schema-defined input, contextual output encoding, safe file processing | Negative validation tests, dependency checks, security tests |
| API abuse | Rate limits, request sizes, pagination, quotas, timeouts, replay/idempotency controls | Authorized load and abuse tests; verify limits with concurrent requests |
| CSRF/XSS and browser policy | Context-appropriate CSRF defense, secure cookies, CSP, narrow CORS allowlist; do not use CORS as authentication | Test session credentials and cross-origin boundaries |
| Cloud access | Workload identity/managed identity when suitable, least-role RBAC, private networking by requirement, secrets vault | Review identity permissions, public exposure, network paths and policy |
| Supply chain | Lock dependencies, track supported versions, scan dependencies and secrets, restrict CI/CD permissions and artifact provenance | Review findings and verify build/release controls |
| Observability | Security audit trail with appropriate access, redaction, retention and alerts | Test who can read/modify logs, incident detection and correlation |
| AI/agents if used | Treat model inputs/outputs as untrusted; authorize retrieval/tools; human approval for material actions | Test injection, leakage, unsafe actions and unauthorized access |

## Threat-model workflow

- Identify assets (credentials, orders, PII, financial references, source and backups), actors, trust boundaries, entry points and external systems.
- Draw data flows and review how unauthorized access, tampering, information disclosure, disruption or privilege escalation could occur. Prioritize business impact and likelihood; document mitigations and residual risk.
- Define permissions for users, service identities, admins, jobs and integrations; explicitly test denied operations.
- Minimize sensitive data collection and retention. Use payment providers rather than storing card details where feasible; assess applicable obligations, data residency and provider terms.
- Plan backups, restore, incident response, alert owners, vulnerability triage, patching, key rotation and access revocation before release.
- Record scope and evidence; require approval for material security exceptions. Never claim security from a diagram or generic checklist.

```mermaid
flowchart LR
    U["User / tenant"] --> E["TLS edge / rate limits"]
    E --> A["API: identity + authorization"]
    A --> B["Business rules and validation"]
    B --> D[("Tenant-scoped data")]
    A --> V["Managed identity / secret vault"]
    A --> M["Redacted telemetry + audit"]
```

## Baseline acceptance checklist

- [ ] Applicable risks and data classes identified; access model documented.
- [ ] Sensitive communications and secrets handled by approved services; no secrets in the repository.
- [ ] Tenant and resource authorization exercised with negative tests.
- [ ] Dependency, configuration, injection, validation and important flow tests executed.
- [ ] Incident, audit, recovery and data lifecycle plans tested or explicit gaps documented.
- [ ] Release blocked for unacceptable unresolved risk; approved compensating controls recorded.

Use [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) as a security requirements and verification reference and the [OWASP API Security project](https://owasp.org/www-project-api-security/) for API risks. Use the [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/pillars/) for cloud workload review. See [AI architecture](../ai/README.md) for AI-specific controls.
