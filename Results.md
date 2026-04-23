
---

## PAGE: `Results`

```markdown
# Results & Output

## Screenshots
**[Insert: `login.png`, `dashboard.png`, `network-graph.png`, `scan-result.png`, `forensics.png`]**  
Caption each: what scenario, which role, which environment (local / Docker).

## Performance metrics *(if measured)*
| Metric | Setup | Value | Notes |
|--------|--------|-------|-------|
| API latency (p95) | [local / Docker] | [X ms] | Endpoint: `/api/...` |
| Scan duration | [file size] | [Xs] | Includes LLM round-trip |
| Neo4j query time | [nodes/edges approx] | [X ms] | Campaign view |

*If not measured, write: “Not formally benchmarked; prototype prioritizes correctness over performance tuning.”*

## Observations
- RBAC correctly blocks **[viewer / anonymous]** from **[admin route]** in tests.  
- Demo graph appears when Neo4j is **[empty / down]** — good for demo, must label in presentation.  
- LLM output varies with **temperature / prompt** — document for fairness.

## Sample outputs
**[Paste redacted JSON from `/api/system/health` or anonymized scan response]** or attach screenshot of formatted UI.

→ [Challenges](Challenges)