# 5. Per-user feature permissions

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

Each company enables only some applications (Workflow, Inventory, Production)
and decides what each of its users may do in them. In practice, who does what
in a company doesn't follow job titles. For example, one worker needs
everything a worker can do except one function, plus a single planner function.
Fixed roles such as *Worker* and *Planner* cannot express that without a new role
per exception.

ADR-0001 already says the gateway forwards a signed tenant context and each
service enforces rules on its own data. This record decides what that context
carries about permissions and who decides it.

## Options

| Option | Fits per-person exceptions | Cost |
|---|---|---|
| Company roles per application (RBAC) | No: every exception needs a new role | Low |
| Roles plus access groups (the CompanyHub model) | Partly: via groups, still role-shaped | Medium: two indirections to manage and explain |
| Keycloak client roles or Authorization Services | Yes | Ties company data to the identity provider; ADR-0003 keeps Keycloak to accounts only |
| **Per-user feature grants in `service-access`** | Yes: each feature is granted on its own | One row per user and feature; the admin screen is a checklist |

## Decision

**Features**

- A *feature* is one thing a user can do in one application, named
  `<application>.<feature>`, for example `inventory.stock.view`,
  `inventory.stock.adjust`, `inventory.stock-types.manage` or
  `inventory.material.reserve`.
- Each application declares its features in `service-access`'s registry file
  (applications, their features and labels in sl/en). It is global data
  without `tenant_id`. The team owning the application adds or renames
  features by pull request. A rename is a breaking change.

**Grants**

- A company admin enables or disables applications for the company.
- A company admin grants or revokes single features per user. Rows are
  `(tenant_id, user_id, feature)` with RLS (ADR-0001).
- Company admins are the members with the `admin` role on their membership in
  `service-identity`. They implicitly have every feature of the enabled
  applications. Their features can't be granted or revoked, so a company
  can't lock itself out.
- **Effective features** = all features of enabled applications for an admin;
  otherwise the user's grants for enabled applications. Disabling an
  application keeps its grants but makes them ineffective.
- `service-access` publishes `access.application.enabled` / `.disabled` and
  `access.feature.granted` / `.revoked` through its outbox.

**Enforcement**

1. The gateway knows which application each route belongs to. It asks
   `service-access` for the user's effective features in the tenant
   (internal route, service context), caches the answer briefly and
   invalidates it on `access.events` and on `identity.membership.*` events.
2. If the user has no feature of the route's application, the gateway answers
   `403` without forwarding (coarse authorization, architecture section 7).
3. Otherwise the gateway adds a `features` claim to the tenant context. It contains
   only the target application's features, so the token stays small.
4. Each service checks the feature its endpoint needs and answers `403`
   otherwise. This check is the real enforcement. A web UI that hides what
   a user can't do is a convenience, not a security measure.
5. `web` reads `GET /v1/me/features` from `service-access` to show and hide
   tiles, screens and buttons.
6. Event consumers don't re-check features. The action was authorized at the
   service that accepted the user's request and published the event.

**Out of scope:** named bundles of features (roles, templates) for granting
many features at once. They can be added later on top of grants without
changing enforcement.

## Consequences

- Any mix of permissions per person is possible without new roles.
- The tenant context gains `tid` and `features`. It is a contract change:
  `tenant-context.schema.json` changes first, then the gateway and every
  service update their copy together (see `contracts/tenant-context.md`).
- A revoked feature stays usable for up to the gateway cache lifetime. It
  is invalidated by events, with a short TTL as the fallback.
- Admins manage more rows than with roles. A checklist per user (and later
  bundles) keeps this manageable.
- Feature names become part of the API between applications, `service-access`
  and `web`, and are reviewed like endpoint names.
- `architecture.md` (sections 3, 5 and 7) still describes roles and access
  groups and must be updated (.github#36).
