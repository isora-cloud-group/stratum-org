# Changelog — Stratum-Org (Organization Island Infrastructure)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] - 2026-10-24

### Added
- Dual-homed Layer 7 Boundary Router configuration (`stratum-org-<org>-nginx`) bridging DMZ and tenant internal networks.
- Declarative route loading via `nginx/conf.d/*.conf` supporting dynamic reload with zero downtime.
- Outbound Cloudflare Zero Trust Tunnel orchestrator configuration.
- FSL-1.1-Apache-2.0 licensing.

### Security
- Enforced `read_only: true` on container root filesystems.
- Hardened volatile runtime state using `tmpfs` mounts with `nosuid,nodev,noexec` per CIS benchmarks.
- Enforced `no-new-privileges: true` and least-privilege capability dropping.
