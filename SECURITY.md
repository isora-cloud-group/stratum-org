# Security Policy

**Repository:** `stratum-org`  
**Security Operations:** security@isora.com.co  
**General Contact:** contact@isora.com.co  
**Revision:** 3.1.0  
**Status:** Production  

---

## 1. Supported Versions

Security updates are provided for the following active revisions:

| Component | Supported Revision | Status |
|---|---|---|
| `organization-island` (`nginx-org-boundary` + `valkey`) | 3.1.x | :white_check_mark: Active / Supported |
| `organization-tunnel` (`tunnel/`) | 3.1.x | :white_check_mark: Active / Supported |
| Platform Baseline | 3.1.x | :white_check_mark: Supported |
| Older releases (`< 3.1`, embedded Postgres/Mongo, legacy profiles) | < 3.1 | :x: Retired / Unsupported |

---

## 2. Reporting a Vulnerability

**Do not report security vulnerabilities through public GitHub issues, discussions, or any other public channel.**

To report a vulnerability, send an email to:

> **security@isora.com.co**

Include the following information in the report:

1. **Type of vulnerability:** (e.g., cross-tenant network leakage, router IP listener/allowlist bypass, L4 stream exposure, Valkey ACL bypass, capability escalation, credential leak in process args).
2. **Affected component:** Specify `tunnel/`, `nginx-org-boundary`, `nginx.conf.template`, `valkey`, or `docker-compose.yml`.
3. **Affected revision:** Declare the revision number (e.g., 3.1.0).
4. **Description:** Precise description of the vulnerability.
5. **Reproduction steps:** Minimal, reproducible sequence of actions.
6. **Impact assessment:** Evaluation of potential multi-tenant compromise.

---

## 3. Response Timeline

*(Voluntary, non-binding targets only — community open-source project with no commercial SLA)*

| Stage | Target |
|---|---|
| Acknowledgment of receipt | Within 48 hours |
| Initial assessment and severity classification | Within 7 days |
| Remediation for critical issues | As soon as feasible |
| Remediation for high severity | Within 30 days |
| Remediation for medium severity | Within 90 days |
| Public disclosure | Coordinated with reporter post-release |

---

## 4. Disclosure Process

1. **Report received:** Reporter receives acknowledgment.
2. **Triage:** Issue reproduced and classified.
3. **Remediation:** Patch validated in staging environment.
4. **Release:** Fix published as new component revision.
5. **Advisory:** Coordinated public advisory issued.

---

## 5. Scope & Explicitly Accepted Residual Risks

### 5.1 In scope

- Multi-tenant boundary leaks between `stratum_tunnel`, `stratum_${TENANT_ORG}_ingress` (bay), `stratum_dmz`, and `stratum_${TENANT_ORG}_internal`.
- Bypasses of router HTTP listener binding (`listen ${ROUTER_DMZ_IP}:80`), `allow ${NPM_DMZ_IP}; deny all;`, `/healthz` loopback restriction, or `stream {}` `ROUTER_ORG_IP` binding in `nginx/nginx.conf.template`.
- Weaknesses in Valkey 8.1 `/data/users.acl` (`user default off`, `-@all +ping` ordering on `healthcheck`, or `~<org>_<svc>:* &<org>_<svc>:*` per-workload prefix enforcement).
- Any host port bindings (`ports:` in Compose files).

### 5.2 Out of scope & Residual Risks

- Vulnerabilities in upstream container images (`valkey`, `nginx`, `cloudflare/cloudflared`; note nominative compatibility references to **Redis®**). Report these upstream.
- Vulnerabilities in consumer workload applications (web applications, workers, APIs).
- **Central NPM L7 Blast Radius (ADR-0006):** Inbound web traffic passes through Central NPM (`stratum-core/gateway/`, `NPM_DMZ_IP`) before reaching `nginx-org-boundary`. Compromise of Central NPM exposes L7 HTTP paths traversing active bays (though L4 database engines remain blocked via `deny ${NPM_DMZ_IP};`).
- **IP-Based Router Authentication without mTLS (ADR-0006):** `nginx-org-boundary` trusts `${NPM_DMZ_IP}` at the IP layer inside `internal: true` `stratum_dmz`; mutual TLS between Central NPM and org routers is planned for a future release.
- **Intra-Organization Lateral Risk (`delegated` workloads):** Workloads sharing `stratum_${TENANT_ORG}_internal` share an internal bridge; deploy untrusted/high-risk apps under `--profile isolated` (private `<app>_internal` + dedicated engines).
- Denial-of-service requiring physical or root host access.

---

## 6. Safe Harbor

Security research conducted in good faith against deployments of `stratum-org` is considered authorized. The maintainer will not pursue legal action against researchers adhering to standard responsible disclosure guidelines.

---

## 7. Security Hardening Controls for Operators

1. **Zero Public Ports:** Containers publish zero host `ports:` (`0.0.0.0` / `::` prohibited).
2. **Linux Kernel Network Namespace Isolation:** `stratum_${TENANT_ORG}_ingress` (bay) and `stratum_${TENANT_ORG}_internal` enforce `internal: true` and `enable_ipv6: false` (allocated as `/28` from `10.200.0.0/16`), paired with `stratum_tunnel` (`enable_icc=false`, `DOCKER-USER`).
3. **Router Listener & Allowlist Isolation:** HTTP `:80` listens solely on `${ROUTER_DMZ_IP}` (`127.0.0.1` for `/healthz`), permitting only `${NPM_DMZ_IP}`, while `stream {}` listens solely on `${ROUTER_ORG_IP}` and denies `${STRATUM_DMZ_SUBNET}`.
4. **Valkey 8.1 Persistent ACLs (`0600`):** Non-root execution (`999:1000`), `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges:true`, `--aclfile /data/users.acl` (`user default off`).
5. **Pinned Versioning & Supply Chain Hygiene:** No `:latest` tags; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## 8. Document Control

| Field | Value |
|---|---|
| Repository | `stratum-org` |
| Contact | security@isora.com.co (General: contact@isora.com.co) |
| Revision | 3.1.0 |
| Status | Production |
| Classification | Public Security Policy |
