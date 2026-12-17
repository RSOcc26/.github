# CompanyCentral: intermediate presentation

*RSO 2026/27 · team RSOcc26 · 2026-12*

Talk outline. Each `---` marks a new "page". Commands use placeholders for values
that change per person or per rebuild: `<ip>`, `<your-email>`.

**Live demo:** `https://dev.<ip>.sslip.io` (on 2026-11-24: `dev.68-210-93-25.sslip.io`).
Start the cluster about 10 minutes before the talk: `az aks start -g rso-rg -n rso-cluster`.

| # | Page |
|---|---|
| 1 | What we are building and how it is laid out |
| 2 | Azure: why AKS, and how we keep it inside the student credit |
| 3 | Terraform: the cluster as code, and CI access without secrets |
| 4 | Kubernetes bootstrap: Ingress, TLS, operators, Secrets |
| 5 | Helm: one chart for all workloads, values per environment |
| 6 | CI/CD: from merge to running pod |
| 7 | The official grading list (1–24): coverage and gaps |
| 8 | Mandatory requirements: done, and still to do |
| 9 | Optional requirements we will finish |
| 10 | Extra points we are aiming for |
| 11 | Demo script and next steps |

---

## 1. What we are building and how it is laid out

**CompanyCentral** is a multi-tenant platform for small manufacturing companies.
A Hub handles users, companies, memberships and permissions. Business apps plug
into it. The first milestone is work orders, inventory and production.

```text
 browser ──HTTPS──▶ Azure LB (public IP) ──▶ Traefik Ingress
                                              ├─ /      ─▶ web (React, nginx)
                                              ├─ /idp/* ─▶ Keycloak (OIDC)
                                              └─ /api/* ─▶ gateway ──REST──▶ service-identity
                                                                         ├─▶ service-access
                                                                         ├─▶ service-workflow
                                                                         ├─▶ service-inventory
                                                                         ├─▶ service-production
                                                                         └─▶ service-analytics (planned, M3)
 cluster-internal: PostgreSQL (CloudNativePG, 1 database per service)
                   Kafka (Strimzi, 1 topic + 1 dead-letter topic per service)
                   workflow / inventory / production events ──▶ service-analytics (read model)
```

**One GitHub repository per deployable unit** in the [RSOcc26](https://github.com/RSOcc26) organization:
`web`, `gateway`, five `service-*`, `deploy` (all infrastructure) and `.github` (shared CI, docs).

- **Why:** each service has its own pipeline, image and release. That is what
  "independently deployable" means in practice.
- **Alternative: a monorepo.** Simpler to refactor across services, but CI would
  need path filters to avoid building everything on every change, and it is
  easy to couple services by accident. We picked polyrepo and accepted a small
  cost: the shared CI lives in `.github/.github/workflows/reusable-*.yml`.
- **Application repositories hold no deployment config, and `deploy` holds no
  application code.** A values change never touches service code, and the
  other way round.

**Stack:** Node.js 24, React (Vite), PostgreSQL, Apache Kafka, Keycloak, Docker,
Kubernetes + Helm, GitHub Actions, GHCR. The decisions are recorded as ADRs in
`.github/docs/adr/`:

| ADR | Decision |
|---|---|
| 0001 | Multi-tenancy: shared tables + `tenant_id` + PostgreSQL row-level security (RLS) |
| 0002 | Keycloak as an external OIDC provider; no passwords in our services |
| 0003 | User lifecycle (who creates and deletes accounts in Keycloak) |
| 0004 | Azure AKS Free tier, run on demand |
| 0005 | Per-user feature permissions instead of roles |

---

## 2. Azure: why AKS, and how we keep it inside the student credit

*Source: [ADR-0004](adr/0004-cloud-provider.md), [DevOps 2](DevOps/02-cluster-ingress-tls.md)*

### Why Azure AKS

| Option | Why yes / why no |
|---|---|
| **Azure AKS, Free tier** ✅ | Free control plane. Azure for Students gives USD 100 per student with no card. Recommended for the course |
| Google GKE | USD 300 credit, but it expires after 90 days and needs a card |
| AWS EKS | USD 73/month for the control plane alone. Too expensive |
| DigitalOcean | The Student Pack credit ended in 2026 |

The decision was about **money first**. We have USD 100 **once** per student,
not per month. Two nodes running all the time would use it up in about 17 days.

### What we run

| Setting | Value | Why |
|---|---|---|
| Cluster / RG | `rso-cluster` / `rso-rg` | |
| Region | Austria East | An Azure Policy on student subscriptions allows only five regions; West Europe is blocked |
| Tier | Free | Standard costs ~USD 73/month for an uptime SLA we do not need |
| Nodes | 2× `Standard_DS2_v2` (2 vCPU, 7 GiB), autoscaler 2–5 | Our stack (Kafka, PostgreSQL, Keycloak, 7 workloads, monitoring) needs ~5.6 GiB of requests |
| Kubernetes | 1.36, automatic patch upgrades | Strimzi needs 1.32+ |

### The main trick: run on demand

```sh
az login --tenant <tenant-id>              # university tenant; the session expires after 30 days
az aks start -g rso-rg -n rso-cluster      # ~5 min; nodes cost ~USD 0.27/h together
az aks get-credentials -g rso-rg -n rso-cluster   # writes ~/.kube/config
kubectl get nodes -o wide
# ... work, demo ...
az aks stop -g rso-rg -n rso-cluster       # deallocates the VMs; everything installed stays
```

- **Why:** compute is the biggest cost. At ~40 hours a month we pay about USD 8
  for compute plus ~USD 30 that keeps billing while stopped (load balancer,
  public IP, disks). The credit lasts about 2.5 months per student, and we have
  two subscriptions.
- **Consequence:** the app is reachable only while the cluster runs. CD knows
  this (page 6).
- **Budget alerts** at 50 % and 90 % of the credit. No payment method is ever added.

### DNS and TLS without a domain

`dev.68-210-93-25.sslip.io` resolves to `68.210.93.25`, with no setup and no cost.
Let's Encrypt issues a real certificate for it through an HTTP-01 challenge.

- **Alternative: buy a domain.** It costs money and adds DNS setup.
  **Fallback:** `duckdns.org`, which is free and on the Public Suffix List. We
  would switch if Let's Encrypt rate-limits sslip.io, since all sslip.io users
  share one limit.
- **Downside:** the host name contains the IP. A rebuilt load balancer means a new
  host name in three places (edge, Keycloak, gateway and web values).

---

## 3. Terraform: the cluster as code, and CI access without secrets

*Source: [DevOps 3](DevOps/03-terraform-and-github-identity.md), code: `deploy/terraform/`*

| File | Contents |
|---|---|
| `versions.tf` | Provider `azurerm ~> 5.14`, remote state backend |
| `main.tf` | Resource group + `import` blocks |
| `aks.tf` | The AKS cluster |
| `github-identity.tf` | Managed identity for GitHub Actions + federated credentials + roles |
| `.terraform.lock.hcl` | Pinned provider checksums (committed) |

**Why Terraform:** `terraform plan` shows the exact difference between the code and
what is running before anything changes. A shell script of `az` commands cannot
detect drift, and running it twice fails or creates duplicates.
*Alternative: Bicep/ARM* only works on Azure. Terraform is the industry default,
and it is requirement A3.

### Step 1: remote state (the only resource made by hand)

```sh
az provider register -n Microsoft.Storage --wait     # off by default on a new student subscription
az storage account create -g rso-rg -n rsocc26tfstate -l austriaeast \
  --sku Standard_LRS --min-tls-version TLS1_2 --allow-blob-public-access false
az storage container create --account-name rsocc26tfstate -n tfstate --auth-mode login
az role assignment create --assignee $(az ad signed-in-user show --query id -o tsv) \
  --role "Storage Blob Data Contributor" \
  --scope $(az storage account show -g rso-rg -n rsocc26tfstate --query id -o tsv)
```

```hcl
# deploy/terraform/versions.tf
backend "azurerm" {
  resource_group_name  = "rso-rg"
  storage_account_name = "rsocc26tfstate"
  container_name       = "tfstate"
  key                  = "companycentral.tfstate"
  use_azuread_auth     = true          # Entra ID, no storage account keys
}
```

- **Why remote:** both of us and CI see the same state, and Terraform **locks**
  it during a run. A local `terraform.tfstate` exists on one laptop only. It also
  holds the cluster's credentials, so it must never go to Git.
- **Why by hand:** Terraform cannot store its state in a storage account that does
  not exist yet.

### Step 2: adopt the existing cluster instead of recreating it

The cluster had been created in the portal and Traefik was already running on it.
Recreating it would have deleted the add-ons and changed the public IP.

```hcl
# deploy/terraform/main.tf
import {
  to = azurerm_kubernetes_cluster.main
  id = "/subscriptions/${var.subscription_id}/resourceGroups/rso-rg/providers/Microsoft.ContainerService/managedClusters/rso-cluster"
}
```

```sh
cd deploy/terraform
export TF_VAR_subscription_id=$(az account show --query id -o tsv)   # not written in any file
terraform init
terraform plan -generate-config-out=aks.tf    # writes >100 live settings; we cut it down by hand
terraform plan -out=import.tfplan             # goal: "2 to import, 0 to add, 0 to change, 0 to destroy"
terraform apply import.tfplan && rm import.tfplan
terraform plan                                # "No changes."
```

Excerpt of the reduced `aks.tf`, keeping only settings we actually choose:

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  name     = "rso-cluster"
  sku_tier = "Free"                       # no control-plane fee (ADR-0004)
  automatic_upgrade_channel = "patch"     # so the version is not pinned (would show drift)
  oidc_issuer_enabled       = true
  workload_identity_enabled = true

  default_node_pool {
    name                 = "agentpool"
    vm_size              = "Standard_DS2_v2"
    auto_scaling_enabled = true
    min_count            = 2
    max_count            = 5
  }

  network_profile {
    network_plugin      = "azure"
    network_plugin_mode = "overlay"       # pod IPs do not use up VNet addresses
  }

  lifecycle {
    ignore_changes  = [default_node_pool[0].node_count]  # the autoscaler owns it
    prevent_destroy = true                # a plan that would delete the cluster fails
  }
}
```

- **Why a saved plan (`-out`):** `apply` applies exactly what was reviewed and needs
  no interactive `yes`. If Azure changed in the meantime, it refuses (`Saved plan is stale`).

### Step 3: GitHub Actions signs in to Azure without a secret

```hcl
# deploy/terraform/github-identity.tf (shortened)
resource "azurerm_user_assigned_identity" "github" { name = "rso-github-actions" ... }

resource "azurerm_federated_identity_credential" "github" {
  for_each = local.federated_subjects          # 7 repos × {dev, prod} + deploy PRs = 15
  issuer   = "https://token.actions.githubusercontent.com"
  audience = ["api://AzureADTokenExchange"]
  subject  = each.value   # "repo:RSOcc26@345155378/gateway@1428425800:environment:dev"
}
# roles: AKS Cluster User (helm), Reader on rso-rg + Blob Data Contributor (terraform plan)
```

How it works: a workflow job gets a signed OIDC token from GitHub. Azure trades
it for a ~1 h Azure token, but only if the subject (organization, repository,
environment) matches a federated credential exactly.

- **Why not a client secret or a kubeconfig in GitHub Secrets:** those stay valid
  for months and leak with any workflow that can read them. A federated token
  leaves nothing to leak or rotate.
- **Why a managed identity, not an app registration:** the university tenant does
  not let students create app registrations.
- **Why the numeric IDs in the subject:** GitHub includes them by default. A
  repository deleted and recreated under the same name gets a new ID and is not
  trusted. We learned this from a failed run (`AADSTS700213`).

```sh
gh variable set AZURE_CLIENT_ID --org RSOcc26 --visibility all \
  --body "$(terraform -chdir=deploy/terraform output -raw github_client_id)"
# same for AZURE_TENANT_ID and AZURE_SUBSCRIPTION_ID. They are IDs, not secrets.
```

**In CI:** every PR to `deploy` runs `terraform fmt -check`, `validate` and a
`plan` against the live infrastructure (`deploy/.github/workflows/validate.yml`).
`apply` stays a manual step after the plan has been reviewed.

*Gap for item 22:* the criteria ask for Terraform *modules*. Moving the GitHub
identity into `terraform/modules/github-identity` would cover it (state move with `moved` blocks, no change in Azure).

---

## 4. Kubernetes bootstrap: Ingress, TLS, operators, Secrets

*Source: `deploy/k8s/README.md`, [DevOps 2](DevOps/02-cluster-ingress-tls.md) and [4](DevOps/04-platform-keycloak-first-deploy.md)*

This setup runs once per cluster. Everything after it is a Helm release of our
own charts. **All versions are pinned**, so a rebuild installs exactly the same software.

| Component | Version | Role | Alternative and why not |
|---|---|---|---|
| Traefik | chart 42.1.3 | Ingress controller, the only public entry point | ingress-nginx: retired by the Kubernetes project in 2026 |
| cert-manager | v1.21.2 | Let's Encrypt certificates, renewal | Azure-managed certificates need Application Gateway (paid) |
| CloudNativePG | chart 0.29.1 | Runs PostgreSQL from a `Cluster` resource | Azure Database for PostgreSQL: monthly fee per server, provider lock-in |
| Strimzi | 1.3.0 (Kafka 4.3.1, KRaft) | Runs Kafka, topics and users from resources | Azure Event Hubs (Kafka API): paid, provider-specific |

```sh
cd deploy
kubectl apply -f k8s/namespaces.yaml        # companycentral-dev, companycentral-prod, monitoring

helm repo add traefik https://traefik.github.io/charts
helm repo add jetstack https://charts.jetstack.io
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm repo update

helm upgrade --install traefik traefik/traefik --version 42.1.3 -n traefik --create-namespace --wait
kubectl get svc -n traefik traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}'   # the public IP

helm upgrade --install cert-manager jetstack/cert-manager --version v1.21.2 \
  -n cert-manager --create-namespace --set crds.enabled=true --wait

helm upgrade --install cnpg cnpg/cloudnative-pg --version 0.29.1 -n cnpg-system --create-namespace --wait
helm upgrade --install strimzi oci://quay.io/strimzi-helm/strimzi-kafka-operator --version 1.3.0 \
  -n strimzi --create-namespace --set 'watchNamespaces={companycentral-dev,companycentral-prod}' --wait
```

- **`upgrade --install`** installs the first time and upgrades later, so every
  command is safe to run again.
- **Traefik's Service is `type: LoadBalancer`**, so Azure gives it a public IP.
  That IP is the only thing exposed. Services are `ClusterIP`, reachable inside the cluster only.
- **`crds.enabled=true`** installs cert-manager's resource types. Without it the
  edge chart fails with "no matches for kind ClusterIssuer".
- **`watchNamespaces`:** without it Strimzi ignores our `Kafka` resources and
  the release times out.
- **Why operators at all:** PostgreSQL and Kafka become plain YAML in our own chart,
  including one database and two roles per service and one Kafka user per client.
  It costs nothing extra and runs on any Kubernetes.

### Secrets never go into Git

```sh
scripts/create-secrets.sh companycentral-dev     # random passwords → Kubernetes Secrets; skips existing ones
kubectl get secrets -n companycentral-dev
```

It creates `pg-<svc>-migrator`, `pg-<svc>-app` and `<svc>-database` (connection URLs)
for each service, plus the gateway's signing key, the Keycloak admin and the
Keycloak client secret. Strimzi generates the Kafka passwords itself (`kafka-<client>`).

- *Alternatives:* Sealed Secrets, External Secrets with Azure Key Vault. Both are
  better for a team that keeps secrets in Git. For two people and a cluster we can
  rebuild, an idempotent script is enough. **Planned upgrade if prod becomes
  permanent:** External Secrets + Key Vault.

### Two-step TLS

1. Install `edge` with the Let's Encrypt **staging** issuer. Mistakes cost nothing (generous limits, untrusted certificate).
2. Switch to **production**. `helm/values/dev/edge.yaml` now selects it by default:

```yaml
clusterIssuer:
  name: letsencrypt-prod
  create: true           # dev creates the cluster-wide issuer; prod reuses it
  server: https://acme-v02.api.letsencrypt.org/directory
```

```sh
curl -s -o /dev/null -w '%{http_code} %{ssl_verify_result}\n' https://dev.<ip>.sslip.io/   # "200 0" → trusted
```

---

## 5. Helm: one chart for all workloads, values per environment

*Code: `deploy/helm/`*

```text
helm/
  charts/
    service/    generic chart: Deployment, Service, ConfigMap, migration Job, ServiceMonitor
    platform/   PostgreSQL (CNPG Cluster + Database) and Kafka (Kafka, KafkaTopic, KafkaUser)
    keycloak/   Keycloak + realm JSON + login theme (the same files Compose mounts)
    edge/       Ingress + ClusterIssuer
  values/
    common/<workload>.yaml    image, env, Secret references (all environments)
    dev/<workload>.yaml       tag: main, debug logs, ServiceMonitor on
    prod/<workload>.yaml      pinned versions
```

**One `service` chart serves all 7 workloads.** The services differ only in
image, environment variables and Secrets, so they differ only in values.

- *Alternative: a chart per repository.* Seven copies of nearly identical
  templates, which drift apart over time. *Alternative: Kustomize.* Fine for
  overlays, but has no release history or rollback, and we wanted both.

### Values layering (`helm/values/common/service-identity.yaml`)

```yaml
image:
  repository: ghcr.io/rsocc26/service-identity
env:                                  # → ConfigMap (12-factor)
  KAFKA_BROKERS: companycentral-kafka-kafka-bootstrap:9092
  TENANT_CONTEXT_JWKS_URL: http://gateway/.well-known/jwks.json
  IDP_ADMIN_URL: http://keycloak/idp/admin/realms/companycentral
secretEnv:                            # → env from existing Secrets, never values in Git
  DATABASE_URL:      { secretName: identity-database, key: url }
  IDP_CLIENT_SECRET: { secretName: identity-idp-client, key: secret }
  KAFKA_PASSWORD:    { secretName: kafka-identity, key: password }
```

### Secure by default (`helm/charts/service/values.yaml`)

```yaml
podSecurityContext:
  runAsNonRoot: true
  seccompProfile: { type: RuntimeDefault }
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true        # only /tmp is writable (emptyDir)
  capabilities: { drop: [ALL] }
probes:
  liveness:  { path: /health/live }   # restart if the process hangs
  readiness: { path: /health/ready }  # remove from the Service while the DB is unreachable
resources:
  requests: { cpu: 50m, memory: 128Mi }
  limits:   { memory: 256Mi }         # no CPU limit: avoids throttling, memory limit avoids noisy neighbours
```

The Deployment template has a `checksum/config` annotation. A change to the
ConfigMap alone therefore restarts the pods; otherwise they would keep the old
environment.

### Database per service in the `platform` chart

```yaml
# helm/charts/platform/templates/postgres.yaml (excerpt)
managed:
  roles:
    {{- range .Values.services }}
    - name: {{ . }}_migrator          # owns the schema, runs migrations
      passwordSecret: { name: pg-{{ . }}-migrator }
    - name: {{ . }}_app               # what the service runs as
      bypassrls: false                # RLS cannot be bypassed at runtime
      passwordSecret: { name: pg-{{ . }}-app }
    {{- end }}
```

Kafka clients are declared the same way: each `KafkaUser` may write only to its
own topic and read only the topics it consumes (`helm/charts/platform/values.yaml`,
`kafka.clients`).

### Commands

```sh
scripts/lint.sh                                        # helm lint + helm template, every chart × environment (also in CI)
helm upgrade --install platform helm/charts/platform -n companycentral-dev \
  -f helm/values/dev/platform.yaml --wait --timeout 10m
helm upgrade --install keycloak helm/charts/keycloak -n companycentral-dev --set host=dev.<ip>.sslip.io --wait
helm upgrade --install edge helm/charts/edge -n companycentral-dev -f helm/values/dev/edge.yaml \
  --set host=dev.<ip>.sslip.io --set clusterIssuer.email=<your-email>
scripts/deploy.sh dev service-identity gateway web     # the service chart once per workload
helm list -n companycentral-dev
helm history gateway -n companycentral-dev
```

---

## 6. CI/CD: from merge to running pod

*Source: [DevOps 1](DevOps/01-ci-and-container-images.md), [DevOps 5](DevOps/05-continuous-deployment.md), `.github/.github/workflows/reusable-{ci,publish,deploy}.yml`*

```text
 PR ──▶ checks (title, EditorConfig, lint, test, build, docker build)  ── required by the main ruleset
 merge ──▶ checks ──▶ publish ghcr.io/rsocc26/<repo>:sha-<commit> ──▶ deploy-dev (helm upgrade)
```

Each repository's `ci.yml` is about 20 lines that call the shared workflows:

```yaml
  publish:
    needs: checks
    if: github.event_name == 'push'          # only reviewed code from main is published
    uses: RSOcc26/.github/.github/workflows/reusable-publish.yml@main
  deploy-dev:
    needs: publish
    permissions: { contents: read, id-token: write }   # id-token: needed for the OIDC login
    uses: RSOcc26/.github/.github/workflows/reusable-deploy.yml@main
    with: { environment: dev }
```

What `reusable-deploy.yml` does:

```sh
az aks show -g rso-rg -n rso-cluster --query powerState.code -o tsv   # Stopped → warning, skip
helm upgrade --install <repo> deploy/helm/charts/service -n companycentral-dev \
  -f deploy/helm/values/common/<repo>.yaml -f deploy/helm/values/dev/<repo>.yaml \
  --set image.tag=sha-<commit> --wait --timeout 5m --rollback-on-failure
```

- **Image tag = commit SHA:** immutable. `helm history` shows which commit runs,
  and a rollback restores exactly that image. `latest` would not.
- **`--rollback-on-failure`:** if the new pods are not ready within 5 minutes,
  Helm restores the previous revision and the job fails.
- **A stopped cluster is not an error.** The job ends green with a warning. To
  confirm a deploy happened, check that the Helm step actually ran.
- **`concurrency` per repository and environment:** two quick merges queue
  instead of racing.
- *Alternative: GitOps (Argo CD / Flux).* The cluster would pull from Git, and
  push access would not be needed. We would reconsider it for prod, but it is
  another in-cluster component that runs while nobody uses it. Push-based Helm
  from Actions is simpler for a cluster that is off most of the time.

### Dockerfile (Node services)

```dockerfile
FROM node:24-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:24-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY package.json ./
COPY src ./src
USER 1000:1000                  # numeric: Kubernetes can only verify runAsNonRoot for a UID
CMD ["node", "src/server.js"]   # not "npm start": npm does not forward SIGTERM
```

`web` builds with Vite and is served by `nginx-unprivileged`. A start-up script
writes `config.js` from environment variables, so **one image runs in every environment**.

Images are **public** on GHCR. The source is public and the images contain no
secrets, so the cluster pulls them without an `imagePullSecret`.

---

## 7. The official grading list (1–24): coverage and gaps

*Source: "Navodila za projekt in kriterij ocenjevanja" (2026-10-18). Our
[rso-requirements.md](rso-requirements.md) summary is missing items 1, 9, 12, 16
and 17 (board: .github#41).*

**Rules that matter:** all mandatory items **plus at least 50 %** of the 100
regular points. Each item is all-or-nothing, both in the code (20 %: does it
work?) and in the report (40 %: is it described and analysed?). A half-done
item scores 0. The final presentation is the other 40 %.

| # | Requirement | Pts | Mand. | Status | Where / what is missing |
|---|---|---|---|---|---|
| 1 | Repository | 2 | ✅ | ✅ | GitHub org, README per repo. Branching: `feat/…` → PR → protected `main`, squash merge |
| 2 | Microservices, cloud-native | 5 | ✅ | ✅ | Pages 1, 5, 8. Layered `src/{api,domain,data,events}` per service, Compose for local dev |
| 3 | Database per service | 3 | ✅ | ✅ | Page 5 (CNPG roles), page 8 |
| 4 | Documentation | 3 | ✅ | ✅ | Architecture, ADRs, DevOps log, READMEs |
| 5 | API documentation | 4 | | 🟡 | OpenAPI 3.1 per service + `/api/docs`. **Missing:** request/response examples and error messages for every service |
| 6 | CI/CD | 6 | | ✅ | Page 6 |
| 7 | Helm charts | 5 | | ✅ | Page 5. dev and prod values exist; prod not deployed yet (.github#32) |
| 8 | Cloud deployment | 6 | ✅ | ✅ | Pages 2–4 |
| 9 | External API | 4 | | 🟡 | `service-identity` calls the **Keycloak Admin REST API** with OAuth2 client credentials (ADR-0003). **To confirm** with the assistant that this counts; the board also links item 9 to the notifications epic (.github#22) |
| 10 | Multi-tenancy | 6 | | 🟡 | Service + database levels done (page 8). **Missing:** the *Kubernetes* level must be designed and explained: we use one shared (pooled) deployment for all tenants |
| 11 | Health checks | 5 | | ✅ | Page 5 (probes) |
| 12 | Event sourcing + CQRS | 6 | | ⚪ | **CQRS** planned: `service-analytics` (page 10), incl. replay to rebuild state. **Event sourcing** not planned (see below) |
| 13 | Isolation, fault tolerance | 6 | | 🟡 | Retry yes. **Missing:** circuit breaker (gateway#12) and the outage demo |
| 14 | Configuration | 5 | | 🟡 | Env vars, ConfigMap, Secrets, mounted key file. **Missing:** a documented table of every parameter with purpose and default |
| 15 | GUI | 5 | ✅ | ✅ | React, more than 2 pages, REST through the gateway |
| 16 | Serverless function | 6 | | ⚪ | Planned: notification function (.github#22, #40), M3. Platform not chosen yet: Azure Functions or Knative/KEDA on AKS |
| 17 | GraphQL + gRPC | 5 | | ⚪ | Proposed: gRPC gateway → identity, GraphQL read API in identity (see below); needs ADR-0006 |
| 18 | Event streaming | 6 | | ✅ | Kafka, identity → access (page 8) |
| 19 | Centralized logging | 6 | | 🟡 | Loki + Alloy. **Missing:** alerts based on log patterns |
| 20 | Metrics | 6 | | 🟡 | Prometheus + Grafana dashboard. **Missing:** showing how we used the metrics to optimize (for example, tuning resource requests) |
| 21 | Intermediate presentation | +10 | | ✅ | This talk |
| 22 | Terraform | +3 | | 🟡 | plan/apply done (page 3). **Missing:** the criteria ask for *modules*; we have none yet |
| 23 | API Gateway | +8 | | 🟡 | Traefik at the edge (L7 path routing, TLS termination) + our gateway (authN/authZ, API docs aggregation). Rate limiting (gateway#11, Ready) as the clear "beyond routing" feature |
| 24 | IAM, OAuth2, OIDC | +4 | | ✅ | Keycloak; access rights through feature permissions (ADR-0005) |

✅ done · 🟡 partly done, the gap is named · ⚪ planned or proposed

**Tally:** done or nearly done covers 34 (configuration) + 27 (functional) + 18
(technology) = **79 of 100**. Items 9, 12, 16 and 17 would add 21 more. The 50 %
threshold is safe. The 🟡 rows are what we must close, because a partial item scores 0.

### CQRS, event sourcing, serverless, GraphQL and gRPC

- CQRS (12): the write side is the existing services. The read side is
  `service-analytics`, a read model built only from events and rebuilt by
  replaying them (page 10). This is planned on the board.
- Event sourcing (12): the architecture currently says "no event sourcing for
  now". Item 12 asks for *both* patterns, so CQRS alone scores 0. Open
  decision. A natural candidate is inventory stock movements: stock is already
  the sum of its movements, so an append-only movement log with the balance as a
  projection would be event sourcing in one bounded place.
- Serverless (16): the notification function. It is triggered by
  `production.work-order.completed` and `inventory.reservation.failed` and creates
  in-app notifications through `service-identity`.
  - *Azure Functions:* what the course recommends, and it scales on its own. It
    runs outside the cluster, so it needs a route to Kafka.
  - *Knative/KEDA on AKS:* stays in the cluster and scales to zero on Kafka lag,
    but it is one more operator.
  - The criteria also ask us to observe the function and scale it with load.
- GraphQL + gRPC (17, 5 points): the item needs both, GraphQL for queries in
  one service *and* gRPC between two services. Our architecture rules currently
  exclude both "for now", so adding them needs an ADR (proposal below).

#### Proposal for item 17: build on what already exists

Both proposals use code that runs today. Neither waits for the business
features, so we can show them before the final presentation.

**gRPC: gateway → `service-identity` internal lookups.** On every request the
gateway asks identity two questions. Both are REST calls today, are only ever
called by the gateway, and are already cached:

```js
// service-identity/src/api/v1.js (today)
app.get('/internal/users/by-subject/:sub', ...)     // OIDC subject → CompanyCentral user
app.get('/internal/memberships/check', ...)         // is user U an active member of tenant T?
```

```proto
// service-identity/src/api/identity_internal.proto (proposed)
syntax = "proto3";
package companycentral.identity.v1;

service IdentityInternal {
  rpc GetUserBySubject (GetUserBySubjectRequest) returns (User);
  rpc CheckMembership (CheckMembershipRequest) returns (CheckMembershipResponse);
}
message CheckMembershipRequest  { string user_id = 1; string tenant_id = 2; }
message CheckMembershipResponse { bool active = 1; }
```

- **Why here:** this is the hottest internal path (every tenant-scoped request).
  It is internal only, so no browser needs to speak gRPC. It is a typed
  request/response, which is exactly what gRPC is for: a compiled contract, one
  long-lived HTTP/2 connection, and deadlines.
- **What stays the same:** the gateway's signed context goes in the `authorization`
  metadata, the request ID in `x-request-id`, and the 2 s timeout becomes a
  gRPC deadline. The membership cache stays.
- **Cost:** `@grpc/grpc-js` + `@grpc/proto-loader` (the official Node packages),
  a second container port (50051) in the `service` Helm chart, and the existing
  gateway and identity tests moved to the new client.
- *Alternative:* production → inventory, the synchronous call the release flow
  needs. It fits just as well, but it depends on business features that are not
  built yet.

**GraphQL: a read-only query API for the Hub in `service-identity`.** The Hub
screens currently load the profile, companies, invitations and members with
several REST calls. One GraphQL query returns exactly what a screen shows:

```graphql
# POST /api/identity/graphql (proposed); through the gateway like any other route
query HubHome {
  me { name email }
  companies { id name role }
  invitations { id company { name } }
}
# with X-Tenant-Id: company { members { user { name } role } }
```

- **Why here:** the Hub data is a small graph (user ↔ companies ↔ members ↔
  invitations), and it already exists and can be demoed now.
- **Safety unchanged:** queries only (writes stay REST), resolvers run in the same
  transaction with `setContext`, so RLS still filters every row. A depth limit
  stops expensive nested queries.
- **Library:** `mercurius`, the GraphQL plugin for Fastify, which all our services use.
- *Alternative:* GraphQL on `service-analytics` reports. It is a natural fit
  (reports are query-shaped), but it is M3 and low priority. If analytics
  slips, we would lose item 17 as well.

**Needed first:** an ADR (0006) that allows gRPC for internal calls and GraphQL
for read APIs, while the public contract stays REST + OpenAPI. Then update the
"No gRPC, GraphQL…" rule in every repository's `CLAUDE.md`.

---

## 8. Mandatory requirements: done, and still to do

*Full table: [rso-requirements.md](rso-requirements.md)*

| # | Requirement | Where we are | How we finish it |
|---|---|---|---|
| M1 | ≥ 4 microservices | **5 services** + gateway + web, each with its own repo, image and Helm release. `service-identity` has features. The other four have a runnable baseline (health, metrics, DB, outbox, consumer) | Domain features in workflow, inventory, production (next sprint). A sixth service, `service-analytics`, is planned for M3 (page 10) |
| M2 | GUI | React Hub: sign-in, profile, companies and switcher, members and invitations, platform-admin pages | UI modules in `web/src/apps/{workflow,inventory,production}` (manifests exist) |
| M3 | Database per service | One database, `_migrator` + `_app` roles per service, created by CNPG. Each service's values point only to its own Secret | Tenant tables in the three business services |
| M4 | Communication | REST: gateway → services. Kafka: `service-access` consumes `identity.company.created` | The release flow: work order released → production execution + inventory reservation |
| M5 | Kubernetes | Everything except `service-access` was running in `companycentral-dev` on 2026-12-15. `service-access` is merged and CD deploys it on the next merge while the cluster runs | `helm list` all green |
| M6 | Public cloud | ✅ `https://dev.<ip>.sslip.io`, Let's Encrypt certificate | Done (cluster started for demos) |
| M7 | Documentation | Architecture, 5 ADRs, DevOps log (5 chapters), READMEs, OpenAPI | Kept current with every PR |

### How the microservices talk (M4): the patterns are in place

**Synchronous REST for questions, Kafka events for facts.**

**1. The gateway is the only door, and it never trusts a tenant ID from the client.**
It validates the Keycloak token and checks membership with `service-identity`
(cached). It then forwards a **signed, short-lived tenant context** (ES256 JWT).
Services verify it against the gateway's JWKS:

```js
// gateway/src/middleware/tenant-context.js
const sign = (claims, audience) => new SignJWT(claims)
  .setProtectedHeader({ alg: 'ES256', kid, typ: 'tenant-context+jwt' })  // typ: no other JWT can be passed off as one
  .setIssuer(issuer).setAudience(audience)     // audience = the target service
  .setIssuedAt().setExpirationTime(`${ttlSeconds}s`).setJti(randomUUID())
  .sign(privateKey);
```

**2. Row-level security as a second line of defence (ADR-0001).**
Every transaction sets the tenant, and PostgreSQL filters rows even if a query
forgets the `WHERE`:

```sql
-- service-identity/migrations/1793108837688_initial-schema.sql
CREATE FUNCTION app_tenant_id() RETURNS uuid LANGUAGE sql STABLE
  AS $$ SELECT NULLIF(current_setting('app.tenant_id', true), '')::uuid $$;
ALTER TABLE memberships ENABLE ROW LEVEL SECURITY, FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant ON memberships USING (tenant_id = app_tenant_id());
```

```js
// service-identity/src/data/tx.js
export const setContext = (client, { tenantId, userId }) => client.query(
  "SELECT set_config('app.tenant_id', $1, true), set_config('app.user_id', $2, true)",  // true = this transaction only
  [tenantId ?? '', userId ?? ''],
);
```

*Alternatives:* a schema or a database per tenant gives stronger isolation, but
each new company would need migrations run at runtime, and 100 tenants would mean
100 schemas. Shared tables + RLS scale with no per-tenant work.

**3. Transactional outbox, so a change and its event never disagree.**

```js
// service-identity/src/data/outbox.js: written in the SAME transaction as the change
export const enqueueEvent = (client, { type, key, data, correlationId, tenantId = null }) => client.query(
  'INSERT INTO outbox (topic, key, payload) VALUES ($1, $2, $3)',
  [TOPIC, key, { id: randomUUID(), type, version: 1, occurredAt: new Date().toISOString(),
                 tenantId, correlationId, producer: 'service-identity', data }],
);
```

A relay (`src/events/relay.js`, one instance across replicas via a PostgreSQL
advisory lock) publishes pending rows with an idempotent producer (`acks: all`).
A crash means the event is sent again, never lost (at-least-once).

- *Why not publish to Kafka directly in the request?* If the DB commit succeeds
  and Kafka is down, or the other way round, the two disagree for good.

**4. Idempotent consumer + dead-letter topic.**

```js
// service-access/src/events/consumer.js
const { rows } = await client.query(
  'INSERT INTO inbox (event_id) VALUES ($1) ON CONFLICT DO NOTHING RETURNING event_id', [event.id]);
if (rows.length === 0) return false;            // duplicate → skip
await handlers[event.type]?.(client, event);    // same transaction as the inbox row
// after 3 failed attempts → <service>.dlt; the offset is committed only after processing
```

---

## 9. Optional requirements we will finish

| # | Requirement | Done | Still to do |
|---|---|---|---|
| O2 | CI/CD | ✅ Shared CI, GHCR publishing, automatic Helm deploy to dev (page 6) | prod environment with a required reviewer, deploys on version tags |
| O3 | Helm | ✅ 4 charts, `helm lint` + `template` in CI, installed on AKS (page 5) | — |
| O5 | Health checks | `/health/live`, `/health/ready` everywhere, chart probes. Readiness checks the DB | Readiness also checks Kafka where a service depends on it |
| O7 | Configuration | Env vars only, `.env.example` in every repo, ConfigMap + Secrets from values. The same image runs in Compose and AKS | Already met. Document the proof (same tag, two environments) |
| O1 | OpenAPI | Every service serves `/api-docs` (OpenAPI 3.1). The gateway combines them at `/api/docs` | Contract lint in CI; business endpoints as they are built (contract first) |
| O4 | Multi-tenancy | RLS + integration tests "tenant A cannot see B" in identity and access. Gateway membership check | Same for the three business services; forged-header test |
| O6 | Fault tolerance | Gateway timeouts + one retry for idempotent calls, outbox, idempotent consumers, DLT | Circuit breaker in the gateway. **Demo:** stop inventory, release a work order, start it, it catches up from its committed offset |
| O8 | Messaging | Outbox relay everywhere. Consumer groups with inbox and DLT. Topics and ACLs from Strimzi | The release flow's events; consumer lag visible in Grafana; replaying events to rebuild the analytics read model |
| O9 | Logging | JSON logs (Fastify's built-in pino) with the request ID. **Loki + Alloy installed in `monitoring` (2026-12-15)** | Query one request across services by correlation ID in Grafana |
| O10 | Metrics | `/metrics` everywhere. **kube-prometheus-stack installed, dev ServiceMonitors on, CompanyCentral Grafana dashboard** (`deploy/monitoring/dashboards/companycentral.json`) | Show request rate and errors per service in the demo |

Monitoring commands (`deploy/monitoring/README.md`):

```sh
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack --version 92.11.0 \
  -n monitoring -f monitoring/kube-prometheus-stack.values.yaml
helm upgrade --install loki  grafana/loki  --version 7.5.0  -n monitoring -f monitoring/loki.values.yaml
helm upgrade --install alloy grafana/alloy --version 1.14.2 -n monitoring -f monitoring/alloy.values.yaml
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80    # not exposed publicly, on purpose
```

- **Why Loki + Alloy rather than ELK:** Elasticsearch alone needs several GiB of
  memory, more than our whole node budget allows. Loki indexes only labels
  (`level`). Everything else is queried with LogQL `| json`.
- **Why Grafana is not public:** it is an admin tool. A port-forward needs
  cluster credentials, so the Ingress does not need another login.

---

## 10. Extra points we are aiming for

| # | Item | Status | Plan |
|---|---|---|---|
| A2 | OAuth2/OIDC IAM | ✅ Keycloak at `/idp`, authorization code + PKCE in `web`, gateway validates tokens against JWKS, own login theme (sl/en) | — |
| A3 | Terraform | ✅ AKS + CI identity in code, `plan` on every `deploy` PR (page 3) | Optionally: Terraform for the Azure budget alerts |
| A1 | API gateway | Our own Node.js gateway: routing, token validation, membership check, signed context, timeouts, combined docs | **Rate limiting** (`429`) per user and tenant |
| A4 | Intermediate presentation | This talk | — |

**Why our own gateway, not Kong or Traefik middleware:** the gateway's real job
is our domain logic. It maps the OIDC subject to our user, checks company
membership and signs the tenant context. Kong would need a custom plugin (Lua or
Go) for exactly that part. Generic features (rate limit, CORS) could still move
to Traefik middleware later (`gateway/docs/request-handling.md`).

### Planned: `service-analytics`, the read side of CQRS

*Board: epic [.github#21](https://github.com/RSOcc26/.github/issues/21), sub-issues .github#44–46 and web#23; milestone M3 Final submission, low priority.*

A sixth service with its own database. Its consumer group `service-analytics`
reads only the workflow, inventory and production topics. It never queries their
databases. From those events it builds a denormalized read model per tenant,
protected by RLS:

- **Reports:** good vs scrap per work order and project, material issued vs
  planned, lead time from release to completion.
- **API:** contract-first, behind the feature `analytics.reports.view`.
- **UI:** a Reports module in `web` with CSV export (sl/en).
- **Demo:** wipe the read model and rebuild it by replaying the events.

- **Why a separate service:** reports join data from three services. Querying
  their databases would break database-per-service, and calling three REST APIs
  for every report would be slow and fragile. Events already carry the facts,
  so the read model costs only a consumer. The baseline (outbox, inbox, DLT,
  chart) is reused as is.
- **Why not full CQRS everywhere or event sourcing:** only reporting needs a
  separate read model. Event sourcing is explicitly out of scope (architecture rules).
- **Out of scope:** a productivity report (it needs time tracking, which we
  dropped) and dashboards beyond tables.

### Stretch goals (if time allows)

- **prod environment** in `companycentral-prod` for the final presentation:
  pinned image versions, a GitHub `prod` environment with a reviewer, a third
  node only for the event.
- **Admin hardening:** restrict `/idp/admin` by source IP.
- **Autoscaling:** a HorizontalPodAutoscaler on the gateway (the metrics are already there).
- **Secrets:** External Secrets + Azure Key Vault instead of the script.
- **Deploy on `deploy` changes:** a values-only change rolls out without waiting
  for the next merge of the workload.

---

## 11. Demo script and next steps

**Before the talk** (about 10 minutes):

```sh
az aks start -g rso-rg -n rso-cluster
az aks get-credentials -g rso-rg -n rso-cluster
kubectl get pods -A | grep -v Running        # should print only the header
```

**Live** (the final presentation must show at least one item from each group: configuration → 8 cloud / 7 Helm, functionality → 10 multi-tenancy, technology → 18 Kafka, extra → 22 Terraform):

1. **Infrastructure:**
   ```sh
   kubectl get nodes
   helm list -n companycentral-dev                  # platform, keycloak, edge + 7 workloads
   kubectl get cluster,database -n companycentral-dev   # CNPG: one database per service
   kubectl get kafka,kafkatopic,kafkauser -n companycentral-dev
   kubectl get certificate -n companycentral-dev    # READY True
   cd deploy/terraform && terraform plan            # "No changes": the code matches Azure
   ```
2. **Browser:** open `https://dev.<ip>.sslip.io` (show the padlock), register on the
   Keycloak page with our theme, create a company, switch companies, invite a member.
3. **Tenant isolation:** an API call with the `X-Tenant-Id` of a company the user is not a member of returns `403 You are not a member of this company`.
4. **CD:** merge a small PR, then `gh run watch` and `helm history web -n companycentral-dev`
   (a new revision tagged `sha-<commit>`).
5. **Observability:** port-forward Grafana, open the CompanyCentral dashboard, show the logs of one request in Loki.
6. **API docs:** `https://dev.<ip>.sslip.io/api/docs`.

**After the talk:** `az aks stop -g rso-rg -n rso-cluster`.

### Next steps, in order

1. Domain features in workflow → inventory → production (M1, M2).
2. End-to-end release flow over Kafka with one correlation ID (M4, O8, O9).
3. RLS and tenant tests in the three business services (M3, O4).
4. Outage demo and circuit breaker (O6), rate limiting (A1).
5. prod environment for the final presentation.
6. `service-analytics` and the Reports module (M3, if time allows).
7. Close the 🟡 gaps from page 7: API examples, configuration table, log alerts, Terraform module, Kubernetes-level tenancy explanation.
8. Decide on event sourcing (12); ADR-0006 and the gRPC + GraphQL proposal (17); build the serverless notification function (16).
