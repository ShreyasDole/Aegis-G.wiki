# Objectives & Scope

## Project objectives
- Deliver a **working web application** with login, roles, and protected APIs.  
- Persist operational data in a **relational DB**; represent relationships in **Neo4j** where enabled.  
- Provide **detection / scan** endpoints that call a centralized **AI orchestration** layer.  
- Supply **offline/demo graph** behavior when Neo4j is missing so demos still run.  
- Containerize services with **Docker Compose** for one-command bring-up.  
- Document **limitations, ethics, and future work** for academic integrity.

## Scope of the project (in scope)
- Prototype **defensive** workflows: review, graph exploration, scan, policy-assisted AI.  
- Academic / lab deployment; configuration via **environment variables**.  
- Integration with **documented** external APIs (e.g. Gemini) when keys are provided.

## Out of scope
- Production certification, legal attribution claims, or nation-state operational deployment.  
- Crawling the entire public web or real classified feeds.  
- Guaranteed detection accuracy or real-world ground truth.

## Applications / use cases
- **Course demo:** walkthrough of auth → dashboard → network graph → sample scan.  
- **Cyber club / lab:** teaching RBAC, audit, and API design.  
- **Research scaffold:** swap models, add datasets, plug evaluation harness (see [Future-Scope](Future-Scope)).

## Expected outcomes
- Runnable **repo + wiki** for professor review.  
- Clear **architecture narrative** (see [System-Architecture](System-Architecture)).  
- Honest **results and limitations** (see [Results](Results), [Challenges](Challenges)).

