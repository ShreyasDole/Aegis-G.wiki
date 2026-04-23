
## 1. High-level architecture

- **Backend:** Python **FastAPI** application exposing REST APIs under `/api/...`, optional **WebSocket** endpoints for live updates, and OpenAPI documentation (`/docs`, `/redoc`).
- **Frontend:** **Next.js** (React) single-page application served separately in development and production; the UI calls backend APIs (often via a server-side proxy so secrets and internal URLs stay off the browser).
- **Data:** A **relational database** (configurable, e.g. SQLite for local work or PostgreSQL in composed environments) for users, sessions, audit metadata, and application entities; **Neo4j** for graph-style network and campaign views where configured.
- **Deployment:** **Docker** and **Docker Compose** at the repository root (and additional compose files under `deployment/`) to run API, frontend, databases, and supporting services with consistent networking and environment variables.

## 2. Backend implementation

| Area | Role |
|------|------|
| **`app/main.py`** | Application entry: lifespan hooks (DB table creation, optional seeding), CORS, middleware order, static mounts, router registration. |
| **`app/routers/`** | Feature routers: system health, authentication, admin, AI (policies, chat, insights), analyst workflows, **graph/network** (`/api/network`), threats, forensics, intelligence sharing, **detection/scan** (`/api/scan`), WebSocket routes. |
| **`app/middleware/`** | **Authorization** middleware (JWT + JSON RBAC map) and **audit** middleware (request/response logging to the database where enabled). |
| **`app/authz.py`**, **`app/authz.map.json`**, **`app/public.map.json`** | Declarative rules for which roles may call which routes, and which paths are public (e.g. health, login). |
| **`app/config.py`** | Central **Pydantic Settings** object: API keys, DB URLs, Neo4j, JWT, CORS, optional MCP-related fields, loaded from environment and `.env` where present. |
| **`app/models/`** | SQLAlchemy ORM models and session/engine setup. |
| **`app/services/`** | Domain logic: e.g. **Gemini** client, **AI orchestration** (fusion, policy, stylometry), **graph/Neo4j** service and **offline demo graph** fallbacks, optional **MCP client**, cache, audit helpers. |
| **`app/workers/`** | Asynchronous or stream-oriented ingestion paths that invoke orchestration and persistence rather than duplicating logic in routers. |
| **`app/schemas/`** | Pydantic request/response models shared by routers and services. |

Startup behavior includes idempotent **schema creation**, optional **default user seeding** (development-oriented), and best-effort **Neo4j demo seeding** so empty graphs do not block demonstrations.

## 3. Frontend implementation

| Area | Role |
|------|------|
| **`frontend/`** | Next.js project: `src/app/` routes (App Router), shared components, client-side data fetching, and environment-driven API/WebSocket base URLs. |
| **`frontend/src/app/api/`** | Optional **server-side API proxy** so browser calls to `/api/...` are forwarded to the FastAPI base URL configured at build/runtime (`INTERNAL_API_URL` / `BACKEND_URL`), improving error visibility when the backend is unreachable. |
| **`frontend/next.config.js`** | Build and security headers; API routing strategy aligned with the proxy above. |

The UI is organized around operational views (e.g. network/graph, forensics, policy, red-team style tooling) that consume the same authenticated APIs as any other REST client.

## 4. Security implementation

- **Authentication:** JWT issuance and verification in **`app/auth/`**; tokens sent on API requests via `Authorization: Bearer ...`.
- **Authorization:** Every non-public request passes through middleware that resolves the user’s role and checks **`authz.map.json`**; failures return structured **401/403** JSON responses.
- **Audit:** Middleware records request metadata (and optionally bodies for mutating methods) for accountability and debugging.

## 5. AI and detection implementation

- **Scan / detection** flows are implemented in **`app/routers/detection.py`** and delegated to **`app/services/ai/orchestrator.py`** (and related fusion, policy, and Gemini modules) so that scoring, policy checks, and persistence follow one pipeline where possible.
- **Optional MCP** integration lives in **`app/services/mcp_client.py`** and is gated by configuration so the API can run without remote MCP servers.

## 6. Configuration and secrets

- Runtime behavior is driven by **environment variables** (and a local **`.env`** file for developers). Secrets are **not** committed to Git; reproducing a full stack requires copying a vetted env template and filling in keys (database, Neo4j, Gemini, JWT secret, etc.).
- **CORS** and optional **localhost regex** behavior are tuned for local multi-port development while remaining explicit enough for staging templates.

## 7. How to run (summary)

1. Start backing services (relational DB, Neo4j) as defined in **Docker Compose** or local installs.  
2. Start the **FastAPI** application (port commonly **8000** in documentation).  
3. Start the **Next.js** dev server or production build (commonly **3000**).  
4. Point the frontend’s **internal/proxy** base URL at the running API.