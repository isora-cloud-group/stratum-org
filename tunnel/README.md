# Stratum-Org · `tunnel/`

> *Isolation by design, not by discipline.*

Dedicated, independent Docker Compose sub-project for the per-organization `cloudflared` edge agent (`stratum-tunnel-<org>`).

## Network Attachment & Bay Contract
- Attaches strictly to `stratum_tunnel` (`external: true`, `enable_icc=false`, `DOCKER-USER` restricted to port `7844`).
- Provisions the organization's private ingress bay `stratum_${TENANT_ORG}_ingress` (`internal: true`, `enable_ipv6: false`, dynamically allocated `/28` from `10.200.0.0/16`), labeled `stratum.org=${TENANT_ORG}` and `stratum.role=bay`.
- Metrics and management diagnostics are disabled/loopback-restricted (`--metrics 127.0.0.1:0`, `TUNNEL_MANAGEMENT_DIAGNOSTICS=false`).

## Usage
```bash
cp .env.example .env && chmod 600 .env
# Populate TENANT_ORG and CF_TUNNEL_TOKEN
docker compose up -d
# Verify bay creation:
docker network inspect stratum_<org>_ingress --format '{{.Internal}} {{index .Labels "stratum.role"}}'
```
