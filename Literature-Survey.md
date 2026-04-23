# Literature Survey / Related Work

## Summary of representative work (replace with papers *you* actually read)

1. **Vosoughi, Roy, Aral (2018)** — *Science*: diffusion of true vs false news on Twitter; motivates **graph + temporal** thinking and measurement rigor.  
2. **EU vs Disinfo / EEAS** — practitioner reports on **disinformation campaigns** and coordinated behavior; motivates analyst workflows and sourcing discipline.  
3. **OWASP Top 10 for LLM Applications** — security risks when embedding LLMs in apps; motivates **policy layers** and not trusting raw model output.  
4. **NIST AI Risk Management Framework (AI RMF)** — governance framing for **Map / Measure / Manage**; motivates documentation pages like Challenges and Conclusion.  
5. **Neo4j Graph Data Science / Cypher documentation** — standard practice for **storing and querying** relationship-rich data in security and fraud use cases.

*[Add 2–3 PDFs your institute expects — title, venue, year, 2–3 lines each — and delete placeholders above if redundant.]*

## Existing tools / technologies
- OSINT aggregators, SIEM/SOAR, threat intel platforms, notebook-based ML, graph databases, cloud LLM APIs.

## Comparison (optional table)

| Aspect | Manual / ad hoc | Enterprise SOAR | **Aegis-G (this project)** |
|--------|------------------|-----------------|-----------------------------|
| Cost | Low | High | Low (open stack) |
| Reproducibility | Variable | High | **Medium–High** (Docker + env) |
| Graph + LLM in one UI | Rare | Sometimes | **Yes (prototype)** |
| RBAC / audit | Often weak | Strong | **Demonstrated** |
| Production readiness | N/A | High | **Not claimed** |

→ [System-Architecture](System-Architecture)