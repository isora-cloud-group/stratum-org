# CLAUDE.md — Stratum-Org Guidelines & Architecture Directives

> **«Aislamiento por diseño, no por disciplina»** — *(“Isolation by design, not by discipline”)*

## Repository Overview
`stratum-org` is the Tier 2 Organization Island template for the **Stratum Sovereign Multi-Tenant Architecture**. It provisions an isolated administrative boundary for a single client/tenant, encapsulating workloads in a private internal network with split-horizon database forwarding and a sovereign local Redis.

## Architectural Contracts
1. **Network Separation:**
   - The frontier router (`stratum-org-<org>-nginx`) is dual-homed: connected to `stratum_dmz` and `stratum_<org>_internal`.
   - The private network `stratum_<org>_internal` must have `internal: true`.
   - Workloads and Redis NEVER connect directly to `stratum_dmz`.
2. **Split-Horizon Forwarding:**
   - Nginx exposes the alias `stratum-database-nginx` on the internal network.
   - TCP connections to `:5432` and `:27017` are intercepted via `stream` and proxied across the DMZ to `stratum-database-core`.
3. **Sovereign Local Redis:**
   - Dedicated Redis 7 container for each tenant with `read_only: true`, `cap_drop: ALL`, and tmpfs.
4. **Zero Host Ports:**
   - Ingress is mediated strictly by Cloudflare Tunnel and Stratum Gateway.

## Validation Commands
```bash
# Validate Docker Compose configuration:
docker compose config

# Reload Nginx configuration without downtime:
docker compose exec stratum-org-<org>-nginx nginx -s reload
```

## Attribution & Legal
- **Author & Copyright:** Sandra Gabriela Puerto Torres / Isora Cloud Group
- **License:** Apache License, Version 2.0 (Apache-2.0)
- **Version:** 1.1.0
