# Architecture (`c1d76fa`)

```mermaid
flowchart TB
  subgraph Edge["Cloudflare Edge"]
    A["Cloudflare Access + Zero Trust"] --> R["Workers Router (worker/room.ts)"]
  end
  subgraph App["Room Runtime (TypeScript + Astro)"]
    R --> UI["26 Astro Pages (web/src/pages/)"]
    R --> MCP["Remote MCP Server (web/mcp/)"]
    R --> EXT["Extraction / Chrono / Calculators (TS)"]
  end
  subgraph Data["Cloudflare Bindings"]
    UI & MCP --> D1["D1 (SQLite)"]
    UI & MCP --> R2["R2 (Documents / Bundles)"]
    UI & MCP --> KV["KV (Loopback / Auth / Cache)"]
    UI & MCP --> AIS["AI Search"]
  end
```

## Repository Language & Consolidation (`C1` - `C4`)

| Area | Status | Notes |
|---|---|---|
| Legacy Swift / macOS app (`Sources/`, `LegallasApp/`) | Removed (`C4`, PR `#220`) | Replaced by cross-platform `legallas-pro` Tauri 2 installer + Worker room |
| Python scripts -> Node 24 TypeScript | Converted (`C1`, PR `#216`) | Shared TS toolchain across `web/` and `scripts/` |
| DCF & settlement calculators | Ported to TS (`C3`, PR `#214`) | Native Worker execution |
| Language Composition | `95.8%` TypeScript, `2.5%` CSS, `1.1%` Astro | `0` `.swift` files in `git ls-files` |

## Primary Page Routes (`web/src/pages/`)

| Adventure / Area | Routes |
|---|---|
| Core Room & Welcome | `/`, `/welcome/`, `/welcome/away/`, `/welcome/denied/`, `/setup/`, `/adventure/` |
| Entity & Formation | `/entity`, `/checklist`, `/template`, `/proposals`, `/doc`, `/documents/`, `/people/` |
| Raise & Governance | `/rooms/`, `/binder/`, `/regulator/`, `/checks/`, `/activity` |
| Dispute & Litigation | `/litigation/`, `/claims/`, `/complaint/`, `/chronology/`, `/hold/`, `/ask`, `/visual/` |
