# Legallas Wiki

> **Brand Decision 147 ([`Colorado-Startups/brand@v5.10.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.10.0)):** Legallas is an AI-powered Hero Agent for legal work, not a lawyer or law firm. Using it creates no attorney-client relationship. AI can be wrong. Have your own lawyer review before you sign, file or rely on anything.

```mermaid
flowchart LR
  U["Founder / Guest"] --> CF["Cloudflare Access + WAF"]
  CF --> W["Cloudflare Worker Room (TypeScript / Astro)"]
  W --> D["D1 + R2 + KV + AI Search"]
  W --> MCP["Remote MCP (/mcp)"]
  MCP --> HUB["Client configuration and handoff"]
```

## Live sources

| What | Where |
|---|---|
| Features and refactors | [Project 6](https://github.com/orgs/Colorado-Startups/projects/6) |
| Bugs and bounded fixes | [Issues](https://github.com/Colorado-Startups/legallas/issues) |
| Product boundaries | [Product guide](https://github.com/Colorado-Startups/legallas/blob/main/docs/product.md) |
| AI setup | [Connector guides](https://github.com/Colorado-Startups/legallas/tree/main/web/connect) |

## Wiki Navigation

| Page | Focus |
|---|---|
| [[Architecture]] | Worker runtime, bindings and routes |
| [[Chambers-Atelier]] | Pure Light 3D Chambers UI, interactive workflows, and visual-first UX |
| [[Desktop-AI-MCP-Sync]] | Client configuration, handoff and loopback OAuth |
| [[Startup-Formation]] | Incorporation, 83(b) election rules, entity checklists, founder grants |
| [[Rooms-and-Litigation]] | Investor Raise rooms, Dispute / Litigation rooms, privilege barriers |
| [[Guardrails-and-CI]] | Security gates, `REQUIRE_MFA`, DCO, secret scans, Quality & Speed |
| [[Next-Up-Roadmap]] | Live trackers and evidence for the next session |
