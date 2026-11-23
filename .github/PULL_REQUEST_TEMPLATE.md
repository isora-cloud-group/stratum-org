## Description
Please include a concise summary of the architectural or configuration changes introduced in this Pull Request.

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature / component capability
- [ ] Security hardening update
- [ ] Documentation or runbook update

## Stratum Architectural Checklist
- [ ] `docker compose --env-file .env.example config --quiet` and `(cd tunnel && docker compose --env-file .env.example config --quiet)` pass (zero unprofiled/legacy services).
- [ ] Zero Public Ports (`0.0.0.0` / `::` / host `ports:` prohibited).
- [ ] `org_ingress` (in `tunnel/`) and `org_internal` retain `internal: true` and `enable_ipv6: false`.
- [ ] Containers retain `read_only: true`, `no-new-privileges: true`, and `cap_drop: [ALL]`.
- [ ] Nginx template syntax verified via `nginx -t` enforcing `allow ${NPM_DMZ_IP}; deny all;` on `${ROUTER_DMZ_IP}:80`.
