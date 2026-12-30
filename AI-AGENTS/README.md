# AI Agents and Workflows

Store bounded workflow implementations and orchestration notes here.

Topics: workflows vs agents, tool schemas, execution boundaries, MCP, state, planning, budgets, termination, approvals, retries, idempotency, audit logs, and multi-agent trade-offs.

Prefer deterministic workflows where they are sufficient. Treat model-generated tool calls as untrusted proposals: validate authorization and arguments in application code before execution.
