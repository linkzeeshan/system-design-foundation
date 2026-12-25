# Case studies

Apply the same workflow to different workloads. These examples are proposals, not implemented or benchmarked systems.

| Scenario | Key concern | Candidate baseline |
| --- | --- | --- |
| Appointment booking | Concurrent holds, duplicate requests and availability | Modular API, relational transactions, notification worker if needed |
| Commerce or perfume search | Catalog relevance, paid orders, tenant isolation | Modular API, relational database, built-in search test, hosted payments when required, durable fulfilment state |
| Learning platform | Lesson access, media and certificate generation | Web app, API, relational progress data, object storage for media, worker for slow certificate jobs |

## Assignment for each case
1. Fill the [project brief](../templates/PROJECT_BRIEF_TEMPLATE.md).
2. Draw context, container, sequence, data and deployment views.
3. Estimate traffic, storage, service targets and cost scenarios.
4. Compare two feasible architectures and record decisions.
5. Build one vertical slice locally, including success and failure tests.
6. Measure the result under representative load and state limitations.

Follow the [Practitioner Workbook](../books/practitioner-workbook/System_Design_Practitioner_Workbook.md) for detailed exercises and evaluation.
