# RSO 2026/27 requirements traceability

How CompanyCentral covers the *Cloud Computing Services* (RSO 2026/27)
requirements. The requirement list follows the team's summary of the official
assessment criteria. Check it against the official course materials before
each submission.

**Status legend:**

- **Planned:** designed and documented, nothing in the repositories yet.
- **Scaffolded:** repository structure, contracts, configuration or pipeline
  skeleton exist, but no working feature.
- **Implemented:** works and has been verified as described in the
  *Verification* column. Only mark a row Implemented with a link to the evidence
  (pull request, CI run, URL).

*Last reviewed: 2026-12-15.*

## Mandatory

| # | Requirement | Repositories | Intended implementation | Verification | Status |
|---|---|---|---|---|---|
| M1 | At least two microservices per team member (four for our team) | `service-identity`, `service-access`, `service-workflow`, `service-inventory`, `service-production` | Five independently deployable Node.js services, each with its own image and Helm release | Five Deployments running in the cluster; each image built by CI | Scaffolded (all five services run: `service-identity` with features; `service-workflow`, `service-inventory`, `service-production` baselines merged, `service-access` baseline in [service-access#10](https://github.com/RSOcc26/service-access/pull/10); no domain features in the four business services yet) |
| M2 | Graphical user interface | `web` | React Hub shell plus UI modules for Workflow, Inventory and Production | Demo of the end-to-end scenario in a browser on the public URL | Scaffolded (sign-in, profile, company creation and switcher, members and invitations, platform-admin user pages; no application modules in `web/src/apps`) |
| M3 | Database per service | all services, `deploy` | One PostgreSQL database and credentials per service ([ADR-0001](adr/0001-multi-tenancy.md)) | Each service's config points only to its own database; no shared credentials in `deploy` values | Scaffolded (one database with `_migrator` and `_app` roles per service in Compose and CloudNativePG; each service's values point only to its own; only `service-identity` and `service-access` have tenant data) |
| M4 | Communication between microservices | `service-workflow`, `service-inventory`, `service-production`, `gateway` | REST (gateway → services, production → inventory) and Kafka events with outbox | Releasing a work order creates an execution in Production and a reservation in Inventory; visible in logs with one correlation ID | Scaffolded (gateway → `service-identity` REST; `service-access` consumes `identity.company.created`; workflow, inventory and production consumers have no handlers yet) |
| M5 | Deployment on Kubernetes | `deploy` | Helm chart per service, platform manifests for PostgreSQL and Kafka, on Azure AKS Free tier ([ADR-0004](adr/0004-cloud-provider.md)) | `helm list` and `kubectl get pods` show all releases healthy | Scaffolded (on 2026-12-15 web, gateway, `service-identity`, `service-workflow`, `service-inventory`, `service-production`, PostgreSQL, Kafka and Keycloak Running in `companycentral-dev`, deploys [workflow](https://github.com/RSOcc26/service-workflow/actions/runs/49635635122), [inventory](https://github.com/RSOcc26/service-inventory/actions/runs/49635655158), [production](https://github.com/RSOcc26/service-production/actions/runs/49635670888); `service-access` not deployed yet; the cluster runs on demand) |
| M6 | Publicly accessible cloud deployment | `deploy` | Managed Kubernetes cluster on Azure AKS ([ADR-0004](adr/0004-cloud-provider.md)) with Traefik Ingress, sslip.io DNS and cert-manager TLS | Public HTTPS URL reachable from outside; certificate valid | Implemented ([DevOps 4](DevOps/04-platform-keycloak-first-deploy.md): `https://dev.<ip>.sslip.io` with a Let's Encrypt certificate, 2026-11-24; reachable only while the cluster is started) |
| M7 | Technical documentation | all, especially `.github/docs` | Architecture document, ADRs, per-service READMEs, OpenAPI documents, this table | Documents reviewed before submission; links resolve | Scaffolded |

## Prioritized optional

| # | Requirement | Repositories | Intended implementation | Verification | Status |
|---|---|---|---|---|---|
| O1 | OpenAPI documentation | all services, `gateway` | `src/api/openapi.yaml` (OpenAPI 3.1) per service, served at `/api-docs`; gateway aggregates | `GET /api-docs` on every service; contract lint in CI | Scaffolded (every service serves `/api-docs`, operational endpoints only outside identity; no gateway aggregation) |
| O2 | CI/CD | `.github`, all repositories | Reusable workflows: lint/test/build, image build, publish to GHCR, Helm deploy | Green checks on pull requests; image in GHCR; deploy job log | Implemented (shared CI; every repository with an image publishes to GHCR and deploys to dev with Helm: [identity CI run](https://github.com/RSOcc26/service-identity/actions/runs/45499298605), [DevOps 5](DevOps/05-continuous-deployment.md); the deploy step is skipped while the cluster is stopped) |
| O3 | Helm charts | `deploy` | Shared service chart with per-service, per-environment values | `helm lint` and `helm template` in CI; successful install | Implemented (`helm lint` and `helm template` in [deploy Validate run](https://github.com/RSOcc26/deploy/actions/runs/49513983823); installed on AKS, [DevOps 4](DevOps/04-platform-keycloak-first-deploy.md)) |
| O4 | Multi-tenancy | all services, `gateway` | Shared tables with `tenant_id` and PostgreSQL RLS; gateway validates membership ([ADR-0001](adr/0001-multi-tenancy.md)) | Integration tests: tenant A cannot read or modify tenant B's rows; forged tenant header is rejected | Scaffolded (`service-identity` and `service-access`: RLS with integration tests that a tenant cannot read or write another tenant's rows; gateway checks membership; forged-header test and tenant tables in the other services missing) |
| O5 | Health checks | all services, `gateway`, `deploy` | `/health/live`, `/health/ready`; Kubernetes liveness and readiness probes | Probes configured in chart; readiness fails when DB is down | Scaffolded (endpoints in `gateway` and every service, chart probes; readiness checks the database only) |
| O6 | Fault tolerance | all services, `gateway` | Timeouts, retries for idempotent calls, outbox, idempotent consumers, dead-letter topics, circuit breaker in gateway | Demo: stop Inventory, release a work order, start Inventory, it catches up from its committed offset | Scaffolded (gateway timeouts and one retry for idempotent calls; outbox in every service; idempotent consumers with retries and dead-letter topics; no circuit breaker, no outage demo) |
| O7 | Configuration management | all services, `deploy` | 12-factor env vars; `.env.example`; ConfigMaps and Secrets from Helm values | Same image runs locally and in the cluster with different values | Scaffolded |
| O8 | Event streaming / messaging | `service-workflow`, `service-inventory`, `service-production`, `deploy` | Kafka topics per service, outbox relay, consumer groups | Events visible on the topics; consumer lag metrics; replay after a service outage | Scaffolded (outbox relay in every service; consumers with inbox and dead-letter topics in access, workflow, inventory and production; only `identity.company.created` is handled, by access) |
| O9 | Centralized logging | all services, `deploy` | Structured JSON logs to stdout, collected by Grafana Alloy into Loki | Search logs of one request across services by correlation ID | Scaffolded (every service logs JSON with the request ID; Loki and Alloy values in `deploy/monitoring`, not installed) |
| O10 | Metrics | all services, `deploy` | `/metrics` (Prometheus format), kube-prometheus-stack, ServiceMonitors | Grafana dashboard showing request rate and errors per service | Scaffolded (`/metrics` in `gateway` and every service; ServiceMonitors off in dev until kube-prometheus-stack is installed; no dashboard) |

## Additional point opportunities

| # | Requirement | Repositories | Intended implementation | Verification | Status |
|---|---|---|---|---|---|
| A1 | API gateway | `gateway` | Custom Node.js gateway; Kong/Traefik evaluated in `gateway/docs/request-handling.md` | All `/api/*` traffic passes the gateway; rate limit returns `429` | Scaffolded (routing, token validation, membership checks, signed context, timeouts work; rate limiting not built) |
| A2 | OAuth2/OIDC-based IAM | `service-identity`, `gateway`, `deploy` | Keycloak as OIDC provider ([ADR-0002](adr/0002-identity-provider.md)); authorization code flow with PKCE in `web`; gateway validates tokens against Keycloak's JWKS | Login via OIDC flow; gateway validates tokens | Implemented ([DevOps 4](DevOps/04-platform-keycloak-first-deploy.md): registration and sign-in through Keycloak at `/idp` on the public URL, code flow with PKCE, gateway validates tokens; user administration per [ADR-0003](adr/0003-user-lifecycle.md)) |
| A3 | Terraform | `deploy` | Optional `deploy/terraform` for the AKS cluster ([ADR-0004](adr/0004-cloud-provider.md)) | `terraform plan` in CI | Implemented (`deploy/terraform` manages AKS and the CI identity, [DevOps 3](DevOps/03-terraform-and-github-identity.md); `terraform plan` against the live infrastructure in [deploy Validate run](https://github.com/RSOcc26/deploy/actions/runs/49513983823)) |
| A4 | Intermediate project presentation | n/a | Present the architecture, the deployed skeleton and the first flow | Presentation held | Planned |
