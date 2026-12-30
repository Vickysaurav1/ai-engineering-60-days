# CareOps Knowledge Assistant — Capstone

A fictional enterprise knowledge assistant for operational policies and workflow documentation. It should retrieve evidence, cite source passages, and optionally run a small number of simulated workflow tools behind explicit human approval.

**Safety boundary:** This is a learning project, not a clinical decision-support system. It must not diagnose, recommend treatment, or process real patient data. Use synthetic/public documents only; do not include PHI, employer secrets, or proprietary code.

## Planned components
- Document ingestion and metadata/provenance.
- Chunking and embedding pipeline.
- Vector/hybrid retrieval and optional reranking.
- LLM response layer with structured output and citations.
- Simulated workflow tools with authorization and approval gates.
- Evaluation dataset and regression tests.
- Tracing, quality, latency, and cost metrics.
- Deployment, threat model, and architecture documentation.

## Acceptance criteria
- Answers cite retrieved evidence or explicitly abstain.
- Retrieval quality is evaluated separately from answer quality.
- Tests cover retrieval failures, prompt injection, authorization boundaries, and tool errors.
- Tool actions are allow-listed, validated, auditable, and approval-gated where appropriate.
- Setup is reproducible; secrets are provided through environment variables/secret management.
- README documents limitations and synthetic-data provenance.
