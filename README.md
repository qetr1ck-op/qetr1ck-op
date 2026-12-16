# Hey, I'm Orest

**Engineering Manager / Tech Lead / AI Full Stack Engineer** · Lviv, Ukraine

15 years in software, and I still ship code. I lead two product teams at [ablefy](https://ablefy.io), a commerce and payments platform with EUR 2B+ processed for 80K+ sellers. I joined as a tech lead and grew into the EM role.

These days most of my building is AI: agents, RAG and document extraction in TypeScript and Python. My rule: the model extracts and suggests, code validates and decides. If the data isn't there, the system says "not found".

### What I've shipped

- **Agent delivery pipeline.** 16 specialist agents take an idea through PRD, spec, implementation and verification to a PR. Humans sign off on the plan, DB changes and merge. Median lead time went from 35h to 6.8h, deploys from 5 to 27 a week.
- **[foroom](https://foroom.ai).** Took over a stalled community product after its lead left and got it to public launch in 7 weeks, hands-on, while still running my other team.
- **Payments plumbing.** Partner API with OAuth 2.0 / OIDC, KYC/KYB, and a paid-access sync that survives lost, duplicate and out-of-order webhooks.

### Public code

- **[tutor-diary-rag](https://github.com/qetr1ck-op/tutor-diary-rag)**: RAG and an agent over a handwritten tutor diary. OCR, hybrid search with rerank, a source for every claim. recall@5 of 0.93, against 0.27 for vector search alone.
- **[structured-extraction-service](https://github.com/qetr1ck-op/structured-extraction-service)**: messy Ukrainian notes to validated JSON. 0.89 average accuracy, 100% valid JSON, about $0.18 per 1K docs. Benchmarked against local models.

### How I lead

- Decisions in writing: 15+ decision records, each linked to its PR.
- Hiring end to end: scorecards, interview loops, 30/60/90 onboarding.
- Audits that turn into work: 65 findings on money logic in the frontend became 84 tickets across 6 teams.

### Stack

- **AI engineering:** agents and tool calling, Mastra, MCP servers, Anthropic and OpenAI APIs, Vercel AI SDK, OpenRouter, Ollama (local models), structured output (Pydantic, Zod), Claude Code
- **RAG:** hybrid search (BM25 + vectors, RRF), reranking, embeddings, Qdrant, pgvector, OCR and document ingestion
- **Evals and safety:** golden sets, calibrated LLM judges, eval gates in CI, prompt-injection guardrails, PII masking, token and cost budgets
- **Backend:** Node.js, TypeScript, NestJS, tRPC, Prisma, Python, FastAPI
- **Frontend:** React, Next.js, Angular, Vue
- **Data and infra:** Postgres, Redis, Inngest, Docker, AWS (Solutions Architect Associate, AI Practitioner), Vercel
- **Observability:** OpenTelemetry, Sentry, Prometheus metrics, LLM tracing (tokens, cost, latency), alerting
- **Testing:** Playwright, Cypress, Vitest, k6

### Connect

[LinkedIn](https://www.linkedin.com/in/orestprystayko) · [X](https://x.com/oprystaiko) · [Email](mailto:orestprustayko@gmail.com)

### Stats

[![GitHub Streak](https://streak-stats.demolab.com?user=qetr1ck-op&theme=onedark&date_format=M%20j%5B%2C%20Y%5D)](https://git.io/streak-stats)

[![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=qetr1ck-op&layout=compact&theme=onedark)](https://github.com/anuraghazra/github-readme-stats)
