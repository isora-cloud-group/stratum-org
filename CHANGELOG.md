# Changelog — Stratum-Org (Organization Island Infrastructure)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [3.0.0] - 2026-11-22

### Added
- **Sovereign Ingress Anteroom (`org_ingress`):** Provisioned `stratum_${TENANT_ORG}_ingress` (`internal: true`, `enable_ipv6: false`, `/28` IPAM via `TENANT_INGRESS_SUBNET`) bridging per-org `cloudflared` and `nginx-org-boundary` without a shared NPM blast radius (`CON-01`, Decisión B).
- **Explicit Compose Profiles:** Enforced explicit `profiles:` across all 5 services (`multi-org`, `cache`, `tunnel`, `relational`, `document`, `dedicated-db`) so no scenario service boots unprofiled.
- **Third-Party License Governance:** Added [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) aligned with `stratum-core` (including high-risk SSPL v1 commercial notice for `mongo:8.0`, BSD-3-Clause for `valkey/valkey:8.1-alpine`, and nominative Redis® trademark notice).
- **CI/CD & Supply Chain Tooling:** Added `renovate.json`, `.gitattributes` LF rule for `*.template`, and enhanced `.github/workflows/ci.yml` with `actionlint`, `gitleaks`, `trivy`, template `nginx -t` validation, and live isolated smoke tests for Valkey 8.1 ACLs and `CON-01` `403`/`404` HTTP barrier enforcement.
- **Operational & Governance Docs:** Documented mandatory queue-draining warning prior to migrating from Redis to Valkey, Shared Responsibility disclaimer for intra-org `org_internal` traffic, Zero Public Ports policy, and Linux kernel network namespace + `DOCKER-USER` isolation.

### Changed
- **Cache Migration from Redis to Valkey 8.1 (`valkey`):** Replaced `redis:latest` with `valkey/valkey:8.1-alpine` (BSD-3-Clause, ADR-0005), non-root `user: "999:1000"` (`valkey`), POSIX entrypoint writing `/tmp/users.acl` (`chmod 600`, `umask 077`) disabling administrative commands (`ACL`, `CONFIG`, `MODULE`, `DEBUG`, `SHUTDOWN`, `SAVE`, `BGSAVE`, `BGREWRITEAOF`, `REPLICAOF`, `SLAVEOF`), `REDISCLI_AUTH` healthcheck, and `org_internal` aliases (`valkey`, `cache`, `valkey-bus`, nominative `redis`).
- **Sovereign Tunnel Refactor:** Moved `cloudflared` from legacy `gateway_internal` (`--token` CLI arg) to `egress` + `org_ingress` using `TUNNEL_TOKEN` env var (`cloudflare/cloudflared:2026.2.0`, `user: "65532:65532"`).
- **Templated Boundary Config:** Replaced `nginx/nginx.conf` with `nginx/nginx.conf.template` rendered via `envsubst` to `/tmp/nginx.conf`.
- **Pinned Image Versions:** Replaced all `:latest` tags across `docker-compose.yml` and `.env.example` (`2026.2.0`, `1.28-alpine`, `8.1-alpine`, `16-alpine`, `8.0`) and removed legacy `all` profile.
- **Database Hardening:** Added `password_encryption=scram-sha-256` and `POSTGRES_INITDB_ARGS` SCRAM enforcement on PostgreSQL 16; switched MongoDB 8.0 healthcheck auth to `process.env` and standardized `MONGO_ROOT_USERNAME`.

### Fixed
- Fixed YAML syntax error at `.github/workflows/ci.yml:111` reported by `actionlint`.
- Fixed Nginx phase ordering (`try_files` precontent phase) so `allow ${TENANT_INGRESS_SUBNET}; deny all;` and loopback `/healthz` return `403 Forbidden` to unauthorized networks instead of bypassing via rewrite-phase `return`.
- Replaced deprecated `X-XSS-Protection: 1; mode=block` with `0` and aligned `client_max_body_size 250M` documentation.
- Fixed outdated `docker compose exec` service references, `ORGANIZATION_SUBNET` typo, and capabilities list across `README.md`, `docs/MANUAL_DE_USO.md`, `CLAUDE.md`, and `.cursorrules`.

### Security
- Enforced `allow ${TENANT_INGRESS_SUBNET}; deny all;` in Nginx HTTP (`http {}` and default `server`) and `deny ${STRATUM_DMZ_SUBNET}; deny ${TENANT_INGRESS_SUBNET}; allow all;` in Nginx `stream {}`.

---

## [1.1.0] - 2026-10-24

### Added
- Dual-homed Layer 7 Boundary Router configuration (`stratum-org-<org>-nginx`) bridging DMZ and tenant internal networks.
- Declarative route loading via `nginx/conf.d/*.conf` supporting dynamic reload with zero downtime.
- Outbound Cloudflare Zero Trust Tunnel orchestrator configuration.
- Apache-2.0 licensing.

### Security
- Enforced `read_only: true` on container root filesystems.
- Hardened volatile runtime state using `tmpfs` mounts with `nosuid,nodev,noexec` per CIS benchmarks.
- Enforced `no-new-privileges: true` and least-privilege capability dropping.
