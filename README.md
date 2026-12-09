<!--
Profile settings to apply alongside this README (Settings > Public profile):
- Company: Ex-Walmart · Gauntlet AI
- Bio: Engineering and AI platform leader. Ex-Walmart, now building agentic AI at Gauntlet AI. I take enterprise AI from pilot to production.
- Location: leave unchanged
-->

# Pavan Komateedi

Engineering and AI platform leader · Ex-Walmart · Gauntlet AI

**I lead enterprise AI and platform programs, and I still ship the code.**

20 years taking large systems from legacy to production: cloud platforms, catalog and data architecture, and now agentic AI. At Sam's Club (Walmart) I was Distinguished Technical Program Manager, AI/ML, owning architecture and delivery behind an ~$80B merchandising business across 50+ engineering and product teams. Today I'm doing AI development and research at Gauntlet AI, building production-grade agentic systems hands-on.

Founder, Dallas Claude Community · [LinkedIn](https://www.linkedin.com/in/pavan-komateedi/)

---

## Impact at scale

| Program | What I owned | Result |
| --- | --- | --- |
| **Membership on Cloud** (Sam's Club) | Architected the move of a 35-year-old mainframe (28M members, ~120 consuming apps) to Azure: Cosmos DB, 180 microservices behind APIM, dual-run cutover | Club lookups 1-2s to 200ms, online 400ms to 20ms, 8 to 700+ TPS; mainframe retired; baseline for Walmart+ membership |
| **Catalog unification** (Sam's Club to Walmart) | Scoped the MVP to 8 of 40 platform tiers, set one integration pattern (APIs + Kafka), sequenced the cutover | 200+ downstream systems moved in four quarters; data accuracy 70% to 99.5% |
| **SNAP state eligibility** | AI reads product labels: one model extracts, a second validates, only full agreement ships; aligned Legal and execs | Live on deadline in 5 states, ~$400M revenue protected, ~95% to 99% accuracy, ~$600 model cost |
| **ADA accessibility** | Custom MCP server over the data lake, three models with a judge, merchant review screen | ~30,000 items in 2-3 months vs a 6-9 month estimate; MCP server reused across teams |
| **AI adoption** | Built the 30-use-case catalog AI roadmap; trained PMs and engineering leaders | 40+ leaders trained, 350+ hours saved a quarter |

## How I take AI to production

1. **Baseline first.** Agree the business metric and measure the manual process before building anything.
2. **Redesign the workflow, not just the task.** Decide where agents act and where people stay in control.
3. **Tier the autonomy.** Low-risk steps run on their own; high-risk steps wait for a human.
4. **Gate on evals from day one.** A golden set blocks regressions in CI, before launch, not after.
5. **Validate twice.** A primary model produces; a second model or a deterministic check verifies.
6. **Operate it and hand it off.** Monitoring, cost caps and regression replay, then a playbook the team can run without me.

## What I've built

| Project | What it shows | Repo |
| --- | --- | --- |
| **Clinical Co-Pilot** | Multi-agent clinical assistant that checks every claim against its source. FHIR R4, RBAC, audit log, 398 tests and a PR-blocking 50-case eval gate | [AgentForge](https://github.com/pavankomateedi/AgentForge) |
| **AgentForge** | Five-agent red team that attacks AI systems, writes CVE-style reports, and replays every confirmed exploit on each deploy | [Adversarial-AI-Security-Platform](https://github.com/pavankomateedi/Adversarial-AI-Security-Platform) |
| **Yuno** | Durable, resumable LangGraph orchestration with per-agent autonomy tiers and human approval gates. AWS, Terraform | [yuno-orchestration](https://github.com/pavankomateedi/yuno-orchestration) |
| **Secure Context Pipeline** | Masks PII/PHI before documents reach an external LLM; encrypted per-session vault and leak gate. 0 leaks in 100 runs | [YourAI](https://github.com/pavankomateedi/YourAI) |
| **SalesFlow AI** | Eval-first voice sales agent; changes ship only when an A/B test is statistically significant | [salesflow-ai](https://github.com/pavankomateedi/salesflow-ai) |
| **TPM agents** | Agents for scoping, dependencies, risk and status reporting, with eval scenarios | [TPM-Skills](https://github.com/pavankomateedi/TPM-Skills) |
| **Enterprise AI playbook** | The deployment patterns above, written up for teams to reuse | [enterprise-ai-deployment-playbook](https://github.com/pavankomateedi/enterprise-ai-deployment-playbook) |

Most of these were built at Gauntlet AI's AI Engineering Fellowship, solving ~15 problems for partners such as GoFundMe, Carvana and Peak6.

## Stack

**Agents and LLMs:** Claude, GPT, Gemini, LangGraph, MCP servers and clients, hybrid RAG
**Quality and safety:** golden-set eval gates in CI, LLM-as-judge, red-teaming, PII leak gates, RBAC, audit logging
**Platform:** Python (FastAPI), TypeScript, Postgres, Docker, Terraform, AWS, Azure (Cosmos DB, APIM), Kafka

## Background

| Organization | Role | Years |
| --- | --- | --- |
| Gauntlet AI | AI Engineering Fellow: AI development and research | 2026 to present |
| Sam's Club (Walmart) | Distinguished Technical Program Manager, AI/ML, Merchandising | 2023 to 2026 |
| Sam's Club (Walmart) | Principal Cloud Program Manager | 2018 to 2022 |
| Walmart | Senior Product Manager, Technology | 2016 to 2018 |
| BP | Senior Project Manager | 2010 to 2015 |
| Accenture | Senior Software Engineer / Data Scientist | 2003 to 2010 |

Anthropic Claude Certified Architect · PMP · MBA · Certified Chief of Staff

**Open to:** engineering leadership, principal TPM and AI platform roles. [Let's talk on LinkedIn.](https://www.linkedin.com/in/pavan-komateedi/)
