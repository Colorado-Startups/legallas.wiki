# Desktop AI and MCP Sync

```mermaid
flowchart LR
  S["Canonical Sources<br/>SKILL.md + contract.ts + server.json"] --> P["web/scripts/package-plugins.ts<br/>46 Artifacts across 13 Surfaces"]
  P --> T7["Top 7 Code/Cowork<br/>ChatGPT/Codex · Claude · M365 Copilot<br/>Antigravity · Devin · OpenCode · Grok Build"]
  P --> B4["4 Local Configs<br/>LM Studio · AnythingLLM · Goose · Zed"]
  P --> E2["2 Enterprise & Registry<br/>Gemini Enterprise + Harvey · MCP Registry"]
```

```mermaid
sequenceDiagram
  participant AI as Desktop / Enterprise AI
  participant MCP as MCP Server (mcp.<domain>/mcp)
  participant Room as Room Worker (/proposals/)
  participant D1 as D1 (0034_mcp_changesets)
  AI->>MCP: Read legallas://profile, checklist, readiness
  MCP-->>AI: Structured room state (filtered by role)
  AI->>MCP: Call legallas_stage_sync (when PROPOSALS_ENABLED=1)
  MCP->>D1: Stage pending changeset + audit row
  MCP-->>AI: SEP-1036 URL elicitation (/proposals/?changeset=id)
  Note over Room: Owner reviews batch in /proposals/ -> Approve or Reject
```

## 13-Surface Unified MCP Matrix (`PR #207`, `web/mcp/pages/client-configs.ts`)

OpenAI (ChatGPT/Codex) and SpaceX/xAI (Grok Build, ex-Cursor) exclusions are lifted in `PR #207` (`docs/design/ai-connectors.md`), while the China-hosted model ban remains enforced.

| Surface | Tier | Artifact / Config Path | Format / Transport |
|---|---|---|---|
| 1. OpenAI ChatGPT / Codex | Top 7 | `openai-codex/legallas-openai-codex.zip` (`.codex/config.toml` + `chatgpt-app.json` + `skills/`) | Streamable HTTP / TOML |
| 2. Claude Desktop / Cowork | Top 7 | `claude/legallas.claude-plugin` + Custom Connector / `claude_desktop_config.json` | OAuth 2.1 or `mcp-remote` |
| 3. Microsoft 365 Copilot | Top 7 | `copilot/legallas-copilot-agent.zip` + `~/.copilot/mcp-config.json` | Copilot ZIP + HTTP |
| 4. Antigravity Desktop | Top 7 | `antigravity/plugin.json` (`~/.gemini/config/mcp_config.json`, `agy mcp add`) | JSON `mcpServers.{url, headers}` |
| 5. Devin Desktop | Top 7 | `devin/mcp_config.json` (`~/.config/devin/mcp_config.json`) | JSON `transport: "http"` |
| 6. OpenCode Desktop | Top 7 | `opencode/package.json` (`~/.config/opencode/opencode.json`) | JSON `mcp.{type: "remote"}` |
| 7. Grok Build (ex-Cursor) | Top 7 | `grok-build/mcp.json` + `skills/` | JSON + `SKILL.md` |
| 8. LM Studio | Bonus | `lmstudio/mcp.json` | JSON MCP entry |
| 9. AnythingLLM | Bonus | `anythingllm/anythingllm_mcp_servers.json` | JSON `mcpServers` |
| 10. Goose Desktop | Bonus | `goose/config.yaml` (`~/.config/goose/config.yaml`) | YAML `streamable_http` |
| 11. Zed Desktop | Bonus | `zed/extension.toml` + `zed/settings.json` (`~/.config/zed/settings.json`) | Flat `context_servers` |
| 12. GitHub / VS Code Copilot CLI | Bonus | `copilot-cli/mcp-config.json` (`~/.copilot/mcp-config.json`) | JSON `type: "http"` |
| 13. Enterprise & MCP Registry | Registry / Ent | `server.json` (`org.coloradostartups/legallas`) + `enterprise-admin/oauth.txt` (Gemini Enterprise, Harvey) | Official Registry + OAuth 2.1 (`case.read`) |

## Tool Annotations & Character Budget

| Constant | Limit | Enforced Mechanism |
|---|---|---|
| Remote MCP Tools (`ALL_TOOL_NAMES`) | 14 audited tools (`server.test.ts`) | Verified `readOnlyHint` / `destructiveHint` annotations |
| `mcp-tools.json` (Copilot subset) | 10 read tools max | Copilot ceiling (`9 TOOL_NAMES + legallas_search_law`) |
| `instructionsFor(true,true,true)` | `<= 2,000` chars | Measured `1,882 / 2,000` chars |
| `withToolPrefix(..., 17-char)` | `<= 2,048` chars | Measured `1,986 / 2,048` chars |
