## Description
Please include a concise summary of the architectural or configuration changes introduced in this Pull Request.

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature / component capability
- [ ] Security hardening update
- [ ] Documentation or runbook update

## Stratum Architectural Checklist
- [ ] `docker compose config --quiet` passes across all profiles (`default`, `cache`, `tunnel`, `dedicated-db`, `all`).
- [ ] Zero physical host ports (`0.0.0.0` or `127.0.0.1`) are exposed.
- [ ] `org_internal` network retains `internal: true`.
- [ ] Container retains `read_only: true`, `no-new-privileges: true`, and `cap_drop: [ALL]`.
- [ ] Nginx configuration syntax verified (`nginx -t`).
