# Architecture decision records

Cross-cutting decisions for CompanyCentral that involve a real trade-off.
Stack defaults (Node.js, React, PostgreSQL, REST/OpenAPI, Apache Kafka, Kubernetes,
Helm, GHCR) are described in [architecture.md](../architecture.md) instead.

Each record states its context, the options, the decision and the
consequences. Status is *Proposed* or *Accepted*.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-multi-tenancy.md) | Multi-tenant data isolation | Accepted |
| [0002](0002-identity-provider.md) | Identity provider: custom or external OIDC | Accepted |
| [0003](0003-user-lifecycle.md) | User lifecycle: administration and Keycloak consistency | Accepted |
| [0004](0004-cloud-provider.md) | Cloud provider and cost | Accepted |
| [0005](0005-feature-permissions.md) | Per-user feature permissions | Accepted |
