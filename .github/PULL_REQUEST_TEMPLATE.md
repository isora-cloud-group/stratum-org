## Description
Please include a concise summary of the architectural or configuration changes introduced in this Pull Request.

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature / component capability
- [ ] Security hardening update
- [ ] Documentation or runbook update

## Stratum Architectural Checklist
- [ ] `docker compose --env-file .env.example --profile multi-org --profile cache --profile tunnel --profile dedicated-db config --quiet` passes across all explicit profiles (zero unprofiled services, no legacy `all`).
- [ ] Zero Public Ports (`0.0.0.0` / `::` / host `ports:` prohibited).
- [ ] `org_ingress` and `org_internal` retain `internal: true` and `enable_ipv6: false`.
- [ ] Containers retain `read_only: true`, `no-new-privileges: true`, and `cap_drop: [ALL]`.
- [ ] Nginx template syntax verified via `envsubst` + `nginx -t -c /tmp/nginx.conf` (with `TENANT_INGRESS_SUBNET` barrier).
