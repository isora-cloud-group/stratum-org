# Contributing to Stratum Organization Island Tier

Contributions to **Stratum Organization Island Tier** are welcomed. This repository establishes sovereign tenant boundaries under the **Stratum-Core Architecture**.

---

## 1. Architectural Invariants

Every contribution must maintain the following architectural principles established by **Sandra Gabriela Puerto Torres**:

1. **Dual-Homed Boundary Isolation:** The boundary proxy is the ONLY component permitted to attach to both `stratum_dmz` and `stratum_${TENANT_ORG}_internal`. Workloads must never join `stratum_dmz`.
2. **Zero Host Exposure:** No container in this repository may publish host ports (`ports: []`). All traffic must route through internal Docker networks.
3. **Tenant Agnosticism:** Never introduce organization-specific hardcoded names, paths, or domains. All tenant properties must remain configurable through environment variables (`${TENANT_ORG}`).
4. **Hardening Baseline:** Preserve `read_only: true`, `cap_drop: [ALL]`, and `tmpfs` mounts.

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