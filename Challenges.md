Challenges & limitations

Architecture & operations
Split stack: Browser talks to Next on one port and often to FastAPI/WS on another. Wrong INTERNAL_API_URL, Docker vs host networking, or backend not running shows up as failed API calls or WebSocket errors until env and processes are aligned.
Secrets & config: .env is not in git. Every environment (local, CI, staging) must duplicate keys (DB, Neo4j, JWT, Gemini, optional MCP). Drift between envs causes “works on my machine” issues.
Neo4j dependency: Graph and some intel flows assume a live Bolt endpoint. Empty DB, schema drift, or connectivity issues force demo/offline paths; behavior differs from a fully seeded graph.

Security & access
RBAC surface: Many routes are protected. Missing/expired JWT returns 401/403; public allowlist must stay in sync with new endpoints or the UI will look “broken” while the API is enforcing policy correctly.
Audit & DB: Audit middleware touches the DB; DB outages can affect request handling depending on how errors are handled.
AI & cost
External LLM (e.g. Gemini): Latency, rate limits, and cost scale with traffic. No key or bad key → degraded or failed AI paths; retries and timeouts need tuning per deployment.
MCP (optional): Extra moving parts (HTTP, auth, tool discovery). Misconfigured MCP env vars should not crash core APIs, but disabled MCP means fewer enrichment paths.

Frontend & DX
Server-side proxy: Next must reach the backend URL it’s configured with (e.g. 127.0.0.1:8000 on host vs http://backend:8000 in Compose). Wrong target → proxy errors until fixed.
WebSockets: Often point straight at the API host/port, not through Next. TLS termination, reverse proxies, and corporate firewalls need explicit WS/WSS rules.

Testing & reproducibility
E2E coverage: Full path (auth → scan → graph → workers) needs stable seeds, DB, and keys; flaky CI is common without containers or fixtures.
Platform differences: Windows vs Linux paths, line endings, and OneDrive/sync folders can affect tooling and file watchers.

Product / research caveats
Demo vs live data: Demo graphs and fallbacks are for UX continuity, not ground truth; analysts must not treat demo subgraphs as verified intelligence.
Attribution limits: Stylometry, graph signals, and model outputs are probabilistic; human review and policy still required for high-stakes decisions.