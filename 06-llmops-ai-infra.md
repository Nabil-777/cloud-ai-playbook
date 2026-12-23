# 06 - LLMOps & Cloud-Native AI Cheat-Sheet

## Production AI Checklist
- **Retrieval (RAG):** Hybrid search (BM25 + vector), reranking, role-based access filtering, source citations, refusal on weak evidence
- **Evaluation:** Golden dataset (30+ test cases), regression checks in CI, faithfulness & latency tracking
- **Serving & Cost:** vLLM / Ollama self-hosting vs hosted APIs, token/cost logging, caching, rate limits, prompt injection guardrails
- **Agents & Tooling:** MCP servers, deterministic workflows, n8n/LangGraph retries & observability

## Benchmarks & Notes (From AI Playgrounds)
- *(Record tokens/sec, latency, and cost comparisons here)*
