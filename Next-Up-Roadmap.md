# Next Up Roadmap

> Priority-ordered execution queue on [Project #6 Board](https://github.com/orgs/Colorado-Startups/projects/6) ([Open Issues](https://github.com/Colorado-Startups/legallas/issues)).

```mermaid
flowchart LR
  Done["Merged (#203, #204, #205)<br/>#164, #171, #175, #179, #201, #202"] --> Rev["In Review<br/>#206 (+#209) · #207 · #208 (#11)"]
  Rev --> Ready["Ready (TypeScript & Hardening)<br/>C1 Scripts · C3 Swift Damages/OCR -> TS · #167 · #182"]
  Ready --> Back["Backlog<br/>C4 Retire 180-file Swift Tree · Docs & Room Polish"]
```

## Active Execution Queue (`In review` -> `Ready` -> `Backlog`)

| Item | Board Status | Focus |
|---|---|---|
| `L1`: `PR #206` + Bug `#209` | `In review` | 3-Adventure workspace cards (`/`) + Pure Light 3D Chambers diorama (`atelier-3d.ts` + `#209` fix `0da1858b`) |
| `L5`: `PR #207` | `In review` | Unified 13-surface MCP packager (`46` artifacts), `server.json` (`org.coloradostartups/legallas`), lifted AI rules, 12-client hub |
| `L4`: `PR #208` + Issue `#11` | `In review` | Person guard live `people-eval` gate results, Copilot base instructions, two verbs |
| `C1` (Board `#6` Card) | `Ready` | Consolidate `.github/scripts/`, `web/integrations/`, `tools/` Python/Shell/MJS into strict Node 24 TypeScript |
| `C3` (Board `#6` Card) | `Ready` | Port Swift Litigation Damages & Settlement calculators + OCR pipeline from `Sources/` into `web/` TypeScript |
| `#167`, `#182` | `Ready` | Access MFA lockout doc fix (`#167`) & HSTS response header check (`#182`) |
| `C4` (Board `#6` Card) | `Backlog` | Retire legacy 180-file Swift tree (`Sources/`, `Tests/`, `LegallasApp/`) & macOS Swift CI jobs after `C3` parity |
| `#181`, `#180`, `#168`, `#166`, `#172`, `#170`, `#162`, `#173`, `#156`, `#174`, `#169`, `#165`, `#163`, `#35` | `Backlog` | Room sign-in, docs parity, `fixture-room.yml`, `replica-eval`, `quality-speed/` README, Process maps |

## Recently Completed Milestones

| PR / Issues | Scope | Outcome |
|---|---|---|
| `#205` (`#171`, `#179`, `#175`, `#164`) | Per-room backup Workflow name (`#171`), rate-limit IDs (`#179`), empty-patterns scan exit 2 (`#175`), `web-v*`/`apple-v*` SBOM parity (`#164`) | Merged & closed |
| `#204` (`#201`) | Proposals batch summary preservation & `approveChangeset` status-check order | Merged & closed |
| `#202`, `#200`, `#203` | Polish (`#202`), unused `three` dep cleanup (`#200`), README/Wiki visual sync (`#203`) | Merged & closed |
