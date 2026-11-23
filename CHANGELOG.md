# Changelog — Stratum-Org (Organization Island Infrastructure)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [3.1.0] - 2026-11-22

### Added
- **Decoupled Tunnel Sub-Project (`tunnel/`):** Isolated `cloudflared` into `tunnel/docker-compose.yml` (`cloudflare/cloudflared:2026.2.0`, UID `65532`, `--metrics 127.0.0.1:0`, `TUNNEL_MANAGEMENT_DIAGNOSTICS=false`), attaching to `stratum_tunnel` and provisioning the organization bay `stratum_${TENANT_ORG}_ingress` (`stratum.role=bay`, `stratum.org=${TENANT_ORG}`, `/28` from `10.200.0.0/16` pool).
- **Dynamic Router IP Binding:** `nginx-org-boundary` now detects `ROUTER_DMZ_IP` and `ROUTER_ORG_IP` dynamically at boot, writes `/tmp/stratum_http_listen.conf`, restricts HTTP `:80` exclusively to `${ROUTER_DMZ_IP}:80` (`allow ${NPM_DMZ_IP}; deny all;`), and restricts `stream {}` L4 listeners (`:5432`, `:27017`) strictly to `${ROUTER_ORG_IP}`.
- **Persistent Reloadable Valkey ACLs:** Backed `/data/users.acl` (`0600`) with persistent volume `org_valkey_data`, disabled `default` user, enforced left-to-right `user healthcheck -@all +ping` ordering, and preserved per-app `<org>_<svc>` prefix ACL accounts across restarts.

### Changed
- **Universal Organization Model:** Unified single-organization and multi-organization hosting under one `stratum-org` stack mediated by Central NPM (`stratum-core/gateway/`).
- **Documentation & CI:** Updated CI smoke tests (`ROUTER_DMZ_IP` allowlist check, HTTP refusal on `org_internal`, Valkey `-@all +ping` / `NOPERM` verification), `CLAUDE.md`, `.cursorrules`, `README.md`, `SECURITY.md`, `CONTRIBUTING.md`, `THIRD-PARTY-NOTICES.md`, and `docs/MANUAL_DE_USO.md`.

### Removed *(BREAKING CHANGE)*
- **Removed Embedded DB Engines (`B6`):** Removed `postgres`, `mongodb`, and `org_postgres_data`/`org_mongodb_data`/`org_mongodb_config` volumes from `stratum-org/docker-compose.yml`. Organizational relational/document data for `delegated` workloads now resides centrally in Tier 1 `stratum-core/database/`, while dedicated per-app engines live inside workload `--profile isolated` stacks.
- **Removed Legacy Profiles & Root Tunnel:** Removed `cloudflared`, `org_ingress`, `egress`, `VALKEY_PASSWORD` (`default` user disabled), and retired profiles (`multi-org`, `cache`, `tunnel`, `relational`, `document`, `dedicated-db`).

---

## [3.0.0] - 2026-11-22

### Added
- **Sovereign Ingress Anteroom (`org_ingress`):** Provisioned `stratum_${TENANT_ORG}_ingress` (`internal: true`, `enable_ipv6: false`) bridging per-org `cloudflared` and `nginx-org-boundary`.
- **Explicit Compose Profiles & Third-Party Notices:** Added profile gating and `THIRD-PARTY-NOTICES.md` (including SSPL v1 notice for `mongo:8.0`).
- **Cache Migration from Redis to Valkey 8.1:** Adopted `valkey/valkey:8.1-alpine` (BSD-3-Clause, ADR-0005) running as `999:1000`.

---

## [1.1.0] - 2026-10-24

### Added
- Dual-homed Layer 7 Boundary Router configuration (`stratum-org-<org>-nginx`) bridging DMZ and tenant internal networks.
- Apache-2.0 licensing.
