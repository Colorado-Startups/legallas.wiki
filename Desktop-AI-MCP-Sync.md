# Desktop AI, MCP & Sync

```mermaid
sequenceDiagram
  participant AI as Desktop / Coding AI (12 Clients)
  participant KV as Worker KV (/admin/clients LOOPBACK_KV_KEY)
  participant MCP as Legallas Remote MCP (/mcp)
  AI->>KV: Authorize exact loopback redirect (localhost or 127.0.0.1)
  KV-->>MCP: Verified client token + scoped room grant
  MCP-->>AI: Tools + Interactive MCP Apps (web/mcp/apps/)
```

## Unified Connector Model

| Component | Purpose | Source |
|---|---|---|
| Remote MCP Endpoint (`/mcp`) | Single server serving all desktop, IDE, and web AI clients | `web/mcp/` |
| Official MCP Registry (`server.json`) | Cross-ecosystem discovery metadata for unified plugin/connector packaging | `server.json` |
| Interactive MCP Apps | Rich HTML views drawn inside AI clients | `web/mcp/apps/` (`views.ts`, `build.ts`) |
| Loopback OAuth Toggle | `/admin/clients` **Enable loopback OAuth** (`LOOPBACK_KV_KEY`) with exact host match (`http://localhost` vs `http://127.0.0.1`) | `web/mcp/redirects.ts`, `web/connect/*.md` |

## Supported 12-Client Desktop AI Hub (`web/mcp/pages/client-configs.ts`)

| Tier / Category | Clients (`DESKTOP_APPS`) |
|---|---|
| Frontier & Coding IDEs | `claude-desktop`, `antigravity`, `codex`, `grok-build`, `zed`, `copilot-cli` |
| Autonomous / Multi-Agent | `devin`, `opencode`, `goose` |
| Local / Enterprise Runtimes | `lmstudio`, `anythingllm`, `enterprise-admin` |
