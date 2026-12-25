# System Design Practitioner Workbook
## Book Three for engineering practice and AI development

**System Design Learning Series | Edition 1.0 | December 2026**

Use this workbook to turn the professional System Design Handbook into an engineering routine. The workbook is designed for a learner, mentor, small development team or AI coding assistant. Every activity produces a reusable artifact.

### Outcome
A student completes a system design dossier with a business brief, requirements, diagrams, architecture decisions, data/API design, capacity model, cost model, implementation plan, test evidence and release checklist. The dossier can support an engineering portfolio once the work is genuinely performed and verified.

### Suggested institute course
| Session | Topic | Practical submission |
|---|---|---|
| 1 | Discover and prioritize | Project brief, user journeys and acceptance criteria |
| 2 | Workload and quality | Traffic model, SLO, budget and risk register |
| 3 | Compare architectures | Context/container diagrams and architecture ADR |
| 4 | Design code and data | Module map, entity model and core API contracts |
| 5 | Reliability and security | Failure scenarios, threat model and controls |
| 6 | Local implementation | Reproducible end-to-end slice with tests |
| 7 | Measure and optimize | Performance report, cost model and scaling triggers |
| 8 | Present and review | Architecture dossier, demonstration and proposal |

A mentor can use the sessions as lessons or a self-paced program. Reading a handbook is not the same as demonstrating the ability to design and operate a working system. Use the review criteria and actual results to evaluate the learner.

### Course rules
Use synthetic records and local development by default. Ask permission before using client information, paying for cloud services, testing external systems or releasing an application. Keep estimates separate from measured evidence.

<!-- PAGE -->
# 01 Project intake and problem framing

### Complete this worksheet for every project
| Field | Answer |
|---|---|
| Product name and outcome | [What changes for the user/business?] |
| Actors and roles | [Who can do what?] |
| Core journeys | [Step-by-step normal path and exceptions] |
| MVP and later features | [Must have / could wait / excluded] |
| Data and ownership | [Entities, sensitive fields, owners, tenants] |
| Integrations | [Payment, search, identity, devices or other services] |
| Traffic and quality | [Target users, RPS, latency, reliability, recovery] |
| Constraints | [Budget, deadline, team, tooling, region] |
| Open questions | [Decision needed, responsible person and deadline] |

### Filled example for a generic booking platform
People browse service offerings and reserve available slots; staff manage schedules and fulfil appointments; partner businesses may operate their own branches. MVP: search, calendar, booking, cancellation and confirmation. Payments are optional until the business confirms its policies. First release is responsive web; mobile app can use the same API later. Each provider may see only its own operational records. Appointment time zone is explicit. Customer personal details have a retention policy to be agreed.

Acceptance criteria: a valid booking creates exactly one confirmed record, duplicate submission returns the existing result, occupied slots cannot be booked concurrently, and notification failure does not erase the booking. A customer can view only their own bookings; staff can view only authorized provider schedules.

### Required deliverable
Write a one-page brief for the example, then draw a flow for a customer and a staff member. Mark uncertain requirements. Ask a client or mentor to confirm any decision that changes the scope, privacy, financial rules or audit requirements.

<!-- PAGE -->
# 02 Estimate workload and quality

### Capacity worksheet
Assume 10,000 daily active users, 30 API requests per active user per day, and an estimated 8× busiest-period multiplier. This is a practice scenario, not a measured workload.

| Input or calculation | Practice value |
|---|---:|
| Daily active users | 10,000 |
| Requests per user per day | 30 |
| Requests per day | 300,000 |
| Average RPS = requests/day ÷ 86,400 | 3.47 |
| Peak RPS = average × 8 | 27.8 |
| In-flight requests at 0.20 s mean latency | 5.56 |

For a heavier scenario of 100,000 daily users with the same behavior, average RPS is about 34.7 and modeled peak RPS about 278. Actual campaigns, background work, file sizes and database queries can change resource requirements dramatically. Determine representative proportions of reads, writes and slow jobs.

### Service target worksheet
| Metric | Illustrative target | Measurement |
|---|---|---|
| Search p95 latency | 300 ms API at agreed traffic | Timed API load test |
| Booking correctness | No duplicate accepted booking | Concurrent request test |
| Availability | 99.9% eligible success over 30 days | Monitoring; define denominator |
| Recovery point objective | 15 minutes | Verify restored data age |
| Recovery time objective | 60 minutes | Timed recovery drill |

The target is a proposed objective, not evidence of production reliability. Recovery and availability must be designed and tested in a representative environment.

**Assignment:** repeat the workload model for 1,000 and 1,000,000 daily users. Add a special-event scenario. Identify which parameters you need real data for before recommending a server size.

<!-- PAGE -->
# 03 Make and defend an architecture choice

### Draw the proposed system
```text
Customer / Staff / Partner
             ↓ HTTPS
  Web client / optional mobile client
             ↓ API
     Modular application
 [Accounts | Availability | Bookings | Reporting]
       ↓                 ↓
 Relational DB     Optional worker / messaging
       ↓
 Authoritative booking and availability records
```

One deployable modular application is a reasonable first candidate for a small team. A relational database supports connected booking and schedule records and transactional constraints. Use background work for time-consuming notifications. Include hosted identity or payment components only when requirements warrant them. The diagram illustrates responsibilities; a real design also documents trust boundaries, owners and each deployment component.

### Compare alternatives
| Option | Why consider it? | Why not choose it yet? |
|---|---|---|
| Modular monolith | Small team, simple deployment, transactional consistency | Might need independent scaling or isolation later |
| Separate microservices | Independent services and releases | Network failures, cross-service consistency, more operations |
| Serverless | Irregular demand, managed execution | Latency/cold-start, execution limits and usage cost need testing |

### Example ADR
**ADR-001 – Proposed:** start with one modular backend and relational DB. Context: small team, ordinary bookings, limited budget, unproven peak demand. Benefits: simpler operations and transactions. Consequence: modules share deployment; strict boundaries and tests matter. Validation: representative search and booking load, duplicate booking test and operational review. Revisit if independent deployment, tenancy isolation or measured resource pressure makes the current design unsuitable.

**Assignment:** add a second ADR for database selection and a third for hosting. Compare feasible alternatives, document why each decision fits, and name a measurable review trigger.

<!-- PAGE -->
# 04 Design the data and interfaces

### Example record model
| Entity | Important fields | Rule |
|---|---|---|
| Account | ID, identity reference, role membership | Access is verified server-side |
| Provider | ID, name, tenant ownership | Provider-specific access |
| Offering | ID, provider ID, name, duration | Must belong to valid provider |
| Slot | ID, offering ID, start time, state | Define capacity and time zone |
| Booking | ID, slot ID, customer ID, status, request key | Capacity and deduplication constraints |
| Outbox | ID, event type, record reference, status | Save with related booking transaction |

```text
Provider 1 ── * Offering 1 ── * Slot 1 ── * Booking
Account  1 ── * Booking
```

Define if a slot has a capacity of one or many. Use a database-enforced or transactionally serialized capacity check appropriate to the data model; avoid a separate unprotected check and write. Record timestamps consistently and display time in the agreed zone.

| API operation | Expected behavior |
|---|---|
| GET /offerings | Paginated public results with safe filtering |
| GET /offerings/{id}/slots | Current availability for eligible offering |
| POST /bookings | Validate identity and slot, accept idempotency key |
| GET /bookings/{id} | Return only authorized booking |
| POST /bookings/{id}/cancel | Check permissions and valid state transition |

For a real implementation write request/response schemas, authentication requirements, validation and error status for each endpoint. If a request key is reused with conflicting input, reject the conflict rather than creating another booking.

**Assignment:** sketch the actual schema, indexes, relationships and state diagram. Add a test case for two concurrent requests for the last remaining slot.

<!-- PAGE -->
# 05 Plan failures security and tenancy

### Map a problematic user journey
```text
Customer submits → API validates → DB transaction commits
                         ↓                  ↓
                      Reject             Confirm status
                    invalid input            ↓
                                       Outbox → notification
                                            ↓ if failure
                                         Retry safely
```

The saved booking is authoritative. A failed confirmation email does not imply a failed booking. A duplicate request must return the same authorized booking wherever consistent with the agreed API contract.

| Risk | Control and verification |
|---|---|
| Duplicate booking | Transactional capacity constraint and concurrency test |
| Duplicate request | Unique scoped idempotency key; conflict test |
| Notification downtime | Durable event, retry/backoff and dead-letter review |
| Unauthorized provider record | Server ownership check and cross-tenant tests |
| Sensitive data leakage | Least access, redacted logs, secure transport; inspect outputs |
| Server outage | Recovery design, backup restore and health check test |
| Tenant overload | Quotas, usage attribution and representative traffic tests |

### Threat model exercise
Mark what data is private, who is trusted, which external systems are involved and which boundaries data crosses. For each critical operation ask what would happen if someone modified a request, reused a token, submitted two requests, or requested a different tenant's record. Create security tests and review relevant OWASP ASVS requirements.

**Assignment:** choose the tenancy model that meets the proposed provider isolation requirements. List exactly what you will test for data, cache, file and search isolation. State which risks require specialist privacy or payment review before release.

<!-- PAGE -->
# 06 Build locally with an AI assistant

### Repository deliverables
```text
README.md              project setup, run and test commands
AGENTS.md              project-specific AI operating rules
/docs/project-brief.md scope and measurable requirements
/docs/architecture.md  diagrams, decisions, risks, sizing
/docs/adr/             individual architecture decisions
/docs/api/             contracts and examples
/docs/runbooks/        operations and recovery steps
/app/                  source in framework's normal layout
/tests/                automated checks
/infra/                infrastructure definitions when needed
```

### Starter prompt to give an AI assistant
“Read our System Design Handbook, this workbook and the attached project brief. Act as a software engineering collaborator. Inspect the existing repository before selecting or changing technologies. Return a proposed design with assumptions, two or more feasible options, module and data boundaries, API contracts, security, sizing and cost drivers. Use the simplest viable design. Ask targeted questions for consequential unknowns. Wait for approval on architecture and any material risks before starting implementation. After approval, build one local end-to-end slice first; create migrations, synthetic seed data, tests and clear run instructions. Continue in small verified changes. Explain failures and untested assumptions honestly. Do not deploy, buy services, expose secrets, use real client information or modify production without appropriate authorization.”

### Acceptance gate for the first slice
- [ ] One customer can complete the core action locally using synthetic data.
- [ ] A server-side validation or permission failure is visible and correct.
- [ ] A duplicate or conflicting submission is tested where applicable.
- [ ] Local setup, dependency versions and test commands are reproducible.
- [ ] Design changes and assumptions are recorded in the appropriate files.

**Assignment:** attach your brief and AI instructions to the assistant. Review its design proposal before approving work. Run the documented local test commands yourself and record the results; an assistant's assertion alone is not verification.

<!-- PAGE -->
# 07 Validate and model costs

### Evidence sheet for a load test
| Field | Record your actual result |
|---|---|
| Environment | [Compute, memory, database, versions, location] |
| Data | [Number of records and realistic distribution] |
| Workload | [Read/write/job mix, steady and burst duration] |
| Achieved throughput | [Successful RPS and errors] |
| Latency | [p50, p95, p99 and timing boundary] |
| Saturation | [CPU, memory, queue age, database locks, I/O] |
| Correctness | [Duplicate and tenant access test results] |
| Outcome | [Pass/fail versus target, bottleneck and next test] |

Run a baseline, increase traffic gradually within the approved environment, observe failures and test one optimization at a time. Compare the result on the same workload. Never use uncontrolled tests against a third-party service or assume laptop results prove internet-scale capacity.

### Cost scenario worksheet
| Driver | Low: current | Expected | Peak/growth |
|---|---|---|---|
| Compute / runtime | [quantity × rate] | [estimate] | [estimate] |
| Database / backup | [quantity × rate] | [estimate] | [estimate] |
| Files / bandwidth | [quantity × rate] | [estimate] | [estimate] |
| Integrations | [quantity × rate] | [estimate] | [estimate] |
| Support / labour | [hours × rate] | [estimate] | [estimate] |
| Total and contingency | [sum] | [sum] | [sum] |

Use current provider prices, actual region/currency and workload assumptions; note the price date. Measure cost per successful booking, not just a bill total. If search is slow, compare indexing and caching first before adding expensive infrastructure. If storage or recovery requirements dominate cost, evaluate those separately.

<!-- PAGE -->
# 08 Apply the method to different projects

Use the same handbook for all three scenarios. The common process remains fixed; the architectural answers may differ.

| Case | Core requirement | Important design pressure |
|---|---|---|
| A Booking platform | Reserve scarce time slots | Transactional correctness, concurrent writes |
| B Search and commerce portal | Browse 25,000 items and order | Search relevance, tenant separation, payment and fulfilment |
| C Training platform | Deliver lessons, progress and certificates | Media delivery, access control, long-running jobs |

### Case B exercise
A perfume-related or other retail marketplace offers customer catalog search, seller administration and staff fulfilment screens. Users choose an item, place an order and confirm payment. The system securely makes the order available to the correct staff. Define a QR session's scope, expiration and access; confirm payment through verified provider events or reconciliation. Try built-in database search against a realistic catalog before deciding if a specialized index is needed. Treat physical fulfilment and payment contracts as business requirements, not assumptions.

### Case C exercise
A course portal contains modules, lessons, learner progress and certificates. Compare storing video files in application storage versus object storage with suitable content delivery. Decide how progress is saved, how certificates are generated, and how instructors handle permissions. A background worker may be warranted for slow certificate generation.

### Comparison challenge
For each case, propose the simplest valid design. Draw a context and container diagram, set service targets, document three ADRs, and identify two likely bottlenecks. Explain why a component used in one case may be unnecessary in another. Present a cost range and testing plan, not an unsupported capacity guarantee.

<!-- PAGE -->
# 09 Review and present your system design

### Evaluation rubric for learner and instructor
Score the submitted evidence. This course rubric is a suggested teaching tool, not an industry certification.

| Criterion | Points | Evidence required |
|---|---:|---|
| Business understanding | 15 | Accurate brief, flows and scoped acceptance criteria |
| Architecture decisions | 20 | Simple design, alternatives, ADRs, diagrams |
| Data and API design | 15 | Correct relationships, contracts and invariants |
| Reliability and security | 20 | Failure analysis, authorization tests, recovery plan |
| Implementation quality | 15 | Reproducible local slice and passing tests |
| Performance and cost | 10 | Actual test evidence or clearly labeled plan, modeled costs |
| Communication | 5 | Clear diagram, assumptions, trade-offs and limitations |
| Total | 100 | Mentor review |

### Presentation format for a client or engineer
1. Explain the business problem and the person who benefits.
2. Show the critical user journey and the architecture diagram.
3. Explain why the design is simpler or less expensive than the alternatives under stated assumptions.
4. Present workload scenarios, measured test results and cost estimates with qualifications.
5. Explain failure handling, security, scaling triggers and what is not yet known.
6. Ask for approval on scope, budget, targets and next steps.

### Final verification checklist
- [ ] A working local application can be demonstrated with synthetic data.
- [ ] Requirements, decisions and test evidence are traceable.
- [ ] Performance and service targets are not presented as proven without evidence.
- [ ] Data access, recovery, costs and release approvals have owners and plans.
- [ ] Learner can explain every major component in plain English.

### Study references
Use Book Two for its linked reference guide and pattern catalog, including Martin Fowler, John Ousterhout, C4, Google SRE, Azure and AWS Well-Architected, and OWASP ASVS. Keep this workbook and the AI instructions alongside project-specific documents, not as a replacement for technical verification.
