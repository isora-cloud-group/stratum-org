# Third-Party Notices & Upstream Container Licenses — Stratum-Org

> **Informational Notice — Not Legal Advice:**  
> Stratum-Org (the infrastructure orchestration, Compose definitions, Nginx templates, and documentation created by **Sandra Gabriela Puerto Torres (SGPT)** / **Isora Cloud Group**) is distributed under the **Apache License, Version 2.0 (Apache-2.0)**. When deploying `stratum-org`, operators pull and execute upstream third-party software images from their respective distributors under each project's own license terms.  
>  
> This inventory summarizes the declared upstream licenses for planning and transparency **without offering legal opinions**. Before offering any Stratum deployment as a hosted or commercial managed service to external third parties, review flagged items (`[LEGAL-REVIEW-REQUIRED]`) with qualified intellectual property counsel.

---

## 1. Images Orchestrated Directly by `stratum-org`

| Image / Project | Role in `stratum-org` | Upstream License | Managed Commercial Deployment Flag |
| :--- | :--- | :--- | :--- |
| **`valkey/valkey:8.1-alpine`** | Sovereign tenant in-memory cache, locks & queues (`cache` profile, replaces Redis) | **BSD-3-Clause** (Linux Foundation) | Permissive OSI license. Resolves the RSALv2 / SSPLv1 / AGPLv3 restrictions introduced in upstream Redis >= 7.4. Retain upstream copyright and BSD-3-Clause notices. |
| **`nginx:1.28-alpine`** | Organization boundary router (`multi-org` profile: HTTP ingress barrier & L4 DB stream proxy) | **BSD-2-Clause** | Permissive OSI license. |
| **`cloudflare/cloudflared:2026.2.0`** | Sovereign organization Zero Trust outbound tunnel daemon (`tunnel` profile) | **Apache-2.0** | Permissive code license; runtime operation requires compliance with Cloudflare Zero Trust Service Terms. |
| **`postgres:16-alpine`** | Optional dedicated tenant relational engine (`relational` / `dedicated-db` profiles) | **PostgreSQL License** (Permissive, MIT/BSD-style) | Permissive OSI license. Retain upstream copyright notice. |
| **`mongo:8.0`** | Optional dedicated tenant document engine (`document` / `dedicated-db` profiles, `rs0`) | **SSPL v1** (Server Side Public License v1) | **[LEGAL-REVIEW-REQUIRED — HIGH]:** SSPL v1 Section 13 imposes broad copyleft source-release conditions when offering the functionality of the program as a third-party hosted/managed service ("offering the functionality of the Program as a service"). Review with qualified legal counsel before commercial SaaS or managed DBaaS offerings. |

---

## 2. Related Stratum Suite Upstream Images (Context)

For full upstream license alignment across Tier 1 (`stratum-core`) and Tier 3 workloads connected to `stratum-org`:
- **`nextcloud:31-apache`** (`stratum-nextcloud`): **AGPL-3.0** (`[LEGAL-REVIEW-REQUIRED — MEDIUM/HIGH]`).
- **`sharelatex/sharelatex:5.5.0`** (`overleaf-stratum` / Overleaf CE): **AGPL-3.0** (`[LEGAL-REVIEW-REQUIRED — MEDIUM/HIGH]`).
- **`jc21/nginx-proxy-manager:2.12.3`** (`stratum-core/gateway` `unique-org` only): **MIT** (bundles OpenResty / Certbot components).
- **`alpine:3.21`**: **MIT** (base userland contains BusyBox/GPLv2 utilities).

See the central `stratum-core` [THIRD-PARTY-NOTICES.md](../stratum-core/THIRD-PARTY-NOTICES.md) for the complete ecosystem matrix.

---

## 3. Nominative Trademark Fair Use Notice

All references to third-party trademarks (including **Redis®**, which is cited strictly in a nominative sense when documenting historical architecture ADRs, migration drain notices, compatibility aliases such as `redis`, or framework client compatibility for **RESP2/RESP3** wire-protocol clients such as `phpredis`, `redis-py`, `ioredis`, or `spring-boot-starter-data-redis`) remain the exclusive property of their respective trademark owners and do not imply endorsement, sponsorship, or affiliation.
