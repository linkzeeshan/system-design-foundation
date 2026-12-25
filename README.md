# System Design Foundation

**Minimum complexity. Minimum cost. Maximum impact.**

A public, practical knowledge base for designing software systems that meet real business needs. Learn the fundamentals, make defensible architectural decisions, build locally with an AI assistant, and verify the result before production. The same process applies to websites, mobile applications, SaaS products, marketplaces, and internal systems.

This project is intended for students, software engineers, architects, technical leads, instructors, small teams, and AI-assisted developers. The architecture evolves with evidence; no single language, cloud, database or design pattern is mandatory.

## Start here

| Your goal | Start with |
| --- | --- |
| Learn system design from scratch | [Book 1: Foundations](books/foundations/System_Design_Foundations.md) |
| Design a production system | [Book 2: Professional Handbook](books/professional-handbook/System_Design_Handbook.md) |
| Practise or teach system design | [Book 3: Practitioner Workbook](books/practitioner-workbook/System_Design_Practitioner_Workbook.md) |
| Start any new software project with AI | [First project prompt](ai-development/prompts/PROJECT_INITIALIZATION.md) + [AI System Design Master](AI_SYSTEM_DESIGN_MASTER.md) |
| Choose a database | [Database Selection Guide](architecture/databases/README.md) |
| Download the original books and templates | [Original package (ZIP)](downloads/System_Design_Complete_Package.zip) |

## One repeatable system design process

```mermaid
flowchart TD
    A["Understand the business and users"] --> B["Agree on scope and service targets"]
    B --> C["Model workload, cost and risks"]
    C --> D["Compare designs and choose the simplest fit"]
    D --> E{"Design approved?"}
    E -- No --> D
    E -- Yes --> F["Build one local end-to-end slice"]
    F --> G["Test correctness, security and capacity"]
    G --> H{"Requirements met?"}
    H -- No --> F
    H -- Yes --> I["Plan release, recovery and monitoring"]
    I --> J["Deploy with authorization"]
    J --> K["Measure, learn and evolve"]
    K --> C
```

The goal is to solve the business problem with the fewest components and the least total cost compatible with the required security, correctness, performance and reliability.

## The books

| Document | Read online | PDF | Editable Word |
| --- | --- | --- | --- |
| System Design Foundations (9 pages) | [Markdown](books/foundations/System_Design_Foundations.md) | [PDF](books/foundations/System_Design_Foundations.pdf) | [DOCX](books/foundations/System_Design_Foundations.docx) |
| System Design Handbook (21 pages) | [Markdown](books/professional-handbook/System_Design_Handbook.md) | [PDF](books/professional-handbook/System_Design_Handbook.pdf) | [DOCX](books/professional-handbook/System_Design_Handbook.docx) |
| System Design Practitioner Workbook (10 pages) | [Markdown](books/practitioner-workbook/System_Design_Practitioner_Workbook.md) | [PDF](books/practitioner-workbook/System_Design_Practitioner_Workbook.pdf) | [DOCX](books/practitioner-workbook/System_Design_Practitioner_Workbook.docx) |
| AI System Design Master (7 pages) | [Markdown](AI_SYSTEM_DESIGN_MASTER.md) | [PDF](ai-development/AI_SYSTEM_DESIGN_MASTER.pdf) | [DOCX](ai-development/AI_SYSTEM_DESIGN_MASTER.docx) |
| Project Brief Template (1 page) | [Markdown](templates/PROJECT_BRIEF_TEMPLATE.md) | [PDF](templates/PROJECT_BRIEF_TEMPLATE.pdf) | [DOCX](templates/PROJECT_BRIEF_TEMPLATE.docx) |

## Start a project with an AI coding assistant

1. Give the assistant the [master instructions](AI_SYSTEM_DESIGN_MASTER.md). If it cannot access GitHub directly, download or paste the Markdown file instead.
2. Fill out the [project brief](templates/PROJECT_BRIEF_TEMPLATE.md) and supply it along with any authorized existing code.
3. Copy and paste the [complete project initialization prompt](ai-development/prompts/PROJECT_INITIALIZATION.md). Review and approve the proposed design before implementation.
4. Keep project-specific decisions and evidence in the project repository; do not share secrets or client data in a public repository.

> Read the System Design Foundation AI master instructions and my project brief. First inspect the existing project, if any. Identify consequential unknowns, estimate workload and costs, and propose the simplest viable architecture, with alternatives, data model, diagrams, security, failure handling and validation criteria. Wait for my design approval. After approval, build a working local vertical slice, test it, record real evidence and continue incrementally. Do not deploy externally, expose customer data or incur costs without authorization.

[Additional prompts](ai-development/prompts/README.md) · [Development workflow](ai-development/workflows/README.md) · [Coding standards](ai-development/coding-standards/README.md)

## Architecture knowledge base

- [Pattern selection and trade-offs](architecture/patterns/README.md)
- [Reusable architecture diagrams](architecture/diagrams/README.md)
- [Architecture, database and scaling decisions](architecture/decision-trees/README.md)
- [Database selection by business and workload](architecture/databases/README.md)
- [Messaging and event-driven architecture: RabbitMQ, Azure Service Bus, Event Grid, Event Hubs](architecture/messaging/README.md)
- [AI architecture: model APIs, RAG, agents and Microsoft Foundry (Azure AI Foundry)](architecture/ai/README.md)
- [Performance, capacity, scalability and reliability](architecture/performance/README.md)
- [Security and privacy by design](architecture/security/README.md)
- [Cloud infrastructure and Azure service selection](architecture/cloud/README.md)
- [Architecture decision record template](templates/ARCHITECTURE_DECISION.md)
- [Production readiness checklist](templates/PRODUCTION_READINESS.md)
- [Case studies](case-studies/README.md)
- [Learning roadmap](learning-roadmap/README.md)
- [Study resources](resources/README.md)

## Contributions and release history

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md). Report errors, propose improvements, and share reproducible benchmarks with their assumptions and limitations. Do not submit confidential material.

## Scope and publication status

The examples and capacity models are illustrative; they are not verified production benchmarks, and no architecture guarantees zero downtime. The AI master is a project instruction baseline, not a guarantee of assistant behavior. Review its outputs and independently validate security, costs, capacity and recovery.

This initial collection is publicly readable. The repository owner has not yet selected a reuse license. Do not assume permission to redistribute or modify the material beyond the rights the owner grants.
