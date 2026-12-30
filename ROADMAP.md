# 60-Day AI Engineering Roadmap

A hands-on progression for an experienced full-stack engineer (7.5 years; frontend-specialized) moving into production AI engineering. Target: durable skills and sound engineering judgment for 2027 and beyond—not chasing every new framework.

## Guiding priorities

**Must master:** JavaScript/TypeScript and API fundamentals, Python for AI workflows, async execution, LLM behavior, tokens/context, embeddings, retrieval, tool calling, evaluation, security, observability, reliability, and system design.

**Build practical fluency:** model APIs/SDKs, structured output, vector and hybrid retrieval, orchestration, MCP, deployment, tracing, and cost/latency optimization.

**Monitor rather than over-invest:** fast-changing agent frameworks, multi-agent patterns, model-specific features, and emerging serving stacks. Learn the underlying patterns first; verify current APIs against official documentation before using them.

## Eight phases

| Days | Phase | Focus | Evidence / deliverable |
|---|---|---|---|
| 1–7 | Engineering foundation | JS/TS refresh, async, APIs, Python, debugging, testing, system design | Baseline report + small service |
| 8–14 | AI and LLM foundations | AI/ML distinctions, neural networks conceptually, transformers, tokens, embeddings, inference | Concept map + model behavior experiments |
| 15–21 | LLM application engineering | APIs, prompt design, structured outputs, tool calling, streaming, state | Typed LLM-backed application |
| 22–28 | RAG and knowledge systems | ingestion, chunking, embeddings, vector/hybrid retrieval, reranking, citations, evaluation | Knowledge assistant v1 |
| 29–35 | Agents and orchestration | workflows vs agents, tools, MCP, state, bounded planning, approvals, recovery | Safe tool-using workflow |
| 36–42 | Production AI | evals, tests, guardrails, tracing, privacy, security, reliability, cost | Evaluation + observability suite |
| 43–49 | Enterprise AI architecture | cloud, queues, gateways, identity, governance, healthcare-aware design | Architecture review + deployment |
| 50–60 | Capstone | design, build, evaluate, secure, deploy, document, demo | Portfolio-ready capstone |

## Daily session (60–90 minutes)

1. Objective and practical relevance (5 min).
2. First-principles explanation and analogy (10–15 min).
3. Internals, trade-offs, limitations, and misconceptions (10–15 min).
4. Guided implementation (20–30 min).
5. Independent challenge (10–15 min).
6. Knowledge check and spaced recall (5–10 min).
7. Update the progress log and commit evidence (5 min).

Do not just read a solution. Predict behavior, implement, test, debug, explain in your own words, then compare with mentor feedback.

## Day-by-day syllabus

### Phase 1 — Engineering foundation (Days 1–7)
1. Baseline diagnostic: JavaScript/TypeScript, APIs, Python, AI basics, system design; identify real gaps.
2. JavaScript execution model: scope, closures, objects, prototypes, modules, immutability.
3. Async engineering: promises, event loop, microtasks, concurrency, cancellation, timeouts, retries.
4. TypeScript boundaries: narrowing, generics, discriminated unions, runtime validation.
5. HTTP/API engineering: REST, status codes, auth concepts, pagination, rate limits, streaming.
6. Python essentials: environments, typing, data structures, async basics, tests.
7. Debugging, testing, data structures, and a small service design review; weekly checkpoint.

### Phase 2 — AI and LLM foundations (Days 8–14)
8. AI vs ML vs deep learning vs generative AI: what an AI engineer actually needs.
9. Neural network and training/inference intuition: parameters, loss, gradient descent conceptually.
10. Transformer architecture and attention intuition: how context is processed.
11. Tokenization, context windows, embeddings, vector similarity.
12. Inference controls: temperature, sampling, output limits, latency, nondeterminism.
13. Model selection: capability, context, cost, speed, privacy, deployment constraints.
14. Model behavior lab and weekly checkpoint.

### Phase 3 — LLM application engineering (Days 15–21)
15. LLM APIs and SDKs: request/response lifecycle, configuration, secrets, error handling.
16. Prompt design: instructions, context, examples, constraints, prompt-injection awareness.
17. Structured outputs: schemas, parsing, validation, failure/repair strategies.
18. Tool/function calling: model proposes; application validates and executes.
19. Streaming UX: partial output, cancellation, backpressure, error states.
20. Conversation state: persistence, context assembly, memory boundaries.
21. Build a typed LLM-backed application; weekly checkpoint.

### Phase 4 — RAG and knowledge systems (Days 22–28)
22. RAG architecture, data flow, limitations, and when not to use it.
23. Document ingestion: parsing, normalization, metadata, provenance.
24. Chunking and embeddings: strategies and retrieval experiments.
25. Vector stores and similarity search: filters, indexes, lifecycle, trade-offs.
26. Hybrid retrieval, query rewriting, reranking, multi-stage retrieval.
27. Grounded generation, citations, abstention, access control, retrieval evaluation.
28. Build and evaluate enterprise knowledge assistant v1; weekly checkpoint.

### Phase 5 — Agents and orchestration (Days 29–35)
29. Workflow vs agent: autonomy boundaries, deterministic steps, decision points.
30. Safe tool execution: schemas, validation, least privilege, bounded side effects.
31. MCP concepts: hosts, clients, servers, tools/resources/prompts, trust boundaries.
32. Agent state, planning, bounded loops, budgets, termination criteria.
33. Human approval, retries, idempotency, compensation, recovery.
34. Multi-agent patterns and coordination/cost/latency/reliability trade-offs.
35. Build a bounded tool-using workflow; weekly checkpoint.

### Phase 6 — Production AI (Days 36–42)
36. Evaluation fundamentals: test cases, golden datasets, rubrics, human review.
37. RAG evaluation: retrieval metrics, groundedness, relevance, correctness.
38. LLM application testing: unit, integration, contract, regression, adversarial tests.
39. Guardrails and safety: validation, prompt injection, unsafe tool calls.
40. Observability: traces, spans, token usage, latency, failures, quality signals.
41. Reliability and economics: caching, rate limits, retries, fallbacks, budgets, SLOs.
42. Security/privacy review and production-readiness checkpoint.

### Phase 7 — Enterprise AI architecture (Days 43–49)
43. Reference architecture: frontend, API, model gateway, retrieval, tools, data stores.
44. Identity and authorization: user-scoped retrieval, tenant isolation, secrets, audit logs.
45. Cloud deployment: containers, queues, workers, asynchronous jobs.
46. Governance: data classification, retention, auditability, vendor/model risk.
47. Healthcare context: synthetic operational workflows, FHIR concepts, HIPAA-aware design.
48. Architecture trade-offs: build vs buy, model routing, portability, resilience.
49. Architecture review and deployment milestone; weekly checkpoint.

### Phase 8 — Capstone (Days 50–60)
50. Define capstone scope, personas, requirements, success metrics, and threat model.
51. Design architecture, data contracts, API boundaries, and ADRs.
52. Implement ingestion and retrieval pipeline.
53. Implement LLM response layer, structured output, and grounded citations.
54. Implement safe tools/workflow with authorization and human approval.
55. Add evaluation datasets and automated regression tests.
56. Add observability, privacy controls, security checks, and cost tracking.
57. Deploy with synthetic/public data; document setup and limitations.
58. Review performance, failure modes, answer quality, and security.
59. Prepare demo, architecture walkthrough, and senior-level interview defense.
60. Final practical assessment, retrospective, gap analysis, and 90-day next plan.

## Weekly gates

- **Day 7:** Explain async code, API behavior, basic typing, testing, and debugging choices.
- **Day 14:** Explain tokens, embeddings, transformer/attention intuition, and inference trade-offs.
- **Day 21:** Build a typed LLM app and validate structured output.
- **Day 28:** Build and measure a basic RAG pipeline; diagnose retrieval failure modes.
- **Day 35:** Implement a bounded tool workflow with approval and recovery.
- **Day 42:** Evaluate, test, observe, secure, and optimize an AI app.
- **Day 49:** Defend enterprise architecture and healthcare-aware privacy boundaries.
- **Day 60:** Demo and defend a production-minded AI application.

## Capstone suggestion: CareOps Knowledge Assistant

Build a synthetic-data assistant for fictional enterprise operational policies and workflows. It retrieves evidence, cites source passages, and can invoke a small set of simulated workflow tools with explicit approval.

It is **not** a clinical decision-support system and must not offer diagnosis or treatment advice. Never use real patient data, PHI, employer secrets, or proprietary code.

## Adaptation rule

Repair weak prerequisites with a targeted mini-lesson and retest. Do not restart the whole course for a minor gap. Track evidence of competence, not just attendance or lesson completion.
