# Baseline Assessment — Before Day 1

Answer without looking up solutions. "I don't know" is a useful answer. Do not use AI for the first attempt; this is a diagnostic, not an exam.

## A. JavaScript and TypeScript
1. Explain the event loop, microtasks, and macrotasks. Predict log order for a small Promise/setTimeout example.
2. Explain closures and give one practical use case.
3. Compare `unknown`, `any`, and generics in TypeScript.
4. Model an API response that can be success or error using a discriminated union.
5. How do you prevent stale state or race conditions in asynchronous UI code?

## B. APIs and backend
6. Explain idempotency and why retries can be dangerous without it.
7. When would you choose streaming, a background job, or a synchronous HTTP response?
8. Describe timeouts, retries with backoff, and rate-limit handling.

## C. Python
9. Can you create a virtual environment, install dependencies, define typed functions, and write a basic pytest test?
10. Explain Python async/await at a high level.

## D. AI and LLMs
11. What is a token? Why does token count affect cost and context limits?
12. Explain embeddings and semantic search.
13. What is RAG? What does it solve, and what does it not solve?
14. What is tool calling? Does the model itself execute the tool?
15. Name three ways an LLM application can fail even when the model API returns HTTP 200.

## E. System design and production
16. Sketch a secure enterprise knowledge assistant. Identify components and trust boundaries.
17. How would you evaluate whether a RAG system is improving answer quality?
18. What would you log/trace, and what should never be logged?
19. How would you control latency and model cost?
20. How would you prevent one tenant from retrieving another tenant's documents?

## Self-rating

Rate confidence from 1 (not comfortable) to 5 (can teach and implement):
- JavaScript/TypeScript:
- API/backend:
- Python:
- LLM fundamentals:
- RAG:
- Agents/tool use:
- Testing/evaluation:
- Security/observability:
- System design:

## Submission

Record answers, confidence ratings, and two examples of engineering work you have done recently. Your mentor should use this information to adapt Days 1–7 to your actual strengths and gaps.
