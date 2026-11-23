# Contributing to Stratum Organization Island Tier

Contributions to **Stratum Organization Island Tier** are welcomed. This repository establishes universal tenant isolation boundaries under the **Stratum-Core Architecture**.

---

## 1. Architectural Invariants

Every contribution must maintain the following architectural principles established by **Sandra Gabriela Puerto Torres**:

1. **Decoupled Tunnel Bay & Router Isolation:**
   - `tunnel/docker-compose.yml` owns `stratum_${TENANT_ORG}_ingress` (`internal: true`, `stratum.role=bay`) and connects `cloudflared` strictly to `stratum_tunnel` and that bay (metrics disabled).
   - `nginx-org-boundary` connects ONLY to `stratum_dmz` and `org_internal` (`internal: true`), listening HTTP strictly on `${ROUTER_DMZ_IP}:80` (`allow ${NPM_DMZ_IP}; deny all;`) and L4 streams strictly on `${ROUTER_ORG_IP}:5432`/`:27017`.
   - `valkey` and consumer workloads attach strictly to `org_internal`, never to `stratum_dmz` or `org_ingress`.
2. **Zero Public Ports & Variable Parity:** No container in this repository may publish host ports (`ports:` is forbidden). Preserve 1:1 `.env.example` <-> `docker-compose*.yml` variable parity enforced by `stratum-core/tests/validate_specs.py`.
3. **Tenant Agnosticism & Pinned Images:** Never hardcode org slugs or `:latest` tags. Dedicated `postgres`/`mongodb` engines remain centralized in `stratum-core/database/` (removed from `stratum-org` in v3.1.0).
4. **Hardening Baseline:** Preserve `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges: true`, Valkey 8.1 `--aclfile /data/users.acl` (`user default off`, `-@all +ping` order on `healthcheck`), and `tmpfs` mounts.

---

## 2. Contribution Workflow

1. **Fork the Repository:** Create a fork on GitHub.
2. **Create a Topic Branch:**
   ```bash
   git checkout -b feat/boundary-improvement
   ```
3. **Validate Compose Specifications & Nginx:**
   ```bash
   docker compose --env-file .env.example config --quiet
   (cd tunnel && docker compose --env-file .env.example config --quiet)
   python3 ../stratum-core/tests/validate_specs.py
   ```
4. **Commit Conventions:** Use concise, imperative Conventional Commits:
   * `feat(nginx): add buffer size parameterization`
   * `fix(compose): update valkey ACL preservation filter`
   * `docs(readme): clarify bay and router isolation model`

For security disclosures, refer to [SECURITY.md](SECURITY.md).
