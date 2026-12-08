# Hi, I'm Pavan 👋

**Enterprise AI deployment leader who still ships code.** I take LLM apps and autonomous agents from pilot to production inside large organizations: redesign the workflow, wire agents into the systems of record, put guardrails and evals in before launch, and measure the business result.

AI/ML leader at **Walmart (Sam's Club)**, shipping production AI across retail operations
Also building **Bestie Labs Inc.** (Founder, Bestie: a consumer AI app that scores ingredient safety for cosmetics, food and beverage)
Frisco, TX (Dallas area) · Organizer, **Dallas Claude Community** monthly meetup

---

## Selected impact

| Initiative | What I did | Scale / outcome |
|---|---|---|
| **SNAP eligibility (Sam's Club / Walmart)** | AI reads product label images; Claude extracts, Gemini validates, an AI rules engine decides eligibility | ~12,000 items across 5 states |
| **ADA accessibility (Sam's Club / Walmart)** | MCP server and client over the Sam's Club data lake; OCR + chain-of-thought; Claude primary, Gemini validator; Postgres, TypeScript/FastAPI | ~30,000 items; delivered in 2 to 3 months vs a 6 to 9 month estimate |
| **Sam's-to-Walmart catalog merge** | Designed the integration pattern and roadmap | 200+ downstream systems moving over four quarters |
| **AI enablement** | Trained PMs and engineering leaders on applied AI | 40+ leaders |
| **Reusable patterns** | Primary/secondary LLM validation (Claude extracts, Gemini validates) and MCP over the data lake, adopted across teams | Reusable across teams |

---

## How I deploy AI

A short playbook grounded in the work above and in the builds below:

1. **Baseline first.** Agree on the metric with the business (cycle time, cost to serve, error rate, revenue) and measure the manual baseline before building.
2. **Redesign the workflow, not just the task.** Map the end-to-end flow and the systems of record it touches, then decide where agents act and where people stay in control.
3. **Risk-tiered autonomy.** Low-risk steps run autonomously; higher-risk steps are supervised or held for human approval. (Yuno models this as `autonomous` / `supervised` / `manual` per agent.)
4. **Guardrails and eval gates from day one.** Access controls, data protection, audit logging, fallbacks, and a golden-set eval gate that blocks regressions in CI. (Clinical Co-Pilot ships a 50-case eval gate; YourAI uses a pre-call PII leak gate.)
5. **Validate twice.** A primary model produces, a second model or deterministic verifier checks (SNAP, ADA, Clinical Co-Pilot verifier).
6. **Operate what ships.** Monitoring, tracing, cost caps, and regression replay after every deploy.
7. **Hand off and leave teams self-sufficient.** Document the pattern as a playbook and train the business and engineering teams (40+ leaders trained).

---

## Featured projects

| Project | What it proves | Links |
|---|---|---|
| **Briefly** | Invitation-only AI advisor in production. A leader asks a plain question on AI, transformation or running the business and gets an executive summary, actions by level, a 15/30/45-day plan with owners for large and small companies, and a ready-to-use template (Word/PDF). **Who it benefits:** C-suite leaders get a decision-ready answer in minutes; VPs and directors get a plan their teams can run; chiefs of staff get the owners, cadence and template to drive it. Grounded in ~1,570 insight cards from 320 sources across 24 themes, embedded locally; Claude writes the plan from that grounding, with a rule-based fallback. Closed by design: admin-created accounts, per-user rate limits with auto-block, bot refusal, and allowlisted responses so no source text reaches users. Docker on Railway. | Private · invitation-only |
| **Clinical Co-Pilot** | Multi-agent clinical assistant that verifies every claim against its source. FHIR R4 data path, RBAC, MFA, audit log, per-user token budget. CI runs 398 tests and a PR-blocking 50-case eval gate. | [repo: AgentForge](https://github.com/pavankomateedi/AgentForge) · [live](https://web-production-6259a.up.railway.app/) · [demo video](https://www.loom.com/share/da660a1e036e424aa3d2ef4353ff1c00) |
| **AgentForge** | Five-agent adversarial evaluation platform (orchestrator, red team, judge, documentation, regression) with hard cost ceilings, human approval for critical findings, and nightly regression replay. | [repo: Adversarial-AI-Security-Platform](https://github.com/pavankomateedi/Adversarial-AI-Security-Platform) |
| **Yuno** | Agent orchestration platform: configurable agents, multi-agent workflows with feedback loops, durable and resumable LangGraph engine, per-agent autonomy tiers, human approval gates, live monitoring. AWS Terraform. | [repo](https://github.com/pavankomateedi/yuno-orchestration) |
| **Secure Context Pipeline (YourAI)** | PII/PHI obfuscation layer so sensitive documents can be sent to external LLMs: detect, obfuscate, leak gate, LLM, restore. Per-session encrypted vault, audit log with token ids only. Deployed on AWS ECS Fargate. | [repo](https://github.com/pavankomateedi/YourAI) |
| **SalesFlow AI** | Eval-first autonomous voice sales agent: deterministic decisioning core, golden set as executable spec, escalation to humans on high-stakes pricing, A/B loop that promotes only on statistical significance. | [repo](https://github.com/pavankomateedi/salesflow-ai) |
| **AI Interpreter Workbench (Boostlingo)** | Voice translation agent benchmarking OpenAI Realtime vs a streaming STT, Claude translation, TTS cascade, with per-stage latency observability and eval baselines. Deployed on AWS Elastic Beanstalk. | [repo](https://github.com/pavankomateedi/ai-interpreter-workbench) |

Built during the **Gauntlet AI AI Engineering Fellowship** (Austin, Jun to Aug 2026), an intensive agentic AI program working through ~15 startup problems with partners such as GoFundMe, Carvana, and Peak6.

---

## Tech stack

- **LLMs and agents:** Claude, Gemini, OpenAI; tool use; multi-agent orchestration (LangGraph); MCP servers and clients; hybrid RAG (BM25 + dense + rerank)
- **Evaluation and safety:** golden-set eval gates in CI, deterministic verifiers, primary/secondary LLM validation, red-teaming, PII leak gates, RBAC, audit logging
- **Observability and cost:** Langfuse, Prometheus, structured logs, per-user token budgets, per-campaign cost ceilings
- **Platform:** Python (FastAPI), TypeScript (Fastify, React), Postgres, Docker, Terraform, AWS (ECS Fargate, Elastic Beanstalk), Railway

---

## Background

- **Sam's Club (Walmart)**, Principal Technical Program Manager, AI/ML (Oct 2023 to May 2026)
- **Bestie Labs Inc.**, Founder
- **Gauntlet AI**, AI Engineering Fellow (Jun to Aug 2026)

**Previous organizations**

| Organization | Role | Years |
|---|---|---|
| **Sam's Club (Walmart)** | Principal Cloud Program Manager | 2018 to 2022 |
| **Walmart** | Senior Product Manager, Technology | 2016 to 2018 |
| **BP** | Senior Project Manager | 2011 to 2015 |
| **Accenture** | Senior Software Engineer / Data Scientist | 2003 to 2010 |

---

## Get in touch

- LinkedIn: [linkedin.com/in/pavan-komateedi](https://www.linkedin.com/in/pavan-komateedi/)

