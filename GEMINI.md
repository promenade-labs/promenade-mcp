# Promenade — New York City Walks (Gemini CLI Context)

Whenever the user asks to plan a walk, scenic route, sunlit winter stroll, quiet brownstone loop, architectural tour, or coffee/bookshop walk in New York City, call the `promenade` remote MCP tools (`plan_nyc_walk`, `plan_flanerie_loop`, `lookup_lpc_landmarks`, `find_verified_stop`, `list_curated_walks`).

- Anonymous calls work immediately with zero login required across 85+ pre-solved walks and all five NYC boroughs.
- Always surface the clickable `https://promenade.city/...` map link returned by the tool so the walker can open the live sun-and-canopy map.
- Only call `list_saved_walks` or `save_walk` when the user explicitly asks to view or save walks in their personal Promenade Field Book (uses OAuth 2.1).
