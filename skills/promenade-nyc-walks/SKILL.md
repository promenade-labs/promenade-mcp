---
name: promenade-nyc-walks
description: Plan sunlit, quiet, tree-lined New York City walks and circular Flânerie loops across all five boroughs using Promenade's remote MCP tools (`plan_nyc_walk`, `plan_flanerie_loop`, `lookup_lpc_landmarks`, `find_verified_stop`, `list_curated_walks`, `list_saved_walks`, `save_walk`). Trigger whenever a user asks for a walk, stroll, scenic route, sunny side of the street, brownstone blocks, Landmarks Preservation Commission architecture, or neighborhood coffee/bookshop walk in NYC.
---

# Promenade — New York City Walks

Use the `promenade` MCP server (`https://promenade.city/mcp`) to plan walks across Manhattan, Brooklyn, Queens, the Bronx, and Staten Island. Promenade covers New York City only.

## Tool Selection & Arguments

1. **Point-to-point walk (`plan_nyc_walk`):**
   - Pass `from` and `to` (NYC park, landmark, neighborhood, or station name, `lat,lon`, or a street address when a Promenade account is connected).
   - Optional `spare_minutes` (`0..60`, default `8`), `prefer` as a JSON array of up to 16 preference values (`["sun", "quiet"]` from `sun`, `shade`, `quiet`, `trees`, `history`, `well_lit`, `safer`, `low_traffic`, `waterfront`, `rain_shelter`, `step_free`, `wind_shelter`, `flat`, `hills`, `variety`, `dog` — never combine `sun` and `shade`), `stop` (`coffee`, `pastry`, `books`, `gardens`, `interiors`, `galleries`, `taverns`, `scenic`), `stay_in` (area IDs such as `["park-slope", "prospect-heights"]`), `when` (`now`, `sunrise`, `midday`, `sunset`, or `HH:MM` New York time), and `date` (`YYYY-MM-DD`).
   - When `routed` is `true`, present the street-by-street `turns` (checking `exact` when a nearby curated walk matched within 250 m and offering `exact_url` for exact corners). When `routed` is `false`, the response is a corridor preview: share the estimated time, landmarks, and stops, never invent street turns, and always include `canonical_url` (`https://promenade.city/...`), which computes the exact street-by-street route when opened.
2. **Circular loop (`plan_flanerie_loop`):**
   - Pass `start` and optional `minutes` (`10..180`, default `35`), `prefer` array, `stop`, `stay_in`, `when`, and `date`.
3. **Architecture & independent stops (`lookup_lpc_landmarks`, `find_verified_stop`):**
   - Look up designated NYC Landmarks Preservation Commission buildings or vetted independent cafés, bakeries, bookshops, galleries, and gardens near `near` (`radius_m`). When none lie inside `radius_m`, check `nearest`.
4. **Curated library & paging (`list_curated_walks`):**
   - Returns 10 curated walks per page (`limit` `1..50`, `offset` `>= 0`, optional `borough` and `mode`). When `structuredContent.next_offset` is non-null, call again with `offset: next_offset` to fetch the next page.
5. **Saved walks (`list_saved_walks`, `save_walk`):**
   - Call ONLY when the user asks to view or save personal walks (prompts OAuth 2.1 account connection if not yet linked).
   - When saving a walk returned by `plan_nyc_walk`, `plan_flanerie_loop`, `find_verified_stop`, or `list_curated_walks`, pass `walk_url` set to its `canonical_url` (or `walk_url`) and optional `title` so `stay_in`, `when`, `date`, `prefer`, `spare_minutes`, and `stop` are preserved identically; use `from` / `to` only when no `walk_url` exists yet.

## Error Recovery (`structuredContent.error`)

Every tool error sets `isError: true` and `structuredContent.error.code`:
- `ambiguous_place`: `structuredContent.error.candidates` lists matching NYC places; retry immediately with the faulty field (`from`, `to`, `start`, or `near`) set to one candidate's `place` value (or ask the user to pick if genuinely unclear).
- `invalid_argument`: inspect `structuredContent.error.field` and `allowed`, fix the argument, and retry.
- `place_not_found` / `outside_coverage`: Promenade covers New York City only; try a nearby NYC landmark/station or `lat,lon` if in NYC, otherwise tell the user Promenade maps New York City walks only.
- `rate_limited` / `temporarily_unavailable`: wait `structuredContent.error.retry_after_seconds` seconds before resending the call.
