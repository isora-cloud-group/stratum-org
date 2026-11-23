# Third-Party Notices & Upstream Container Licenses — Stratum-Org

> **Informational Notice — Not Legal Advice:**  
> Stratum-Org (the infrastructure orchestration, Compose definitions, Nginx templates, and documentation created by **Sandra Gabriela Puerto Torres (SGPT)** / **Isora Cloud Group**) is distributed under the **Apache License, Version 2.0 (Apache-2.0)**. When deploying `stratum-org`, operators pull and execute upstream third-party software images from their respective distributors under each project's own license terms.  
>  
> This inventory summarizes the declared upstream licenses for planning and transparency **without offering legal opinions**. Before offering any Stratum deployment as a hosted or commercial managed service to external third parties, review flagged items (`[LEGAL-REVIEW-REQUIRED]`) with qualified intellectual property counsel.

---

## 1. Images Orchestrated Directly by `stratum-org`

| Image / Project | Role in `stratum-org` | Upstream License | Managed Commercial Deployment Flag |
| :--- | :--- | :--- | :--- |
| **`valkey/valkey:8.1-alpine`** | Sovereign tenant in-memory cache, locks & queues (replaces Redis) | **BSD-3-Clause** (Linux Foundation) | Permissive OSI license. Resolves RSALv2 / SSPLv1 / AGPLv3 restrictions in upstream Redis >= 7.4. Retain upstream copyright and BSD-3-Clause notices. |
| **`nginx:1.28-alpine`** | Organization boundary router (`nginx-org-boundary`: L7 ingress + L4 DB stream forwarder) | **BSD-2-Clause** | Permissive OSI license. |
| **`cloudflare/cloudflared:2026.2.0`** | Organization Zero Trust outbound tunnel agent (`tunnel/` sub-project) | **Apache-2.0** | Permissive code license; runtime operation requires compliance with Cloudflare Zero Trust Service Terms. |

---

## 2. Related Stratum Suite Upstream Images (Tier 1 & Tier 3 Context)

Database engines (`postgres:16-alpine`, `mongo:8.0`) live in Tier 1 `stratum-core/database/` (consumed via L4 `nginx-org-boundary`) or per-app `--profile isolated` deployments:
- **`postgres:16-alpine`**: **PostgreSQL License** (Permissive).
- **`mongo:8.0`**: **SSPL v1** (`[LEGAL-REVIEW-REQUIRED — HIGH]` if offered as a third-party hosted/managed service).
- **`jc21/nginx-proxy-manager:2.12.3`** (`stratum-core/gateway/` Central NPM): **MIT License** (bundles OpenResty / Certbot components).
- **`nextcloud:31-apache`** (`stratum-nextcloud`): **AGPL-3.0** (`[LEGAL-REVIEW-REQUIRED — MEDIUM/HIGH]`).
- **`sharelatex/sharelatex:5.5.0`** (`stratum-overleaf` / Overleaf CE): **AGPL-3.0** (`[LEGAL-REVIEW-REQUIRED — MEDIUM/HIGH]`).
- **`alpine:3.21`**: **MIT** (base userland utilities under BusyBox/GPLv2).

See the central `stratum-core` [THIRD-PARTY-NOTICES.md](../stratum-core/THIRD-PARTY-NOTICES.md) for the complete ecosystem matrix.

---

## 3. Nominative Trademark Fair Use Notice

All references to third-party trademarks (including **Redis®**, which is cited strictly in a nominative sense when documenting historical architecture ADRs, migration drain notices, compatibility aliases such as `redis`, or framework client compatibility for **RESP2/RESP3** wire-protocol clients such as `phpredis`, `redis-py`, `ioredis`, or `spring-boot-starter-data-redis`) remain the exclusive property of their respective trademark owners and do not imply endorsement, sponsorship, or affiliation.
