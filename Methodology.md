# Methodology / Working

## Step-by-step system behavior
1. **Operator** opens Next.js app; unauthenticated users hit **login/register** (public routes).  
2. After login, **JWT** is stored client-side (per your app’s pattern) and sent as `Authorization: Bearer`.  
3. **Authorization middleware** checks `public.map.json` / `authz.map.json` for the route + role.  
4. **Threat / forensics / analyst** pages call REST APIs; data is read/written via **SQLAlchemy**.  
5. **Network** page requests `/api/network/...`; backend queries **Neo4j** or returns **demo graph** if empty/unavailable.  
6. **Scan** requests hit `/api/scan/...`; **orchestrator** coordinates policy, fusion, and LLM calls; results persisted per your router design.  
7. **Audit middleware** logs request metadata for accountability.  
8. **WebSocket** (if used) connects browser → FastAPI for push-style updates.

## Algorithms / methods (high level)
- **RBAC rule matching** (prefix / wildcard rules in JSON).  
- **Graph traversal** for campaign lineage / patient-zero style traces (Cypher in Neo4j service).  
- **Heuristic + model-assisted scoring** in orchestrator (exact weights: see code comments / config).  
- **[Optional]** Embedding similarity, stylometry, or ONNX paths — **list only what your branch actually implements.**

## Flowcharts / diagrams
- **[Upload `login-flow.png`, `scan-pipeline.png` here]**  
- Textual fallback: `Login → JWT → API → DB/Neo4j → JSON → UI render`.

## Data flow
- **User input** → HTTPS → FastAPI → validate (Pydantic) → service layer → DB/Neo4j/external API → JSON response → UI state.
