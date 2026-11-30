---
name: walk
description: Plan a sunlit, quiet, tree-lined New York City walk or circular loop with Promenade
---

Plan a New York City walk matching the user's request (`$ARGUMENTS`) using the `promenade` MCP tools:

1. For point-to-point walks, call `plan_nyc_walk` (`from`, `to`, `prefer`, `spare_minutes`, optional `stop`).
2. For destinationless circular loops, call `plan_flanerie_loop` (`start`, `minutes`, `prefer`, optional `stop`).
3. Present the walk highlights, street-by-street path or corridor landmarks/stops, and ALWAYS include the clickable `https://promenade.city/...` link so the walker can open the interactive sunlit map and mobile compass.
