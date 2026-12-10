# Chambers Atelier

```mermaid
flowchart LR
  T1["Tier I: Blueprint - Endowed Step 1"] --> T2["Tier II: Entity Forge"]
  T2 --> T3["Tier III: Vesting & IP"]
  T3 --> T4["Tier IV: Compliance Clocks"]
  T4 --> T5["Tier V: Investor Room"]
  T5 --> T6["Tier VI: Dispute Armor"]
```

## Atelier Components (`/adventure/`, PR `#191` & `#194`)

| Module | File | Capability |
|---|---|---|
| Tier Model & Clocks | `atelier-model.ts` | Endows Tier I on arrival; computes 83(b), Form D, CO Report, DE Tax, Legal Hold |
| Clause Deck | `clause-deck.ts` | 10 interactive decision cards mapped to `templates/` with entity-fit & trap flags |
| Live Audit Sims | `audit-sim.ts` | Seed VC Diligence Audit (`SEALED`/`GAP`/`CLOCK`/`EXPOSED`) & Dispute Stress Test (`ARMORED`/`WATCH`/`VULNERABLE`) |
| 6-Wing SVG | `blueprint-svg.ts` | Pure token SVG blueprint (`960x540`, stroke `1.5`, zero hex literals, zero `style=`) |
| Pure Light Console | `AtelierConsole.astro`, `atelier-ui.ts` | `5.6 KB` eager JS, `31/31` controller tests (`atelier-ui.test.ts`), Night Citadel removed |

## Design & Palette Invariants

| Token | Role | Rule |
|---|---|---|
| `--paper`, `--panel`, `--surface` | Chambers Ivory canvas | Pure light mode only (`night-citadel` retired in `#194`) |
| `--forest`, `--brass-rule`, `--oxblood` | Interactive, framing & alerts | Zero retired tokens (`--card`, `--muted`, `--accent`, `--parchment`) |
| `c-meter` pips | Readiness meters | Line SVG icons only; zero emoji in application UI |
