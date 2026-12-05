---
name: walk
description: Plan a sunlit, quiet, tree-lined walk or loop with Promenade
---

Plan a walk matching the user's request (`$ARGUMENTS`) using the `promenade` MCP tools. For a city outside New York City, pass the `metro` ID advertised by the server.

1. **Point-to-point walks:** call `plan_nyc_walk` (`from`, `to`, optional `spare_minutes`, `prefer` as an array such as `["sun", "quiet"]`, `stop`, `stay_in`, `when`, `date`).
2. **Circular loops:** call `plan_flanerie_loop` (`start`, optional `minutes`, `prefer` array, `stop`, `stay_in`, `when`, `date`).
3. **Saving walks:** when the user asks to save a planned walk, call `save_walk` with `walk_url` set to the walk's `canonical_url` so `stay_in`, `when`, `date`, `prefer`, `spare_minutes`, and `stop` save identically.
4. **Curated walks & paging:** call `list_curated_walks` (`borough`, `mode`, `limit`, `offset`), passing `next_offset` as `offset` when paging for more.
5. **Handling errors & previews:**
   - If a tool returns `structuredContent.error.code == "ambiguous_place"`, call again with one candidate's `place` value from `structuredContent.error.candidates`.
   - If `structuredContent.error.code == "rate_limited"`, wait `retry_after_seconds` before retrying.
   - When `routed` is `false`, the answer is a corridor preview without turns: present the estimated time, landmarks, and stops, do not invent street turns, and ALWAYS include the clickable `canonical_url` (`https://promenade.city/...`) so opening it computes the street-by-street walk.
