# AI-enabled software architecture

Distinguish **AI as a development assistant** from **AI as a feature of your product**. A coding assistant can help build any application. A production AI platform is needed only when the product has an explicit AI use case with measurable value, suitable data and a tolerable risk/cost profile.

## Select the simplest technique

| Business requirement | Evaluate first | When to extend |
| --- | --- | --- |
| Strict business rules, billing, permissions | Deterministic code, constraints, workflow rules | Do not let a language model decide authoritative financial or access control state. |
| Basic structured search and filtering | DB indexes, full-text search | Add semantic search if relevance testing shows a need. |
| Recommendations | Rules, popularity, similarity or ranking | Compare ML/model approaches on a real relevance dataset. |
| Text summarization, extraction or draft responses | Model API with constrained input/output | Use schema validation, human review for high-impact outputs and a non-AI fallback. |
| Answers grounded in a private knowledge base | Retrieval-augmented generation (RAG) | Retrieve authorized passages, cite sources, test faithfulness and freshness. |
| Repeated multi-step task | Deterministic orchestrator with narrow model calls | Use an agent only when adaptive tool selection materially improves outcomes. |
| Enterprise Azure AI applications/agents | Microsoft Foundry (formerly Azure AI Foundry) | Evaluate catalog, deployment options, evaluations, observability, identity, networking and cost. |
| Specialized ML training and prediction | Appropriate ML platform or managed service | Evaluate model quality, drift, training data, latency and cost. |

## When to use Azure AI Foundry / Microsoft Foundry

It is a managed Azure platform for model/agent applications, with deployment options, model catalog, evaluations, tracing and governance. Consider it when you have a real product-AI feature and Azure alignment, especially when central model management, identity, operational controls and evaluation reduce custom infrastructure. Do not assume every model, agent feature or guardrail is supported in every region, pricing tier or deployment mode. Consult current official documentation.

Compare a simple model API, Foundry-managed model/agent functionality, an existing approved model service, and a non-AI design. For most applications, start with a small deterministic application plus a clearly isolated AI module rather than an agent coordinating the entire system.

```mermaid
flowchart LR
    U["Authorized user"] --> A["Application/API"]
    A --> P["Policy, tenant and quota checks"]
    P --> R["Optional authorized retrieval"]
    R --> D[("Approved knowledge / search index")]
    P --> M["Foundry or approved model endpoint"]
    R --> M
    M --> V["Validate output / sources"]
    V --> A
    V -. "approval for sensitive action" .-> H["Authorized human"]
```

## Design and safety gates

- Define allowed actions, prohibited actions, model role, expected quality and a fallback (e.g. manual search).
- Use least-privilege identities. Keep secrets outside prompts. Apply server-side authorization to each read/action and retrieval result; a model must not grant permissions or bypass tenant isolation.
- Treat user input, documents, web results and tool responses as untrusted content, not instructions. Test prompt injection and data leakage; use constrained tools, allowlists and explicit approval for material actions. Guardrails reduce risk but are not a guarantee.
- Define data minimization, retention, permitted data locations, provider processing terms and audit controls. Avoid logging secrets, unrestricted prompts or confidential documents.
- Use structured output validation, source grounding, timeouts, token/rate limits, bounded retries, circuit breakers and quota controls. Route unsupported requests to a safe fallback.
- Evaluate on representative and adversarial examples. Measure task correctness, groundedness, harmful or unauthorized responses, leakage, latency, throughput and cost. Include human evaluation where appropriate. Record actual test results.
- Version prompts, model configurations, retrieval/index pipeline and evaluation datasets; regression-test changes and plan rollback. Require owner approval for external writes, costly operations or irreversible changes.

## Cost and capacity example

Monthly inference cost estimate = input tokens / 1,000,000 × quoted input price + output tokens / 1,000,000 × quoted output price, plus embedding, search, tool, storage, network, and operations fees if applicable. Actual service pricing and units vary; use current approved quotes and region. Include peak request/token limits, model latency and failure rates in capacity tests.

## Example: fragrance finder

Start with structured product attributes and filters. If semantic vocabulary (e.g. "soft woody fragrance for evenings") is shown to improve discovery, add a grounded search/recommendation feature backed by the approved catalog, not unrestricted model invention. Keep availability, price and order state in the transactional system. Return product citations/identifiers, validate results against current stock, and keep fulfillment and payments deterministic.

## Sources

- [Microsoft Foundry overview](https://learn.microsoft.com/en-us/azure/ai-foundry/what-is-ai-foundry)
- [Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)
- [Generative AI evaluation and observability](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/evaluation-approach-gen-ai)
- [Foundry guardrails and controls](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview)
- [Input, context and retrieval hygiene](https://learn.microsoft.com/en-us/security/zero-trust/catalog-ai-defense-capabilities/input-context-retrieval-hygiene)
