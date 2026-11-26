# Stratum-Org — Organization Island Infrastructure

> **«Aislamiento por diseño, no por disciplina»** — *(“Isolation by design, not by discipline”)*  
>  
> Marco universal de infraestructura como código que encapsula a cada organización (tanto en despliegues de una sola organización como en alojamiento multi-inquilino) con su túnel aislado en `tunnel/` (bahía `stratum_${TENANT_ORG}_ingress`), enrutador unidireccional de frontera (`nginx-org-boundary`) y motor soberano **Valkey 8.1** con ACLs por aplicación en `stratum_${TENANT_ORG}_internal`.  
> *Stratum es una arquitectura de referencia y un conjunto de herramientas diseñado para reducir la dependencia de la disciplina operativa, y no constituye garantía de resultado.*
>
> 📖 **[Manual de Operación y Despliegue Paso a Paso](docs/MANUAL_DE_USO.md)** · 📜 **[Third-Party Notices (SSPL / Licenses)](THIRD-PARTY-NOTICES.md)**

[![Architecture](https://img.shields.io/badge/Architecture-Stratum%20Org%20v3.1-4f46e5?style=for-the-badge&logo=docker&logoColor=white)](#1-overview)
[![Architect & Designer](https://img.shields.io/badge/Architect%20%26%20Designer-Sandra%20Gabriela%20Puerto%20Torres%20(SGPT)-f59e0b?style=for-the-badge&logo=shield&logoColor=white)](https://www.linkedin.com/in/sandra-puerto/)
[![Umbrella Organization](https://img.shields.io/badge/Umbrella%20Org-Isora%20Cloud%20Group-0ea5e9?style=for-the-badge&logo=cloud&logoColor=white)](https://stratum.isora.com.co)
[![Boundary](https://img.shields.io/badge/Boundary-Nginx%201.28%20L7%2FL4-0284c7?style=for-the-badge&logo=nginx&logoColor=white)](nginx/nginx.conf.template)
[![Cache](https://img.shields.io/badge/Cache-Valkey%208.1%20ACL%20(BSD--3)-dc2626?style=for-the-badge&logo=linux&logoColor=white)](#3-architecture)
[![Security](https://img.shields.io/badge/Security-Zero%20Public%20Ports%20%7C%20Linux%20Namespaces-emerald?style=for-the-badge)](SECURITY.md)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=for-the-badge)](LICENSE)

**Repository:** `stratum-org`  
**Component:** `organization-island`  
**Revision:** 3.1.0  
**Status:** Production  

---

## 1. Overview

Starting in **v3.1.0**, `stratum-org` is the **universal Tier 2 organizational unit** across the Stratum platform — eliminating the old split between `unique-org` and `multi-org`:

1. **Decoupled Tunnel & Bay ([`tunnel/`](tunnel/README.md)):** Deploys `stratum-tunnel-${TENANT_ORG}` (`cloudflare/cloudflared:2026.2.0`, UID `65532`, metrics disabled) attached strictly to `stratum_tunnel` (`10.201.0.64/26`, `enable_icc=false`) and creates the organization's dedicated ingress bay `stratum_${TENANT_ORG}_ingress` (`internal: true`, `/28` from Docker pool `10.200.0.0/16`, `stratum.role=bay`), connected into Central NPM (`stratum-core/gateway/`).
2. **Boundary Router (`nginx-org-boundary`):** Connects **only** to `stratum_dmz` (`10.201.0.0/26`) and `org_internal` (`stratum_${TENANT_ORG}_internal`, `internal: true`, `/28`). On boot, it auto-detects `ROUTER_DMZ_IP` and `ROUTER_ORG_IP`, writes `/tmp/stratum_http_listen.conf`, binds HTTP strictly to `${ROUTER_DMZ_IP}:80` with `allow ${NPM_DMZ_IP}; deny all;` (zero HTTP listeners on `org_internal`), and binds L4 DB stream forwarders (`:5432`, `:27017`) strictly to `${ROUTER_ORG_IP}`.
3. **Sovereign Valkey 8.1 ACL Broker (`valkey`):** Replaces Redis with `valkey/valkey:8.1-alpine` (**BSD-3-Clause**, ADR-0005), persisting `/data/users.acl` (`chmod 600`) inside volume `org_valkey_data` with `user default off`, `user healthcheck -@all +ping`, and per-workload ACL accounts `<org>_<svc>` scoped to `~<org>_<svc>:* &<org>_<svc>:*` managed hot via `stratum db`.

| Project / Service | Role | Pinned Image | Networks & Protocol |
|---|---|---|---|
| [`tunnel/cloudflared`](tunnel/) | Sovereign Cloudflare Zero Trust Tunnel (`7844` outbound) | `cloudflare/cloudflared:2026.2.0` | `stratum_tunnel` (`10.201.0.64/26`), bay `stratum_${TENANT_ORG}_ingress` |
| `nginx-org-boundary` | Organization Router (L7 Ingress + L4 DB Egress) | `nginx:1.28-alpine` | `stratum_dmz` (`:80` allow `NPM_DMZ_IP`), `org_internal` (`:5432`, `:27017`) |
| `valkey` | Sovereign In-Memory Cache, Locks & Queues | `valkey/valkey:8.1-alpine` | `org_internal` (`:6379`, aliases `valkey`, `cache`, `valkey-bus`, `redis`) |

> **v3.1.0 Breaking Change (`B6`):** Dedicated `postgres` / `mongodb` containers and legacy Compose profiles (`multi-org`, `cache`, `tunnel`, `relational`, `document`, `dedicated-db`) were removed from `stratum-org`. Shared organizational persistence runs centrally in `stratum-core/database/`, while per-app engines run inside workload `--profile isolated` stacks.

---

## 2. Purpose and Scope

**In scope.**
- Kernel network namespace isolation via `stratum_${TENANT_ORG}_ingress` (bay, `/28`) and `stratum_${TENANT_ORG}_internal` (`/28`), both enforcing `internal: true` and `enable_ipv6: false`.
- Strict HTTP ingress binding on `${ROUTER_DMZ_IP}:80` (`allow 127.0.0.1; allow ${NPM_DMZ_IP}; deny all;`) + loopback-only `/healthz`.
- Split-horizon L4 database forwarding (`stratum-database-nginx:5432` / `:27017` on `${ROUTER_ORG_IP}` → `stratum-database-core` over `stratum_dmz`).
- Persistent, hot-reloadable Valkey 8.1 `/data/users.acl` per-service isolation.
- **Zero Public Ports:** Zero host `ports:` published on `0.0.0.0` or `::`.

**Out of scope.**
- Tier 1 `stratum_dmz`, `stratum_tunnel`, `stratum-gateway-npm`, `stratum-core/database/`, and `DOCKER-USER` firewall management (responsibility of `stratum-core`).
- Consumer application runtimes and isolated per-app persistence (responsibility of Tier 3 workloads).

---

## 3. Architecture

### 3.1 Universal Bay & Organizational Island Topology

```mermaid
flowchart TB
    CF_EDGE["Cloudflare Edge (7844 TCP/UDP)"]
    TUN_NET(("stratum_tunnel<br/>10.201.0.64/26, enable_icc=false"))
    CF["tunnel/: stratum-tunnel-&lt;org&gt;<br/>(cloudflared, metrics disabled)"]
    BAY(("Bay: stratum_&lt;org&gt;_ingress<br/>/28 pool, internal:true, stratum.role=bay"))
    NPM["stratum-gateway-npm<br/>(Central NPM, DMZ IP: 10.201.0.10)"]
    DMZ_NET(("stratum_dmz<br/>10.201.0.0/26, internal:true"))
    OrgNginx["nginx-org-boundary<br/>(:80 allow 10.201.0.10 | L4 on ROUTER_ORG_IP)"]
    ORG_NET(("stratum_&lt;org&gt;_internal<br/>/28 pool, internal:true"))
    Valkey[("Valkey 8.1 (/data/users.acl)")]
    App["delegated / isolated Apps"]
    DBProxy["stratum-database-nginx<br/>(DMZ: stratum-database-core)"]

    CF_EDGE <--> TUN_NET <--> CF --> BAY --> NPM
    NPM -->|"HTTP over DMZ"| DMZ_NET -->|":80 on ROUTER_DMZ_IP"| OrgNginx
    OrgNginx --> ORG_NET
    ORG_NET --> Valkey
    ORG_NET --> App
    App -->|":5432 / :27017 on ROUTER_ORG_IP"| OrgNginx
    OrgNginx -.->|"L4 Egress"| DMZ_NET --> DBProxy
```

---

## 4. Deployment Commands

```bash
# Prerequisites: stratum-core (init-core-networks.sh, dmz/, database/, gateway/) running,
# and /etc/docker/daemon.json configured with 10.200.0.0/16 /28 default-address-pools.

# 1. Start the organization's decoupled tunnel & bay first (or via `stratum org create <org>`)
cd tunnel/
cp .env.example .env && chmod 600 .env
# Set TENANT_ORG and CF_TUNNEL_TOKEN
docker compose up -d
cd ..

# 2. Configure & start the organization island (router + Valkey)
cp .env.example .env && chmod 600 .env
# Set TENANT_ORG (matching tunnel/.env) and generate VALKEY_HEALTHCHECK_PASSWORD
docker compose up -d

# 3. Connect Central NPM to this org bay (done automatically by `stratum org create`)
docker network connect "stratum_${TENANT_ORG}_ingress" stratum-gateway-npm
```

---

## 5. Operations, Vhosts & Valkey ACL Verification

```bash
# Verify loopback Nginx health probe (403 to unauthorized DMZ IPs, connection refused on org_internal)
docker compose exec nginx-org-boundary curl -fsS http://127.0.0.1:80/healthz

# Test & hot-reload Nginx after adding vhosts in nginx/conf.d/*.conf
# Note: vhosts MUST `include /tmp/stratum_http_listen.conf;` instead of `listen 80;`
docker compose exec nginx-org-boundary nginx -t -c /tmp/nginx.conf && \
docker compose exec nginx-org-boundary nginx -s reload

# Verify Valkey healthcheck ACL (-@all +ping)
docker compose exec valkey valkey-cli --user healthcheck --no-auth-warning -a "$VALKEY_HEALTHCHECK_PASSWORD" ping
```

Route configuration and Valkey ACL user lifecycle (`<org>_<svc>`) are managed atomically via **`stratum-cli`** (`stratum route add`, `stratum db create -e valkey`, `stratum doctor --reconcile`).

---

## 6. Security Hardening & Residual Risks

1. **Strict Listener Binding:** HTTP `:80` binds exclusively to `${ROUTER_DMZ_IP}` (`allow ${NPM_DMZ_IP}; deny all;`) and L4 streams `:5432`/`:27017` bind exclusively to `${ROUTER_ORG_IP}` (`deny ${STRATUM_DMZ_SUBNET};`).
2. **Central NPM L7 Blast Radius (ADR-0006):** Compromising Central NPM affects HTTP paths across connected org bays; L4 persistence remains blocked at `database/` (`deny ${NPM_DMZ_IP};`) and org routers validate `NPM_DMZ_IP` at IP layer (future mTLS planned).
3. **Intra-Organization Network (`org_internal`):** Peer `--profile delegated` apps inside the same org share `stratum_${TENANT_ORG}_internal`; isolate untrusted/high-risk apps using **`--profile isolated`** (`<app>_internal`).
4. **Valkey 8.1 Persistence & ACLs:** `org_valkey_data` stores `/data/users.acl` (`0600`) with `user default off`, `user healthcheck -@all +ping`, and per-service key/pubsub prefixes (`~<org>_<svc>:* &<org>_<svc>:*`).

---

## 7. Architecture, Design & Ownership

**Stratum Organization Island Tier** was architected and designed by **Sandra Gabriela Puerto Torres (SGPT)** (not the code creator), and is distributed under her associated brand **Isora Cloud Group** solely under the **Apache-2.0** license.

* **Architecture & Systems Design:** Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group
* **Code Generation & AI Engineering:**
  * **Google Antigravity AI:** Source code generation, lead agentic pair programming, Valkey 8.1 ACL migration, universal `stratum-org` redesign & CI hardening.
  * **DeepSeek:** Code generation and initial v1 foundational synthesis.
* **Websites:** [https://stratum.isora.com.co](https://stratum.isora.com.co) · [https://sandrapuerto.com](https://sandrapuerto.com)
* **Contacts:** [contact@isora.com.co](mailto:contact@isora.com.co) · [security@isora.com.co](mailto:security@isora.com.co) · [legal@isora.com.co](mailto:legal@isora.com.co)

---

## 8. Document Control

| Field | Value |
|---|---|
| Repository | `stratum-org` |
| Component | `organization-island` |
| Titular / Architect | Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group |
| Revision | 3.1.0 |
| Status | Production |
| License | Apache-2.0 |

---

## 9. Legal Disclaimer & Trademarks Notice

> **IMPORTANT LEGAL NOTICE / AVISO LEGAL:**  
> **No Guarantee of Outcome (Obligación de medio, no de resultado):**  
> `stratum-org` provides architectural blueprints and reference configurations to isolate tenant workloads using Linux kernel network namespaces and container hardening. It is provided on an **"AS IS"** basis, without warranties of any kind, whether express, implied, statutory, or otherwise. Operators remain solely responsible for validating their own firewall configurations, container capabilities, and access controls on the target Linux host. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for upstream container licenses.

### Trademarks & Nominative Fair Use

All product names and trademarks (**Nginx®**, **Docker®**, **Valkey™**, **Redis®** [strictly nominative RESP wire-protocol compatibility], **PostgreSQL®**, **MongoDB®**, and **Cloudflare®**) belong to their respective owners and do not imply endorsement or affiliation.
