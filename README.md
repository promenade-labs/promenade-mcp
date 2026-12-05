# Promenade

Plan sunlit, quiet, tree-lined walks and Flânerie loops past designated landmarks and independent cafés, bookshops, and gardens across New York City (`nyc`, default), San Francisco (`sf`), and Paris (`paris`). The server also lists its live cities dynamically at initialization.

- **Website & Interactive Map:** [https://promenade.city](https://promenade.city)
- **Privacy Policy & Support:** [Privacy Policy](https://promenade.city/privacy) · [Support](https://promenade.city/support)
- **Remote Streamable HTTP MCP Endpoint:** `https://promenade.city/mcp` (`city.promenade/promenade`)
- **Authentication:** Curated walks, landmarks, neighborhood stops, and map links are public. Optional **OAuth 2.1 + PKCE** connects your Promenade account (`list_saved_walks`, `save_walk`, and live custom routing).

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

Pass `metro` when the walk or lookup is outside New York City (`nyc`, default; e.g., `sf` for San Francisco or `paris` for Paris).

| Tool | Auth | Description |
| :--- | :--- | :--- |
| `plan_nyc_walk` | Optional OAuth | Point-to-point walk (`metro`, `from`, `to`, `prefer`, `spare_minutes`, `stop`, `stay_in`, `when`, `date`) |
| `plan_flanerie_loop` | Optional OAuth | Circular walk (`metro`, `start`, `minutes`, `prefer`, `stop`, `stay_in`, `when`, `date`) |
| `lookup_lpc_landmarks` | Public | Designated buildings near a place (`metro`, `near`, `radius_m`) |
| `find_verified_stop` | Public | Independent cafés, bakeries, bookshops, galleries, and gardens (`metro`, `near`, `category`, `radius_m`) |
| `list_curated_walks` | Public | Browse a city's curated walks (`metro`, `borough`, `mode`, `limit`, `offset`) |
| `list_saved_walks` | OAuth 2.1 | List walks saved to your Promenade account |
| `save_walk` | OAuth 2.1 | Save a planned walk (`walk_url`, or `from`/`to`/`mode`/`title`) to your Promenade account |
