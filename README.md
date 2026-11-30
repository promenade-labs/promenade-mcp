# Promenade — New York City Walks (MCP Connector & Plugin)

Plan sunlit, quiet, tree-lined walks and circular Flânerie loops across all five boroughs of New York City — weighted for direct sunlight, street tree canopy, low traffic, flat or hilly grades, NYC Landmarks Preservation Commission architecture, and independent cafés, bakeries, bookshops, and gardens.

- **Website & Interactive Map:** [https://promenade.city](https://promenade.city)
- **Privacy Policy & Support:** [Privacy Policy](https://promenade.city/privacy) · [Support](https://promenade.city/support)
- **Remote Streamable HTTP MCP Endpoint:** `https://promenade.city/mcp`
- **Authentication:** Works immediately with **no login required** for 85+ pre-solved NYC walks, landmark lookups, neighborhood stops, and clickable map links. Optional **OAuth 2.1 + PKCE** links your Promenade Field Book (`list_saved_walks`, `save_walk`, and live custom routing).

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

### Claude.ai & ChatGPT Connectors
Add `https://promenade.city/mcp` as a custom Remote MCP Connector. Curated walks and corridor discovery work without signing in; connecting your Promenade account via OAuth unlocks personal Field Book sync and live custom route solving.

---

## Tools

| Tool | Auth | Description |
| :--- | :--- | :--- |
| `plan_nyc_walk` | Optional OAuth | Point-to-point NYC walk (`from`, `to`, `prefer`, `spare_minutes`, `stop`) with interactive map link |
| `plan_flanerie_loop` | Optional OAuth | Destinationless circular NYC loop (`start`, `minutes`, `prefer`, `stop`) |
| `lookup_lpc_landmarks` | Public | Designated NYC Landmarks Preservation Commission buildings near a place |
| `find_verified_stop` | Public | Independent cafés, bakeries, bookshops, galleries, and gardens near a place |
| `list_curated_walks` | Public | Browse 85+ pre-solved walks across Manhattan, Brooklyn, Queens, Bronx, and Staten Island |
| `list_saved_walks` | OAuth 2.1 | List walks saved in your Promenade Field Book |
| `save_walk` | OAuth 2.1 | Save a walk to your Promenade Field Book |
