# Next Up Roadmap

> Priority-ordered execution queue for future sessions ([Project #6 Board](https://github.com/orgs/Colorado-Startups/projects/6) | [Open Issues](https://github.com/Colorado-Startups/legallas/issues)).

```mermaid
flowchart LR
  Done["Completed Waves 1-4 (#183-#189, #191-#199, #203)"] --> P1["P1 Do First - #11, #167, #175, #164, #179, #171"]
  P1 --> P2["P2 Do Next - #182, #201, #200, #181, #180, #168, #166, #172, #170, #162, #173, #156"]
  P2 --> P3["P3 Polish & Backlog - #202, #174, #169, #165, #163, #35"]
  P3 --> Owner["Owner Decisions - legallas-pro#341 (REVIEW.md #8)"]
```

## Active Execution Queue (`P1` -> `P2` -> `P3`)

| Order | Issue | Priority | Board Status | Focus |
|---|---|---|---|---|
| 1 | `#11` | `P1` | `Ready` | Person guard eval, Copilot base instructions, two verbs |
| 2 | `#167` | `P1` | `Ready` | Access MFA steps in README lockout fix |
| 3 | `#175` | `P1` | `Ready` | `case-text-scan.ts` empty-pattern crash fix |
| 4 | `#164` | `P1` | `Ready` | Release tag schemes (`web-v*` / `apple-v*` SBOM parity) |
| 5 | `#179` | `P1` | `Ready` | Per-room rate-limit IDs in shared accounts |
| 6 | `#171` | `P1` | `Ready` | Per-room backup Workflow names in shared accounts |
| 7 | `#182` | `P2` | `Ready` | Harden HSTS header check beyond zone toggle |
| 8 | `#201` | `P2` | `Ready` | `proposals.ts` batch note reload & `changesets.ts` check order |
| 9 | `#200` | `P2` | `Ready` | Remove unused `three` dep & regen lockfile in CI |
| 10-18 | `#181`, `#180`, `#168`, `#166`, `#172`, `#170`, `#162`, `#173`, `#156` | `P2` | `Backlog` | Room sign-in, docs parity, `fixture-room.yml`, `replica-eval` |
| 19-24 | `#202`, `#174`, `#169`, `#165`, `#163`, `#35` | `P3` | `Backlog` | Test/SVG polish, `quality-speed/` README, Process maps |

## Completed Milestones & Closed Bug Fixes (Waves 1-4)

| Item | Scope | Outcome |
|---|---|---|
| `#184` (`53e3aff`), `#187` | Startup Profile `0033`, Clause Decisions, `/api/profile` | Merged & closed |
| `#185` (`337f00a`), `#186` | Fundraising Room Hub `/rooms/` & Guest Q&A | Merged & closed |
| `#183` (`0fed2fc`), `#197` | Litigation Wizard, Dual `GuestScope`, Counsel AI | Merged & closed |
| `#191` (`a889afc`), `#196` | Chambers Atelier model, 10-card Clause Deck, Audit Sims | Merged & closed |
| `#192` (`96f1a03`), `#188`, `#198` | All 76 templates, `snake_case`/YAML map filler, `/setup/` packet | Merged & closed |
| `#193` (`28e02c8`) | `0034_mcp_changesets`, `legallas://`, SEP-1036, `/proposals/` | Merged |
| `#195` (`4a2cea9`), `#189` | 8-App Desktop AI Hub, `/connections`, Antigravity & Zed fix | Merged & closed |
| `#194` (`313d041`), `#199`, `#145` | Pure light Chambers Atelier (`/adventure/`), Night Citadel & 3D retired | Merged & closed |
| `#203` (`957fb37`) | `README.md` & `docs/design/rooms-and-grants.md` Visual/Wiki sync | Merged |
