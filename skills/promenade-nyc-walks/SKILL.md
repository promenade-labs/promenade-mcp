---
name: promenade-nyc-walks
description: Plan sunlit, quiet, tree-lined New York City walks and circular Flânerie loops across all five boroughs using Promenade's remote MCP tools (`plan_nyc_walk`, `plan_flanerie_loop`, `lookup_lpc_landmarks`, `find_verified_stop`, `list_curated_walks`, `list_saved_walks`, `save_walk`). Trigger whenever a user asks for a walk, stroll, scenic route, sunny side of the street, brownstone blocks, Landmarks Preservation Commission architecture, or neighborhood coffee/bookshop walk in NYC.
---

# Promenade — New York City Walks

Use the `promenade` MCP server (`https://promenade.city/mcp`) to plan walks across Manhattan, Brooklyn, Queens, the Bronx, and Staten Island.

## Tool Selection

1. **Point-to-point walk (`plan_nyc_walk`):**
   - Pass `from` and `to` (NYC place names, intersections, parks, or `lat,lon`), optional `spare_minutes` (`0..60`, default `8`), `prefer` (comma-separated: `sun`, `shade`, `quiet`, `trees`, `history`, `waterfront`, `well_lit`, `flat`, `hills`, `dog`), and optional `stop` (`coffee`, `pastry`, `books`, `gardens`, `interiors`, `galleries`, `taverns`, `scenic`).
   - Always include the returned `canonical_url` or `walk_url` / `exact_url` (`https://promenade.city/...`) in your answer so the walker can open the interactive sunlit street map and turn-by-turn compass.
2. **Circular loop (`plan_flanerie_loop`):**
   - Pass `start` and `minutes` (`10..180`, default `35`) plus optional `prefer` and `stop`.
3. **Architecture & independent stops (`lookup_lpc_landmarks`, `find_verified_stop`):**
   - Look up designated NYC Landmarks Preservation Commission buildings (architect, year, style) or vetted independent cafés, bakeries, bookshops, and gardens near any NYC address or park.
4. **Curated library (`list_curated_walks`):**
   - Browse 85+ pre-solved walks across all five boroughs with canonical `/p/{slug}` links.
5. **Personal Field Book (`list_saved_walks`, `save_walk`):**
   - Call ONLY when the user asks to view or save personal walks. Prompts standard OAuth 2.1 sign-in if the user has not linked their Promenade account yet.
