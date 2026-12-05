# Promenade

Use the `promenade` remote MCP tools for walks, loops, landmark lookups, and neighborhood stops in New York City (`nyc`, default), San Francisco (`sf`), and Paris (`paris`). Read the server's available cities at initialization and pass the city's ID as `metro` outside New York City.

- Curated walks, landmark lookups, and neighborhood stops work without login.
- Always surface the clickable `https://promenade.city/...` map link returned by the tool so the walker can open the live sun-and-canopy map.
- Only call `list_saved_walks` or `save_walk` when the user explicitly asks to view or save walks in their Promenade account (uses OAuth 2.1).
