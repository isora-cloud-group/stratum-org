# Security Policy

**Repository:** `stratum-org`  
**Security Operations:** security@isora.com.co  
**General Contact:** contact@isora.com.co  
**Revision:** 3.0.0  
**Status:** Production  

---

## 1. Supported Versions

Security updates are provided for the following active revisions:

| Component | Supported Revision | Status |
|---|---|---|
| `organization-island` | 3.0.x | :white_check_mark: Active / Supported |
| Platform Baseline | 3.0.x | :white_check_mark: Supported |
| Older releases | < 2.0 | :x: Unsupported |

---

## 2. Reporting a Vulnerability

**Do not report security vulnerabilities through public GitHub issues, discussions, or any other public channel.**

To report a vulnerability, send an email to:

> **security@isora.com.co**

Include the following information in the report:

1. **Type of vulnerability:** (e.g., cross-tenant network leakage, ingress barrier bypass, L4 stream exposure, capability escalation, credential leak in process args).
2. **Affected component:** Specify `cloudflared`, `nginx-org-boundary`, `nginx.conf.template`, `valkey`, `postgres`, `mongodb`, or `docker-compose.yml`.
3. **Affected revision:** Declare the revision number (e.g., 3.0.0).
4. **Description:** Precise description of the vulnerability.
5. **Reproduction steps:** Minimal, reproducible sequence of actions.
6. **Impact assessment:** Evaluation of potential multi-tenant compromise.

---

## 3. Response Timeline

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

## 5. Scope

### 5.1 In scope

- Multi-tenant boundary leaks between `stratum_egress`, `stratum_${TENANT_ORG}_ingress`, `stratum_dmz`, and `stratum_${TENANT_ORG}_internal`.
- Bypasses of the unidirectional HTTP barrier (`allow ${TENANT_INGRESS_SUBNET}; deny all;`) or `stream {}` access controls in `nginx/nginx.conf.template`.
- Weaknesses in Valkey 8.1 `--aclfile` command restrictions (`CONFIG`, `MODULE`, `DEBUG`, `SHUTDOWN`, `ACL`, `SAVE`, `BGSAVE`, `BGREWRITEAOF`, `REPLICAOF`, `SLAVEOF`), PostgreSQL `scram-sha-256` enforcement, or credential exposure in container argv.
- Unprofiled services bypassing explicit Compose profile gating, or any host port bindings (`0.0.0.0` / `::` / host `ports:`).

### 5.2 Out of scope

- Vulnerabilities in upstream container images (`valkey`, `nginx`, `cloudflare/cloudflared`, `postgres`, `mongo`; note nominative compatibility references to **Redis®**). Report these upstream.
- Vulnerabilities in consumer workload applications (e.g., web applications, internal APIs).
- Intra-organization lateral movement between applications sharing `stratum_${TENANT_ORG}_internal` when the operator deploys standard `multi-org` instead of `multi-org-dedicated` (governed by Shared Responsibility — see `README.md`).
- Denial-of-service requiring physical or root access to the host.

---

## 6. Safe Harbor

Security research conducted in good faith against deployments of `stratum-org` is considered authorized. The maintainer will not pursue legal action against researchers adhering to standard responsible disclosure guidelines.

---

## 7. Security Hardening Controls for Operators

1. **Zero Public Ports:** Containers publish zero ports to `0.0.0.0`, `::`, or physical host interfaces.
2. **Linux Kernel Network Namespace Isolation:** `stratum_${TENANT_ORG}_ingress` and `stratum_${TENANT_ORG}_internal` both enforce `internal: true` and `enable_ipv6: false`, paired with `stratum_egress` (`enable_icc=false`) and `DOCKER-USER` kernel firewall rules in `stratum-core`.
3. **Unidirectional Boundary & L4 Controls:** `nginx/nginx.conf.template` restricts HTTP `:80` strictly to `${TENANT_INGRESS_SUBNET}` (loopback only on `/healthz`) and denies `stratum_dmz`/`org_ingress` on `stream {}`.
4. **Valkey 8.1 ACLs & `read_only: true`:** Non-root execution (`999:1000` on Valkey, `65532:65532` on `cloudflared`), `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges:true`, and volatile `tmpfs` (`nosuid,nodev,noexec`).
5. **Pinned Versioning & Supply Chain Hygiene:** No `:latest` image tags; digests/versions managed via Renovate and verified with Trivy, Gitleaks, and Actionlint. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for upstream license obligations (including MongoDB SSPL v1).

---

## 8. Document Control

| Field | Value |
|---|---|
| Repository | `stratum-org` |
| Maintainer | Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group (security@isora.com.co) |
| Revision | 3.0.0 |
| Status | Production |
| Classification | Public Security Policy |
