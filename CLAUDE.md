# CLAUDE.md — Stratum-Org Guidelines & Architecture Directives

> **«Aislamiento por diseño, no por disciplina»** — *(“Isolation by design, not by discipline”)*

## Repository Overview
`stratum-org` is the universal Tier 2 Organizational Island unit in the **Stratum Sovereign Multi-Tenant Architecture** (serving both single-organization and multi-organization deployments identically). Each organization deploys:
1. `tunnel/docker-compose.yml`: Isolated `cloudflared` edge tunnel (`stratum-tunnel-<org>`, UID `65532`, metrics disabled) attached strictly to `stratum_tunnel` (`enable_icc=false`) and creating the org bay `stratum_${TENANT_ORG}_ingress` (`internal: true`, `/28` from `10.200.0.0/16` pool, labeled `stratum.role=bay`, `stratum.org=${TENANT_ORG}`).
2. `docker-compose.yml`: Organizational router `nginx-org-boundary` (`stratum-org-${TENANT_ORG}-nginx`) and sovereign **Valkey 8.1** ACL cache broker (`valkey/valkey:8.1-alpine`, BSD-3-Clause) inside `stratum_${TENANT_ORG}_internal` (`internal: true`, `/28` from `10.200.0.0/16` pool).

*(Note: Dedicated `postgres`/`mongodb` containers and legacy profiles `multi-org`, `cache`, `tunnel`, `relational`, `document`, `dedicated-db` were removed in v3.1.0; shared PostgreSQL/MongoDB persistence runs in Tier 1 `stratum-core/database/`.)*

## Architectural Contracts (Strict Invariants)
1. **Strict Network Separation & Bay Contract:**
   - `tunnel/docker-compose.yml` owns `stratum_${TENANT_ORG}_ingress` (`stratum.role=bay`) connected ONLY to `stratum-tunnel-<org>` and `stratum-gateway-npm` (Central NPM).
   - `nginx-org-boundary` connects ONLY to `stratum_dmz` (`external: true`) and `org_internal` (`internal: true`, `enable_ipv6: false`, `stratum.role=org_internal`). It NEVER connects to `org_ingress`.
   - `valkey` and consumer workloads attach ONLY to `org_internal` (or dedicated workload `<app>_internal`), NEVER to `stratum_dmz` or `org_ingress`.
2. **Router IP Auto-Detection & Strict Listeners:**
   - `nginx-org-boundary` detects `ROUTER_DMZ_IP` (matching `STRATUM_DMZ_SUBNET`, default `10.201.0.0/26`) and `ROUTER_ORG_IP` (within `org_internal`), writes `/tmp/stratum_http_listen.conf` (`listen ${ROUTER_DMZ_IP}:80;`), and renders `nginx/nginx.conf.template` to `/tmp/nginx.conf`.
   - HTTP listens strictly on `${ROUTER_DMZ_IP}:80` + `127.0.0.1:80` with `allow 127.0.0.1; allow ${NPM_DMZ_IP}; deny all;` (`/healthz` loopback-only via `try_files` precontent phase). HTTP `:80` never binds on `org_internal`.
   - `stream {}` binds `:5432` and `:27017` strictly on `${ROUTER_ORG_IP}` (`deny ${STRATUM_DMZ_SUBNET}; allow all;`), exposing aliases `stratum-database-nginx` and `db-gateway` on `org_internal` toward `stratum-database-core` over `stratum_dmz`.
   - Modular route files in `nginx/conf.d/*.conf` MUST `include /tmp/stratum_http_listen.conf;`.
3. **Sovereign Valkey 8.1 (`--aclfile /data/users.acl`):**
   - Executes as `user: "999:1000"` with `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges: true`, persisting `/data/users.acl` (`0600`) inside volume `org_valkey_data` (`user default off`, `user healthcheck on ><pw> -@all +ping` [strict left-to-right rule order], preserving existing `user ${TENANT_ORG}_*` entries across restarts).
   - Healthcheck uses `valkey-cli --user healthcheck --no-auth-warning -a "$VALKEY_HEALTHCHECK_PASSWORD" ping`.
4. **Zero Public Ports & `.env.example` Parity:**
   - Zero `ports:` directives permitted in `docker-compose.yml` or `tunnel/docker-compose.yml`.
   - Strict 1:1 variable parity between `.env.example` and Compose interpolation is enforced by `stratum-core/tests/validate_specs.py`.

## Validation Commands
```bash
docker compose --env-file .env.example config --quiet
docker compose --project-directory tunnel --env-file tunnel/.env.example -f tunnel/docker-compose.yml config --quiet
python3 ../stratum-core/tests/validate_specs.py
docker run --rm -e NPM_DMZ_IP=10.201.0.10 -e STRATUM_DMZ_SUBNET=10.201.0.0/26 -e ROUTER_DMZ_IP=127.0.0.2 -e ROUTER_ORG_IP=127.0.0.2 \
  -v "$PWD/nginx/nginx.conf.template:/etc/nginx/nginx.conf.template:ro" -v "$PWD/nginx/conf.d:/etc/nginx/conf.d:ro" \
  --entrypoint /bin/sh nginx:1.28-alpine \
  -c 'envsubst "\$NPM_DMZ_IP \$STRATUM_DMZ_SUBNET \$ROUTER_DMZ_IP \$ROUTER_ORG_IP" < /etc/nginx/nginx.conf.template > /tmp/nginx.conf && nginx -t -c /tmp/nginx.conf'
```

## Attribution & Legal
- **Architect, Designer & Project Owner:** Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group *(architect and designer; not the code creator)*
- **Code Generation & AI Engineering:** Google Antigravity AI · DeepSeek *(initial v1 code generation)*
- **License:** Apache License, Version 2.0 (Apache-2.0) — see `THIRD-PARTY-NOTICES.md`
- **Version:** 3.1.0
