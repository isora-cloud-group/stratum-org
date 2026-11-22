# CLAUDE.md — Stratum-Org Guidelines & Architecture Directives

> **«Aislamiento por diseño, no por disciplina»** — *(“Isolation by design, not by discipline”)*

## Repository Overview
`stratum-org` is the Tier 2 Organization Island template for `multi-org` and `multi-org-dedicated` deployments in the **Stratum Sovereign Multi-Tenant Architecture**. It provisions isolated Linux kernel network namespaces (`stratum_${TENANT_ORG}_ingress` and `stratum_${TENANT_ORG}_internal`), a unidirectional Layer 7/4 boundary router (`nginx-org-boundary`), an optional sovereign Cloudflare Tunnel (`cloudflared`), and a sovereign **Valkey 8.1** ACL cache broker (`valkey/valkey:8.1-alpine`, BSD-3-Clause, ADR-0005).

## Architectural Contracts (Strict Invariants)
1. **Explicit Compose Profiles (Zero Unprofiled Services):**
   - Every service MUST declare an explicit `profiles:` list (`multi-org`, `cache`, `tunnel`, `relational`, `document`, `dedicated-db`). Legacy profile `all` is forbidden.
2. **Linux Network Namespace Separation & Ingress Barrier (`CON-01`):**
   - `org_ingress` (`stratum_${TENANT_ORG}_ingress`, `/28` IPAM) and `org_internal` (`stratum_${TENANT_ORG}_internal`) MUST declare `internal: true` and `enable_ipv6: false`.
   - `cloudflared` (`tunnel` profile) connects ONLY to `stratum_egress` (`external: true`, `enable_icc=false`, `DOCKER-USER` firewall) and `org_ingress` — NEVER `gateway_internal`, `stratum_dmz`, or `org_internal`.
   - `nginx-org-boundary` (`multi-org` profile) renders `nginx/nginx.conf.template` via `envsubst` to `/tmp/nginx.conf`, restricts HTTP `:80` strictly via `allow ${TENANT_INGRESS_SUBNET}; deny all;` (`127.0.0.1` loopback only on `/healthz`), and denies `${STRATUM_DMZ_SUBNET}` and `${TENANT_INGRESS_SUBNET}` on `stream {}` L4 ports.
   - Consumer workloads and `valkey` / dedicated DB engines NEVER connect directly to `stratum_dmz` or `org_ingress`.
3. **Split-Horizon L4 Forwarding:**
   - `nginx-org-boundary` exposes `stratum-database-nginx` and `db-gateway` aliases on `org_internal`, proxying `:5432` and `:27017` across `stratum_dmz` to `stratum-database-core`.
4. **Sovereign Local Valkey 8.1 (`valkey`):**
   - Replaces Redis under `valkey/valkey:8.1-alpine` (BSD-3-Clause), running as `user: "999:1000"` (`valkey`), `read_only: true`, `cap_drop: [ALL]`, `/tmp/users.acl` (`0600`) loaded via `--aclfile` (disabling `ACL`, `CONFIG`, `MODULE`, `DEBUG`, `SHUTDOWN`, `SAVE`, `BGSAVE`, `BGREWRITEAOF`, `REPLICAOF`, `SLAVEOF`), and `REDISCLI_AUTH` healthcheck (`valkey-cli` ignores `VALKEYCLI_AUTH`).
   - Alias `redis` is kept on `org_internal` strictly for nominative RESP compatibility. Always drain active queues before migrating from Redis to Valkey.
5. **Zero Public Ports & Shared Responsibility:**
   - Zero `ports:` published (`0.0.0.0` / `::` prohibited).
   - Inter-organization separation is enforced via kernel network namespaces + `DOCKER-USER`; operators assume shared responsibility for intra-organization lateral risk inside `stratum_${TENANT_ORG}_internal` and should use `multi-org-dedicated` for high-risk workloads.

## Validation Commands
```bash
# Validate Compose configuration across operational profiles:
docker compose --env-file .env.example --profile multi-org --profile cache --profile tunnel --profile dedicated-db config --quiet

# Render & test Nginx boundary template:
docker run --rm -e TENANT_INGRESS_SUBNET=172.31.10.0/28 -e STRATUM_DMZ_SUBNET=172.16.0.0/24 \
  -v "$PWD/nginx/nginx.conf.template:/etc/nginx/nginx.conf.template:ro" \
  -v "$PWD/nginx/conf.d:/etc/nginx/conf.d:ro" \
  nginx:1.28-alpine /bin/sh -c 'envsubst "\$TENANT_INGRESS_SUBNET \$STRATUM_DMZ_SUBNET" < /etc/nginx/nginx.conf.template > /tmp/nginx.conf && nginx -t -c /tmp/nginx.conf'

# Reload running Nginx boundary router without downtime:
docker compose exec nginx-org-boundary nginx -t -c /tmp/nginx.conf && docker compose exec nginx-org-boundary nginx -s reload
```

## Attribution & Legal
- **Author & Copyright:** Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group
- **AI Engineering:** Google Antigravity AI · DeepSeek
- **License:** Apache License, Version 2.0 (Apache-2.0) — see `THIRD-PARTY-NOTICES.md` for upstream image licenses (including MongoDB SSPL v1)
- **Version:** 3.0.0
