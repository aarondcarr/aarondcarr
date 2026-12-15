# Aaron Carrasco

**Hands-on CTO & AI Platform Architect** at APX Stream · San Antonio, TX (Remote / Hybrid)

Building **evidence-gated AI agent systems**, distributed fintech infrastructure, and modern TypeScript & .NET platforms serving **130+ institutional asset managers** across **7,600+ production commits**.

- **Website:** [aaroncarrasco.com](https://aaroncarrasco.com)
- **Living XP Ledger (Technical + ELI5):** [aaroncarrasco.com/xp/](https://aaroncarrasco.com/xp/)
- **LinkedIn:** [linkedin.com/in/aaron-carrasco210](https://www.linkedin.com/in/aaron-carrasco210/)
- **Direct:** [aaron@aaroncarrasco.com](mailto:aaron@aaroncarrasco.com) · [Book 30 min](https://calendly.com/aaron-aaroncarrasco/30min)

---

### Selected Production Architecture

| System | Scope & Verified Outcomes |
| :--- | :--- |
| **Governed Multi-Agent Runtime** | Python · LangGraph · Streamable HTTP MCP · RFC 8693 / EdDSA scoped agent tokens · offline freeze-and-replay evals & 3-level kill switches · 15+ approved PRs/wk, 0 post-merge defects |
| **TypeScript Platform & Identity** | Node 22 · Next.js 16 · PostgreSQL 17 · greenfield OIDC, WebAuthn passkeys, SAML 2.0 / SCIM 2.0, and Zanzibar-lite ReBAC · differential-verified Python-to-TS cutover |
| **AI DDQ & RFP Answer Engine** | Hybrid lexical-vector RAG · cross-encoder reranking · cost-tiered LLM routing · 90.8% F1 accuracy, 62% lower latency, 40+ hours saved per RFP cycle |
| **Distributed Automation Fleet** | C# / .NET 8→10 · TypeScript / Playwright · Azure · 120k+ jobs/month across 50+ workers (30% → 90%+ utilization) and 60+ external financial portals |

---

### Query My Living Engineering XP over MCP

My site exposes a live, strictly public-safe **Model Context Protocol (MCP)** server backed by Cloudflare D1 + Workers AI hybrid semantic search (supporting both `technical` and `eli5` explanations):

```json
{
  "mcpServers": {
    "aaroncarrasco-xp": {
      "url": "https://aaroncarrasco.com/mcp"
    }
  }
}
```

Or read the static machine index at [aaroncarrasco.com/llms.txt](https://aaroncarrasco.com/llms.txt).

---

### Core Stack

- **AI & Agents:** LangGraph, Model Context Protocol (MCP), OpenAI & Claude (Azure Foundry), Hybrid RAG, Offline Replay Evals, Guardrails & Kill Switches
- **Languages & Web:** TypeScript, Python (FastAPI), C# / .NET 8–10, Node 22, Next.js 16, React, Astro, Playwright
- **Identity & Security:** OIDC, Zanzibar-lite ReBAC, WebAuthn Passkeys, SAML 2.0, SCIM 2.0, EdDSA / ES256 JWTs, SOC 2 & NIST SP 800-171 readiness
- **Cloud & Data:** Microsoft Azure (Container Apps, Bicep IaC, Key Vault, Service Bus), Cloudflare Workers + D1 + Workers AI, PostgreSQL 17, SQL Server, Redis
