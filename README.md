# AI Engineering Portfolio

**Seven production-grade, zero-runtime-dependency TypeScript libraries covering the full lifecycle of building reliable LLM applications — from streaming raw tokens to governing tool calls.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Every repository in this collection is built to the same engineering standard:

- **TypeScript strict mode**, compiled to ESM, targeting Node.js ≥ 20
- **Zero runtime dependencies** — pure TypeScript on native Node APIs (heavyweight libraries appear only as optional peer dependencies)
- **Property-based and unit testing** with vitest and fast-check, wired to hard coverage gates in CI
- **Provider-neutral design** — OpenAI, Anthropic and Gemini are adapted behind small interfaces, never hard-wired
- **Documented decisions** — each repo ships an ARCHITECTURE / DECISIONS write-up, a CHANGELOG, runnable examples and a GitHub Actions pipeline

## The libraries

| Repository | What it solves | Highlights |
| --- | --- | --- |
| [strictstream](https://github.com/dev-javadmaleki-code/strictstream) | Turns fragmented streaming LLM responses into validated, typed **partial objects** — without waiting for the full response | Character-level incremental JSON parser, SSE adapters for OpenAI / Anthropic / Gemini / generic sources, Zod + Standard Schema validation, bounded stream repair, backpressure and cancellation. 202 tests. |
| [hybrid-retrieval-engine](https://github.com/dev-javadmaleki-code/hybrid-retrieval-engine) | Local-first hybrid retrieval combining lexical and semantic search | BM25 scorer, vector search, reciprocal-rank fusion, SQLite persistence, markdown / PDF / text ingestion adapters, pluggable embeddings and rerankers, CLI. 279 tests. |
| [retrieval-eval](https://github.com/dev-javadmaleki-code/retrieval-eval) | Deterministic measurement of retrieval quality | Recall@K, Precision@K, MRR, NDCG, MAP, bootstrap confidence intervals, metric deltas with significance, and a CLI quality gate that fails CI on regressions. 291 tests. |
| [llm-resilience](https://github.com/dev-javadmaleki-code/llm-resilience) | Keeps LLM calls alive under real-world failure | Weighted multi-provider routing, retry with jittered backoff, circuit breakers, concurrency limits and budgets, timeout enforcement, automatic failover, OpenAI / Anthropic / Gemini adapters and the createReliableClient orchestrator. 254 tests. |
| [genai-otel-kit](https://github.com/dev-javadmaleki-code/genai-otel-kit) | Observability for GenAI workloads | OpenTelemetry-compatible spans with GenAI semantic attributes, TTFT and streaming metrics, token-cost tracking, privacy-aware redaction before telemetry leaves the process. 160 tests. |
| [toolgate](https://github.com/dev-javadmaleki-code/toolgate) | Security runtime for AI agent tool calls | Policy engine, taint tracking across arguments, human approval gates, egress control and an append-only audit journal. 168 tests. |
| [ai-engineering-portfolio](https://github.com/dev-javadmaleki-code/ai-engineering-portfolio) | This index | Cross-links, conventions and the architecture story that ties the six libraries together. |

## How the pieces fit together

The repositories are independent packages, but they were designed as the layers of one production stack:

1. **Transport & parsing** — `strictstream` consumes provider event streams and yields validated partial objects while the response is still in flight, so UIs can render incrementally instead of blocking on the final token.
2. **Reliability** — every outbound model call goes through `llm-resilience`, which routes across providers, retries transient failures, trips circuit breakers on sustained errors and fails over before the user notices.
3. **Knowledge** — documents flow through `hybrid-retrieval-engine` (chunking, BM25 + vector retrieval, RRF fusion); `retrieval-eval` measures whether changes actually improved quality and gates merges in CI.
4. **Safety** — tool calls proposed by the model are inspected by `toolgate` before execution: policy checks, taint propagation from untrusted model output, approval gates for sensitive operations, egress allowlists and a tamper-evident audit trail.
5. **Telemetry** — `genai-otel-kit` instruments the whole chain with OTel-compatible spans, TTFT/throughput metrics and cost accounting, redacting sensitive content before export.

## Repository conventions

All repositories share one toolchain and one quality bar, so any of them can be picked up in minutes:

- `npm ci && npm test` reproduces the full suite locally; `npm run build` emits ESM via tsup.
- CI (GitHub Actions) runs lint, typecheck, tests and the coverage gate on every push and pull request.
- Coverage gates are enforced in `vitest.config.ts` and fail the build when thresholds are missed.
- Semantic versioning starting at `0.1.0`; conventional commits; MIT licensed, © 2026 dev-javadmaleki-code.

## License

MIT — see [LICENSE](LICENSE).
