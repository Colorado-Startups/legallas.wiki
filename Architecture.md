# Architecture

```mermaid
flowchart TB
  Browser["Browser (Astro Pure Light UI + 3D Diorama) - < 60 KB Eager JS / Strict CSP"] --> Access["Cloudflare Access + Second Factor"]
  AI["13-Surface AI Ecosystem (OAuth 2.1 / Bearer lgl_ / server.json)"] --> MCPHost["Connector Origin (mcp.<domain>/mcp)"]
  Access --> Worker["Room Worker (web/worker/room.ts)"]
  MCPHost --> MCPServer["MCP Server (web/mcp/server.ts)"]
  Worker --> D1["Cloudflare D1 (0001-0034 Additive SQL)"]
  Worker --> R2["Cloudflare R2 (Encrypted Room Blobs)"]
  MCPServer --> D1
```

## Language Consolidation Direction (`C1` -> `C3` -> `C4`)

| Step | Target Scope | Migration Goal |
|---|---|---|
| `C1` (`Ready`) | `.github/scripts/`, `web/integrations/`, `tools/`, `quality-speed/` | Consolidate Python, Shell, and `.mjs` scripts to strict Node 24 TypeScript (`tsc --noEmit`) |
| `C3` (`Ready`) | `Sources/` Litigation Damages & Settlement calculators + OCR pipeline | Port Swift math & OCR extraction to strict TypeScript in `web/` with full unit test parity |
| `C4` (`Backlog`) | Legacy 180-file Swift tree (`Sources/`, `Tests/`, `LegallasApp/`) | Retire Swift tree & 10x macOS Swift CI jobs once `C3` parity & external desktop app ship |

## Request Gates & Route Surface

| Layer | File | Enforced Invariants |
|---|---|---|
| Auth & MFA Gate | `web/worker/room.ts` | Access JWT + `lacksSecondFactor` + `members` active check |
| Same-Origin Write Gate | `web/worker/room.ts` | Rejects cross-origin `POST`/`PUT`/`DELETE` (`403`) |
| Notice Gate | `web/worker/notice-gate.ts` | Requires A4/A11 product notice tick before AI / room mutations |
| Guest Isolation | `web/worker/privilege.ts` | Separates Deal Rooms vs Matter Rooms via `GuestScope` |
| Static Asset Security | `web/scripts/dist-csp.test.ts` | Bans inline `<script>`, `<style>`, `style=`, `on*=`, remote URLs |
| Backup & Rate-Limit Parity | `web/scripts/config.ts` (`#205`) | Per-room configurable backup Workflow (`#171`) & rate-limit IDs (`#179`) |

## Key Schema Evolution (Upgrades `0032` to `0034`)

| Migration | Tables Added | Purpose |
|---|---|---|
| `0032_game_quests.sql` | Quest & Chambers tracking tables | Preserved for Atelier progression compatibility |
| `0033_startup_profile.sql` | `startup_profiles`, `clause_decisions` | Unified 4-entity state synced with `company_settings` |
| `0034_mcp_changesets.sql` | `mcp_changesets`, `mcp_changeset_events` | Immutable changeset staging & single-decision audit log |
