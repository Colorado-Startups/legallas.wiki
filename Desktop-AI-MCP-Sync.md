# Desktop AI and MCP Sync

```mermaid
sequenceDiagram
  participant AI as Desktop / Enterprise AI
  participant MCP as MCP Server (*-ai.<domain>/mcp)
  participant Room as Room Worker (/proposals/)
  participant D1 as D1 (0034_mcp_changesets)
  AI->>MCP: Read legallas://profile, checklist, readiness
  MCP-->>AI: Structured room state (filtered by role)
  AI->>MCP: Call legallas_stage_sync (when PROPOSALS_ENABLED=1)
  MCP->>D1: Stage pending changeset + audit row
  MCP-->>AI: SEP-1036 URL elicitation (/proposals/?changeset=id)
  Note over Room: Owner reviews batch in /proposals/ -> Approve or Reject
```

## Verified 8-App Desktop & Enterprise Matrix

| App | Config Path (macOS / Linux) | Schema Format | Notes |
|---|---|---|---|
| Devin Desktop | `~/.config/devin/mcp_config.json` | JSON `mcpServers.{url, transport: "http", headers}` | Windows: `%APPDATA%\devin\` |
| Claude Desktop | `claude_desktop_config.json` / Connector UI | Custom Connector or `mcp-remote` | OAuth 2.1 or Bearer |
| GitHub / VS Code Copilot | `~/.copilot/mcp-config.json` | JSON `mcpServers.{type: "http", url, headers}` | Strict 10-tool read ceiling |
| Antigravity Desktop | `~/.gemini/config/mcp_config.json` | JSON `mcpServers.{url, headers}` | CLI: `agy mcp add --type http legallas <MCP>` |
| OpenCode Desktop | `~/.config/opencode/opencode.json` | JSON `mcp.{type: "remote", url, enabled: true, headers}` | HTTP transport |
| Zed Desktop | `~/.config/zed/settings.json` | JSON `context_servers.{url, headers}` | Flat object (no `settings` wrapper) |
| Goose Desktop | `~/.config/goose/config.yaml` | YAML `extensions.{enabled, name, type: streamable_http, uri, headers}` | Preserves sibling keys |
| Gemini Enterprise / Harvey | Admin Console | Streamable HTTP OAuth 2.1 | `case.read` scope |

## Character Budget & Tool Ceiling

| Constant | Limit | Enforced Mechanism |
|---|---|---|
| `mcp-tools.json` | 10 read tools max | Copilot ceiling (`9 TOOL_NAMES + legallas_search_law`) |
| `instructionsFor(true,true,true)` | `<= 2,000` chars | Measured `1,882 / 2,000` chars |
| `withToolPrefix(..., 17-char)` | `<= 2,048` chars | Measured `1,986 / 2,048` chars |
