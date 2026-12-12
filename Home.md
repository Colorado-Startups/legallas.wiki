# Legallas

> Visual architecture and operating handbook for the public Legallas data-room and legal AI platform ([Colorado-Startups/legallas](https://github.com/Colorado-Startups/legallas)).

```mermaid
flowchart LR
  Founder["Founder & Company (/)"] --> Form["1. Startup Formation<br/>/setup/ + 76 Templates"]
  Founder --> Rooms["2. Fundraising Data Room<br/>/rooms/ + Guest Q&A"]
  Founder --> Dispute["3. Litigation Room<br/>/litigation/ + Dual GuestScope"]
  Form --> Atelier["4. Chambers Atelier<br/>/adventure/ Pure Light 3D + Tiers I-VI"]
  Rooms --> Atelier
  Dispute --> Atelier
  Atelier --> MCP["5. 13-Surface MCP Hub & Sync<br/>server.json + /connect + /proposals/"]
```

## Platform Map

| Area | Primary Routes / Files | Core Data & Security | Guide |
|---|---|---|---|
| Architecture | Edge Worker, Access, R2, D1 | 35 additive SQL migrations (`0001`-`0034`); TypeScript-first target (`C1`, `C3`, `C4`) | [Architecture](Architecture) |
| Startup Formation | `/setup/`, `/template/` | `startup_profiles`, `clause_decisions`, 76 templates | [Startup Formation](Startup-Formation) |
| Rooms & Litigation | `/rooms/`, `/litigation/`, `/hold/` | Dual-isolated `GuestScope`, Legal Hold | [Rooms and Litigation](Rooms-and-Litigation) |
| Chambers Atelier | `/`, `/adventure/` | 3-Adventure cards + Pure Light 3D Chambers diorama (`atelier-3d.ts` + SVG fallback) | [Chambers Atelier](Chambers-Atelier) |
| Desktop AI & Sync | `/connect`, `/connections`, `/proposals/` | 13-surface packager (`server.json`), 12 desktop clients, 14 audited MCP tools, SEP-1036 | [Desktop AI and MCP Sync](Desktop-AI-MCP-Sync) |
| Guardrails & CI | `.github/workflows/`, `web/scripts/` | Strict CSP, `< 60 KB` JS, `plugins.yml` (`46` artifacts), per-room backup Workflow (`#171`) | [Guardrails and CI](Guardrails-and-CI) |
| Next Up Roadmap | Priority queue (`In review` -> `Ready` -> `Backlog`) | Active cards & issues ordered on Project `#6` | [Next Up Roadmap](Next-Up-Roadmap) |

## Governance & Tracking

| Resource | Purpose | Live Link |
|---|---|---|
| Project Board | Active roadmap (`Backlog`, `Ready`, `In progress`, `In review`, `Done`) | [Project #6 · Legallas](https://github.com/orgs/Colorado-Startups/projects/6) |
| Issue Tracker | Bugs & quick fixes (`#209` on `#206`, `#11` open; `#164`, `#171`, `#175`, `#179`, `#201`, `#202` closed) | [Legallas Issues](https://github.com/Colorado-Startups/legallas/issues) |
| Active PRs | `L1` 3D Atelier & 3-Adventure UI (`#206`), `L5` 13-Surface MCP (`#207`), `L4` People Eval (`#208`) | [Pull Requests](https://github.com/Colorado-Startups/legallas/pulls) |
| Recent Merges | `#205` (Backup Workflow `#171` + Rate Limits `#179` + Scan `#175` + SBOM `#164`), `#204` (`#201`), `#203` | [Merged PRs](https://github.com/Colorado-Startups/legallas/pulls?q=is%3Apr+is%3Amerged) |

---
Notice: Legallas is an AI agent for legal work, not a lawyer or law firm. Using it creates no attorney-client relationship. AI can be wrong. Have your own lawyer review before signing, filing, or relying on outputs.
