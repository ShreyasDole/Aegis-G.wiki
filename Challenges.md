#Challenges & limitations

## 1. System architecture

- The application is split across a **Next.js** frontend and a **FastAPI** backend (and optional workers). The browser depends on correct **environment configuration** (API base URL, internal proxy URL in Docker, WebSocket URL). Misconfiguration appears as failed requests or disconnected live features rather than as a single clear “configuration error” in the UI.
- **WebSockets** typically connect directly to the API host and port. They do not automatically follow the same path as HTTP reverse proxies unless explicitly configured. Deployments behind TLS terminators or strict corporate proxies require additional setup (e.g. WSS, sticky sessions, allowed upgrade headers).

## 2. Data stores and consistency

- **Neo4j** is used for graph-oriented views. If the database is unavailable, empty, or not seeded, the product may fall back to **offline or demo graph data** for usability. That behavior must be distinguished from **live operational intelligence** in any demonstration or report.
- **Relational storage** (e.g. PostgreSQL or SQLite, per configuration) holds users, audit logs, and related state. Schema migrations and environment-specific URLs must be applied consistently across development, CI, and production-like environments.

## 3. Security and governance

- Access is governed by **JWT authentication** and **JSON-defined RBAC**. New API routes must be registered in the authorization and public-route maps; otherwise legitimate users may receive **401/403** responses that can be mistaken for application bugs.
- **Secrets** (API keys, database passwords, JWT signing keys) are supplied via environment variables and are **not committed** to version control. Reproducing a teammate’s or professor’s environment requires a secure channel for sharing non-public configuration, not only a `git clone`.

## 4. Artificial intelligence and external services

- Optional integrations (e.g. **large language models**, **MCP servers**) introduce **network dependency, latency, quota limits, and cost**. Outages or invalid keys degrade or disable features that depend on them; the core API may still run with reduced capability.
- Model outputs and graph-derived signals are **assistive**, not authoritative. They do not replace legal, policy, or human judgment for high-stakes decisions (e.g. attribution, enforcement, or public accusations).

## 5. Testing and reproducibility

- End-to-end behavior depends on **multiple services** (API, database, graph DB, optional workers). Without containerized orchestration or documented startup order, local results may differ between machines (e.g. Windows vs Linux, path length, sync folders).
- Automated tests may mock external AI or graph calls; **passing tests do not imply** full validation of production-scale data or adversarial inputs.

## 6. Scope of this document

This wiki page reflects limitations observed at the **application and integration** level. It does not replace a formal threat model, privacy impact assessment, or penetration test. Those should be performed before any production deployment handling sensitive or classified data.

---

*Maintainers: update this page when the deployment topology, auth model, or critical dependencies change materially.*