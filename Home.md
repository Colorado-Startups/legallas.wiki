# Legallas

> Visual architecture and operating handbook for the public Legallas data-room and legal AI platform ([Colorado-Startups/legallas](https://github.com/Colorado-Startups/legallas)).

```mermaid
flowchart LR
  Founder["Founder & Company"] --> Form["1. Startup Formation - /setup/ + 76 Templates"]
  Founder --> Rooms["2. Fundraising & Rooms - /rooms/ + Guest Q&A"]
  Founder --> Dispute["3. Litigation & Counsel - /litigation/ + Dual GuestScope"]
  Form --> Atelier["4. Chambers Atelier - /adventure/ Tiers I-VI"]
  Rooms --> Atelier
  Dispute --> Atelier
  Atelier --> Desktop["5. Desktop AI & MCP Sync - /connect + /proposals/"]
```

## Platform Map

| Area | Primary Routes | Core Data & Security | Guide |
|---|---|---|---|
| Architecture | Edge Worker, Access, R2, D1 | 35 additive SQL migrations (`0001`-`0034`) | [Architecture](Architecture) |
| Startup Formation | `/setup/`, `/template/` | `startup_profiles`, `clause_decisions`, 76 templates | [Startup Formation](Startup-Formation) |
| Rooms & Litigation | `/rooms/`, `/litigation/`, `/hold/` | Dual-isolated `GuestScope`, Legal Hold | [Rooms and Litigation](Rooms-and-Litigation) |
| Chambers Atelier | `/adventure/` | Pure light Chambers Ivory & Forest (`5.6 KB` JS) | [Chambers Atelier](Chambers-Atelier) |
| Desktop AI & Sync | `/connect`, `/connections`, `/proposals/` | 8 desktop apps, `legallas://` Resources, SEP-1036 | [Desktop AI and MCP Sync](Desktop-AI-MCP-Sync) |
| Guardrails & CI | `.github/workflows/`, `web/scripts/` | Strict CSP, `< 60 KB` JS, Copilot 10-tool cap | [Guardrails and CI](Guardrails-and-CI) |
| Next Up Roadmap | Priority queue (`P1` -> `P2` -> `P3`) | 24 open issues ordered on Project `#6` | [Next Up Roadmap](Next-Up-Roadmap) |

## Governance & Tracking

| Resource | Purpose | Live Link |
|---|---|---|
| Project Board | Active roadmap (`Backlog`, `Ready`, `In progress`, `Done`) | [Project #6 · Legallas](https://github.com/orgs/Colorado-Startups/projects/6) |
| Issue Tracker | Completed bug fixes (`#186`-`#189`, `#196`-`#199`) & open follow-ups (`#200`-`#202`) | [Legallas Issues](https://github.com/Colorado-Startups/legallas/issues) |
| Latest Merge | Docs & Wiki sync (`#203` `957fb37`), Atelier (`#194` `313d041`), 8-App Hub (`#195` `4a2cea9`) | [Pull Requests](https://github.com/Colorado-Startups/legallas/pulls) |

---
Notice: Legallas is an AI agent for legal work, not a lawyer or law firm. Using it creates no attorney-client relationship. AI can be wrong. Have your own lawyer review before signing, filing, or relying on outputs.
