# Legallas Wiki

```mermaid
flowchart LR
  U["Founder / Guest"] --> CF["Cloudflare Access + WAF"]
  CF --> W["Cloudflare Worker Room (TypeScript / Astro)"]
  W --> D["D1 + R2 + KV + AI Search"]
  W --> MCP["Remote MCP (/mcp) + 13 AI Surfaces"]
  MCP --> HUB["12-Client Desktop AI Hub + server.json"]
```

## Codebase & Release Baseline

| Metric | Value | Source |
|---|---|---|
| Verified `main` HEAD | `c1d76fa47e25e1d9ba21b7aada0bc5e716fddc7c` | `Colorado-Startups/legallas` |
| Language Stack | `95.8%` TypeScript (`0` Swift files, `1605` TS/TSX/Astro/MJS files) | GitHub Languages / `git ls-files` |
| AI Connector Model | Unified Remote MCP (`/mcp`) + Official MCP Registry (`server.json`) | `web/mcp/` |
| Desktop App Coverage | `12` Desktop AI Clients (`/connect#desktop-apps`, `/connections`) + `13` AI Surfaces | `web/mcp/pages/client-configs.ts` |
| Core Adventures | Form (`Startup Formation`) -> Raise (`Deal Room`) -> Dispute (`Litigation Room`) | `web/src/pages/` |
| Active Board | [Colorado-Startups Project #6](https://github.com/orgs/Colorado-Startups/projects/6) | GitHub Projects |

## Wiki Navigation

| Page | Focus |
|---|---|
| [[Architecture]] | Worker runtime, bindings, routes, and TypeScript-only stack (`95.8%` TS) |
| [[Chambers-Atelier]] | Pure Light 3D Chambers UI, interactive workflows, and visual-first UX |
| [[Desktop-AI-MCP-Sync]] | Unified `/mcp`, `server.json`, 12 desktop AI configs, loopback OAuth |
| [[Startup-Formation]] | Incorporation, 83(b) election rules, entity checklists, founder grants |
| [[Rooms-and-Litigation]] | Investor Raise rooms, Dispute / Litigation rooms, privilege barriers |
| [[Guardrails-and-CI]] | Security gates, `REQUIRE_MFA`, DCO, secret scans, Quality & Speed |
| [[Next-Up-Roadmap]] | Priority-ordered backlog (`P1` -> `P2` -> `P3`) for next autonomous sessions |
