# System Architecture

## Architecture diagram
**[Upload an image here: e.g. `architecture.png`]**  
Suggested content for your diagram:
- Browser → **Next.js** (UI + server-side `/api` proxy)  
- Next.js → **FastAPI** (`:8000`)  
- FastAPI → **PostgreSQL/SQLite** (ORM), **Neo4j** (Bolt), optional **Redis** if used in your branch  
- FastAPI → **Google Gemini** / optional **MCP** (HTTPS)  
- **WebSocket** clients → FastAPI WS routes  

*Tools: draw.io, Excalidraw, or PowerPoint → export PNG → attach to wiki page.*

## Explanation
The **frontend** handles presentation and calls backend JSON APIs. The **backend** centralizes auth, authorization, business logic, and external AI calls. **Graph** queries isolate campaign/network visualization from transactional user data. **Middleware** applies RBAC and audit consistently.

## Modules / components

| Component | Responsibility |
|-----------|----------------|
| `app/main.py` | App bootstrap, CORS, middleware, router mount |
| `app/routers/*` | REST: auth, admin, threats, forensics, scan, AI, network, … |
| `app/middleware` | JWT + RBAC; audit logging |
| `app/services/*` | Gemini, orchestrator, graph/Neo4j, MCP client, … |
| `app/models` | SQLAlchemy models |
| `frontend/src/app` | Next.js routes, pages, layouts |
| `frontend/src/app/api/[[...slug]]` | Optional proxy to FastAPI |
| `docker-compose.yml` | Multi-service orchestration |

→ [Technologies-Used](Technologies-Used)