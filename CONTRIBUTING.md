# Contributing to Stratum Organization Island Tier

Contributions to **Stratum Organization Island Tier** are welcomed. This repository establishes sovereign tenant boundaries under the **Stratum-Core Architecture**.

---

## 1. Architectural Invariants

Every contribution must maintain the following architectural principles established by **Sandra Gabriela Puerto Torres**:

1. **Tri-Zone Boundary Isolation:** Only `nginx-org-boundary` (`multi-org` profile) bridges `stratum_${TENANT_ORG}_ingress`, `stratum_${TENANT_ORG}_internal`, and `stratum_dmz` (L4 egress only). Workloads, `valkey`, and dedicated DBs must never join `stratum_dmz` or `org_ingress`. `cloudflared` (`tunnel` profile) bridges solely `stratum_egress` and `org_ingress`.
2. **Zero Public Ports & Explicit Profiles:** No container in this repository may publish host ports (`ports:` is forbidden). Every service must declare an explicit `profiles:` list (no legacy `all`).
3. **Tenant Agnosticism & Pinned Images:** Never introduce organization-specific hardcoded names, paths, or `:latest` tags. All tenant properties must remain configurable via `.env` (`${TENANT_ORG}`).
4. **Hardening Baseline:** Preserve `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges: true`, Valkey 8.1 `--aclfile`, and `tmpfs` mounts.

---

## 2. Contribution Workflow

1. **Fork the Repository:** Create a fork on GitHub.
2. **Create a Topic Branch:**
   ```bash
   git checkout -b feat/boundary-improvement
   ```
3. **Validate Compose Specifications:**
   Ensure your Compose files conform to Compose Specification v2:
   ```bash
   docker compose config
   ```
4. **Commit Conventions:** Use concise, imperative commit messages:
   * `feat(nginx): add buffer size parameterization`
   * `fix(compose): update tmpfs cache allocation`
   * `docs(readme): clarify multi-tenant boundary model`

For security disclosures, refer to [SECURITY.md](SECURITY.md).