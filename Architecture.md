# Architecture

```mermaid
flowchart TB
  Browser["Browser (Astro Pure Light UI) - < 60 KB Eager JS / Strict CSP"] --> Access["Cloudflare Access + Second Factor"]
  AI["Desktop / Enterprise AI (OAuth 2.1 / Bearer lgl_)"] --> MCPHost["Connector Origin (*-ai.<domain>/mcp)"]
  Access --> Worker["Room Worker (web/worker/room.ts)"]
  MCPHost --> MCPServer["MCP Server (web/mcp/server.ts)"]
  Worker --> D1["Cloudflare D1 (0001-0034 Additive SQL)"]
  Worker --> R2["Cloudflare R2 (Encrypted Room Blobs)"]
  MCPServer --> D1
```

## Request Gates & Route Surface

| Layer | File | Enforced Invariants |
|---|---|---|
| Auth & MFA Gate | `web/worker/room.ts` | Access JWT + `lacksSecondFactor` + `members` active check |
| Same-Origin Write Gate | `web/worker/room.ts` | Rejects cross-origin `POST`/`PUT`/`DELETE` (`403`) |
| Notice Gate | `web/worker/notice-gate.ts` | Requires A4/A11 product notice tick before AI / room mutations |
| Guest Isolation | `web/worker/privilege.ts` | Separates Deal Rooms vs Matter Rooms via `GuestScope` |
| Static Asset Security | `web/scripts/dist-csp.test.ts` | Bans inline `<script>`, `<style>`, `style=`, `on*=`, remote URLs |

## Key Schema Evolution (Upgrades `0032` to `0034`)

| Migration | Tables Added | Purpose |
|---|---|---|
| `0032_game_quests.sql` | Quest & Chambers tracking tables | Preserved for Atelier progression compatibility |
| `0033_startup_profile.sql` | `startup_profiles`, `clause_decisions` | Unified 4-entity state synced with `company_settings` |
| `0034_mcp_changesets.sql` | `mcp_changesets`, `mcp_changeset_events` | Immutable changeset staging & single-decision audit log |
