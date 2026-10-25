# Security Policy

**Repository:** `stratum-org`  
**Security Operations:** security@isora.com.co  
**General Contact:** contact@isora.com.co  
**Revision:** 1.0.0  
**Status:** Production  

---

## 1. Supported Versions

Security updates are provided for the following active revisions:

| Component | Supported Revision | Status |
|---|---|---|
| `organization-island` | 1.0.x | :white_check_mark: Active / Supported |
| Platform Baseline | 1.x / 2.x | :white_check_mark: Supported |

---

## 2. Reporting a Vulnerability

**Do not report security vulnerabilities through public GitHub issues, discussions, or any other public channel.**

To report a vulnerability, send an email to:

> **security@isora.com.co**

Include the following information in the report:

1. **Type of vulnerability:** (e.g., cross-tenant network leakage, L7 proxy bypass, capability escalation, header spoofing).
2. **Affected component:** Specify `nginx-org-boundary`, `nginx.conf`, or `docker-compose.yml`.
3. **Affected revision:** Declare the revision number (e.g., 1.0.0).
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

- Multi-tenant boundary leaks between `stratum_dmz` and `stratum_${TENANT_ORG}_internal`.
- Weaknesses in Nginx configuration allowing host header injection or unauthenticated proxying.
- Privilege escalation or container breakout vectors in `nginx-org-boundary`.

### 5.2 Out of scope

- Vulnerabilities in upstream `nginx:alpine` image binaries (report upstream).
- Vulnerabilities in consumer workload applications (e.g., web applications, internal APIs).
- Denial-of-service requiring physical or root access to the host.

---

## 6. Safe Harbor

Security research conducted in good faith against deployments of `stratum-org` is considered authorized. The maintainer will not pursue legal action against researchers adhering to standard responsible disclosure guidelines.

---

## 7. Security Hardening Controls for Operators

1. **No Host Published Ports:** Containers bind zero ports directly to the physical host.
2. **Dual-Homed Network Isolation:** Only the boundary proxy bridges the DMZ and internal workload networks.
3. **`read_only: true` Root Filesystem:** Prevents filesystem tampering.
4. **Least Privilege POSIX Capabilities:** Enforces `cap_drop: [ALL]`.
5. **Volatile Memory Storage:** Uses `tmpfs` for temporary files, eliminating host disk writes.

---

## 8. Document Control

| Field | Value |
|---|---|
| Repository | `stratum-org` |
| Maintainer | Sandra Gabriela Puerto Torres / Isora Cloud Group (security@isora.com.co) |
| Revision | 1.0.0 |
| Status | Production |
| Classification | Public Security Policy |