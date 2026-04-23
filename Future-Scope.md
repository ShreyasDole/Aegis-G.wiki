# Future Scope

## 1. Platform and reliability

- **Container-first CI:** Automated build, lint, and integration tests on every pull request using the same Docker Compose (or Kubernetes) manifests used locally.
- **Observability:** Structured logging, distributed tracing, and metrics (e.g. request latency, queue depth, LLM token usage) for operators and cost tracking.
- **Configuration management:** Centralized secrets (vault, cloud secret manager), non-secret config in versioned templates, and environment parity checks between dev and staging.

## 2. Security and compliance

- **Formal threat model** and data-flow diagrams covering auth, audit logs, file uploads, and third-party APIs.
- **Hardening:** Rate limiting, IP allowlists where appropriate, WAF integration, dependency scanning, and periodic penetration testing.
- **Privacy and retention:** Data minimization, retention policies, and export/delete workflows if the system stores personal data subject to regulation.

## 3. Intelligence pipeline

- **Streaming ingestion:** Higher-throughput ingestion (Kafka, Redis streams, or cloud-native queues) with backpressure and dead-letter queues.
- **Richer graph model:** Additional relationship types, temporal edges, confidence on edges, and integration with external entity-resolution services.
- **Evaluation harness:** Labeled corpora and metrics for detection, clustering, and attribution components; regression tests when models or policies change.

## 4. AI and policy

- **Model lifecycle:** Versioned prompts, A/B evaluation, fallback models, and cost budgets per tenant or campaign.
- **Policy as code:** Stronger guarantees on what the LLM is allowed to output; automated policy tests tied to compliance requirements.
- **Human-in-the-loop workflows:** Analyst review queues, explainability summaries, and audit trails for overrides and escalations.

## 5. User experience and collaboration

- **Role-specific dashboards** for analysts vs administrators vs read-only stakeholders.
- **Collaboration:** Shared cases, comments, and handoff between teams with full audit history.
- **Internationalization** and accessibility improvements if the product targets broader users or public-sector deployments.

## 6. Deployment and scale

- **Kubernetes manifests** (or Helm charts) with health checks, autoscaling, and zero-downtime migrations.
- **Multi-region or hybrid** patterns for latency-sensitive graph queries and resilience.
- **On-prem / air-gapped** bundles where external AI APIs are replaced or proxied by approved internal inference endpoints.

## 7. Research directions

- **Adversarial robustness** of multimodal detection under distribution shift and deliberate evasion.
- **Federated or privacy-preserving learning** where raw content cannot be centralized.
- **Cross-lingual and cross-platform** coordination detection with shared embedding or graph alignment methods.
