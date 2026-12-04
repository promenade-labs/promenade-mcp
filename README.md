# Promenade — New York City Walks (MCP Connector & Plugin)

Plan sunlit, quiet, tree-lined walks and circular Flânerie loops across all five boroughs of New York City — weighted for direct sunlight, street tree canopy, low traffic, flat or hilly grades, NYC Landmarks Preservation Commission architecture, and independent cafés, bakeries, bookshops, and gardens.

- **Website & Interactive Map:** [https://promenade.city](https://promenade.city)
- **Privacy Policy & Support:** [Privacy Policy](https://promenade.city/privacy) · [Support](https://promenade.city/support)
- **Remote Streamable HTTP MCP Endpoint:** `https://promenade.city/mcp` (`city.promenade/promenade`)
- **Authentication:** Works immediately with **no login required** for 85+ pre-solved NYC walks, landmark lookups, neighborhood stops, and clickable map links. Optional **OAuth 2.1 + PKCE** connects your Promenade account (`list_saved_walks`, `save_walk`, and live custom routing).

---

## Install

### Claude Code
```bash
claude plugin marketplace add promenade-labs/promenade-mcp
claude plugin install promenade@promenade
```
Or attach the remote MCP server directly:
```bash
claude mcp add --transport http promenade https://promenade.city/mcp
```

### OpenAI Codex
```bash
codex plugin marketplace add promenade-labs/promenade-mcp
codex plugin add promenade@promenade
```
Or attach directly:
```bash
codex mcp add promenade --url https://promenade.city/mcp
```

### Gemini CLI
```bash
gemini extensions install https://github.com/promenade-labs/promenade-mcp
```

### Google Antigravity (`agy`)
```bash
agy plugin install https://github.com/promenade-labs/promenade-mcp
```
Or add `"promenade": { "url": "https://promenade.city/mcp" }` under `"mcpServers"` in `~/.gemini/config/mcp_config.json`.

### Cursor, VS Code & Windsurf
Add Promenade's remote Streamable HTTP server to `.cursor/mcp.json` (Cursor), `.vscode/mcp.json` (VS Code), or `~/.codeium/windsurf/mcp_config.json` (Windsurf):
```json
{
  "mcpServers": {
    "promenade": {
      "url": "https://promenade.city/mcp"
    }
  }
}
```

### Claude.ai & ChatGPT Connectors
Add `https://promenade.city/mcp` as a custom Remote MCP Connector. Curated walks and corridor discovery work without signing in; connecting your Promenade account via OAuth unlocks saved walks and live custom route solving.

---

## Tools

| Tool | Auth | Description |
| :--- | :--- | :--- |
| `plan_nyc_walk` | Optional OAuth | Point-to-point NYC walk (`from`, `to`, `prefer` array, `spare_minutes`, `stop`, `stay_in`, `when`, `date`) with interactive map link |
| `plan_flanerie_loop` | Optional OAuth | Destinationless circular NYC loop (`start`, `minutes`, `prefer` array, `stop`, `stay_in`, `when`, `date`) |
| `lookup_lpc_landmarks` | Public | Designated NYC Landmarks Preservation Commission buildings near a place |
| `find_verified_stop` | Public | Independent cafés, bakeries, bookshops, galleries, and gardens near a place |
| `list_curated_walks` | Public | Browse 85+ pre-solved walks across Manhattan, Brooklyn, Queens, Bronx, and Staten Island (`limit`, `offset`) |
| `list_saved_walks` | OAuth 2.1 | List walks saved to your Promenade account |
| `save_walk` | OAuth 2.1 | Save a planned walk (`walk_url` or `from`/`to`) to your Promenade account |
