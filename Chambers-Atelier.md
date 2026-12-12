# Chambers Atelier

```mermaid
flowchart LR
  Home["CompanyHome (/)<br/>3 Workspace Cards + Live Chips"] --> T1["Tier I: Blueprint<br/>Endowed Step 1"]
  T1 --> T2["Tier II: Entity Forge"]
  T2 --> T3["Tier III: Vesting & IP"]
  T3 --> T4["Tier IV: Compliance Clocks"]
  T4 --> T5["Tier V: Investor Room"]
  T5 --> T6["Tier VI: Dispute Armor"]
  T6 -.->|"WebGL Available"| D3["atelier-3d.ts<br/>Pure Light 3D Diorama"]
  T6 -.->|"Automatic Fallback"| SVG["blueprint-svg.ts<br/>6-Wing SVG Blueprint"]
```

## Atelier Components (`/`, `/adventure/`, PR `#191`, `#194`, `#206`)

| Module | File | Capability |
|---|---|---|
| 3-Adventure Launch Cards | `CompanyHome.astro`, `company-home.ts` | Three workspace cards (`/setup/`, `/rooms/`, `/litigation/`) with `/api/rooms/manage` live status chips (`#206`, `#209`) |
| 3D Chambers Diorama | `atelier-3d.ts`, `AtelierConsole.astro` | Lazy-loaded Pure Light Ivory & Forest six-wing 3D diorama with `pointercancel`/`blur`/primary-button guards & `touch-action: none` (`#206`, `#209`) |
| 6-Wing SVG Fallback | `blueprint-svg.ts` | Initial paint & automatic fallback (`960x540`, stroke `1.5`, zero hex literals, zero `style=`) |
| Tier Model & Clocks | `atelier-model.ts` | Endows Tier I on arrival; computes 83(b), Form D, CO Report, DE Tax, Legal Hold |
| Clause Deck | `clause-deck.ts` | 10 interactive decision cards mapped to `templates/` with entity-fit & trap flags |
| Live Audit Sims | `audit-sim.ts` | Seed VC Diligence Audit (`SEALED`/`GAP`/`CLOCK`/`EXPOSED`) & Dispute Stress Test (`ARMORED`/`WATCH`/`VULNERABLE`) |
| Pure Light Console | `atelier-ui.ts` | `5.6 KB` eager JS, controller tests (`atelier-ui.test.ts`), Night Citadel removed |

## Design & Palette Invariants

| Token | Role | Rule |
|---|---|---|
| `--paper`, `--panel`, `--surface` | Chambers Ivory canvas | Pure light mode only (`night-citadel` retired in `#194`) |
| `--forest`, `--brass-rule`, `--oxblood` | Interactive, framing & alerts | Zero retired tokens (`--card`, `--muted`, `--accent`, `--parchment`) |
| `c-meter` pips | Readiness meters | Line SVG icons only; zero emoji in application UI |
