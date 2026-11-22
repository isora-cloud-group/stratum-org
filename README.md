# Stratum-Org — Organization Island Infrastructure

> **«Aislamiento por diseño, no por disciplina»** — *(“Isolation by design, not by discipline”)*  
>  
> Marco de infraestructura como código que delimita a cada organización en su propia antesala de ingreso (`stratum_${TENANT_ORG}_ingress`) y red interna aislada (`stratum_${TENANT_ORG}_internal`), con enrutamiento de frontera capa 7/4, túnel soberano y motor en memoria **Valkey 8.1** dentro del ecosistema **Stratum Sovereign Multi-Tenant Architecture**.  
> *Stratum es una arquitectura de referencia y un conjunto de herramientas para operar múltiples organizaciones (inquilinos) sobre una misma infraestructura, con aislamiento mediante namespaces de red del kernel Linux y reglas de firewall `DOCKER-USER`. Está diseñada para reducir la dependencia de la disciplina operativa en el aislamiento entre inquilinos, y no constituye garantía de resultado.*
>
> 📖 **[Manual de Operación y Despliegue Paso a Paso](docs/MANUAL_DE_USO.md)** · 📜 **[Third-Party Notices (SSPL / Licenses)](THIRD-PARTY-NOTICES.md)**

[![Architecture](https://img.shields.io/badge/Architecture-Stratum%20Org%20v3.0-4f46e5?style=for-the-badge&logo=docker&logoColor=white)](#1-overview)
[![Author](https://img.shields.io/badge/Copyright%20%26%20Architect-Sandra%20Gabriela%20Puerto%20Torres%20(SGPT)-f59e0b?style=for-the-badge&logo=shield&logoColor=white)](https://sandrapuerto.com)
[![Distributor](https://img.shields.io/badge/Distributor-Isora%20Cloud%20Group-0ea5e9?style=for-the-badge&logo=cloud&logoColor=white)](https://stratum.isora.com.co)
[![Boundary](https://img.shields.io/badge/Boundary-Nginx%201.28%20L7%2FL4-0284c7?style=for-the-badge&logo=nginx&logoColor=white)](nginx/nginx.conf.template)
[![Cache](https://img.shields.io/badge/Cache-Valkey%208.1%20ACL%20(BSD--3)-dc2626?style=for-the-badge&logo=linux&logoColor=white)](#3-architecture)
[![Security](https://img.shields.io/badge/Security-Zero%20Public%20Ports%20%7C%20Linux%20Namespaces-emerald?style=for-the-badge)](SECURITY.md)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=for-the-badge)](LICENSE)

**Repository:** `stratum-org`  
**Component:** `organization-island`  
**Revision:** 3.0.0  
**Status:** Production  

---

## 1. Overview

`stratum-org` is the **Tier 2 Organization Island** for `multi-org` and `multi-org-dedicated` deployments in the Stratum Platform. Each client or tenant organization instantiates an isolated island governed by **explicit, additive Docker Compose profiles** (no unprofiled services; legacy `all` removed):

1. **Sovereign Ingress Anteroom (`org_ingress`):** Provisions `stratum_${TENANT_ORG}_ingress` (`internal: true`, IPv6 disabled, dedicated `/28` CIDR). In `multi-org`, each organization's `cloudflared` connects directly to `nginx-org-boundary` across `org_ingress`—eliminating any shared Nginx Proxy Manager (NPM) blast radius across tenants.
2. **Sovereign Workload Network (`org_internal`):** Provisions `stratum_${TENANT_ORG}_internal` (`internal: true`, IPv6 disabled) where the tenant's applications and sovereign cache reside.
3. **Unidirectional Boundary Router (`nginx-org-boundary`):** Accepts HTTP `:80` **strictly** from `${TENANT_INGRESS_SUBNET}` (`allow ${TENANT_INGRESS_SUBNET}; deny all;`), returning `403 Forbidden` to probes from `stratum_dmz` or `org_internal`, while forwarding L4 TCP database streams (`:5432`, `:27017`) only from `org_internal` across `stratum_dmz` toward `stratum-database-core`.
4. **Sovereign Valkey 8.1 ACL Broker (`valkey`):** Replaces Redis with `valkey/valkey:8.1-alpine` (**BSD-3-Clause**, ADR-0005), running as non-root `valkey` (`999:1000`) under `read_only: true` with `/tmp/users.acl` (`0600`) disabling high-risk administrative commands.

| Service | Explicit Profile(s) | Role | Pinned Image | Networks & Protocol |
|---|---|---|---|---|
| `nginx-org-boundary` | `multi-org` | Boundary Router (L7 Ingress + L4 DB Egress) | `nginx:1.28-alpine` | `org_ingress`, `org_internal`, `stratum_dmz` (L4 egress only) |
| `valkey` | `cache` | Sovereign In-Memory Cache, Locks & Queues | `valkey/valkey:8.1-alpine` | `org_internal` (`:6379`, aliases `valkey`, `cache`, `valkey-bus`, `redis`) |
| `cloudflared` | `tunnel` | Sovereign Cloudflare Zero Trust Tunnel | `cloudflare/cloudflared:2026.2.0` | `stratum_egress` (NAT `enable_icc=false`), `org_ingress` (outbound `7844`) |
| `postgres` | `relational`, `dedicated-db` | Dedicated PostgreSQL (`scram-sha-256`) | `postgres:16-alpine` | `org_internal` (`:5432`, aliases `postgres`, `db-relational`) |
| `mongodb` | `document`, `dedicated-db` | Dedicated MongoDB ReplicaSet `rs0` *(SSPL v1)* | `mongo:8.0` | `org_internal` (`:27017`, aliases `mongodb`, `db-document`) |

---

## 2. Purpose and Scope

**In scope.**
- Linux kernel network namespace isolation via `stratum_${TENANT_ORG}_ingress` (`internal: true`) and `stratum_${TENANT_ORG}_internal` (`internal: true`), with IPv6 disabled (`enable_ipv6: false`).
- Strict HTTP ingress barrier (`allow ${TENANT_INGRESS_SUBNET}; deny all;`) via `nginx/nginx.conf.template` rendered to `/tmp/nginx.conf` via `envsubst`.
- Split-horizon L4 database egress forwarding (`stratum-database-nginx:5432` / `:27017` → `stratum-database-core` over `stratum_dmz`).
- Sovereign Valkey 8.1 (`--aclfile`) cache/broker and optional dedicated PostgreSQL 16 (`scram-sha-256`) / MongoDB 8.0 (`rs0`) engines.
- **Zero Public Ports:** Zero ports published to `0.0.0.0`, `::`, or physical host interfaces.

**Out of scope.**
- Shared `stratum_egress` / `stratum_dmz` / `stratum_database_internal` provisioning and `DOCKER-USER` kernel firewall management (responsibility of `stratum-core`).
- Mono-organization (`unique-org`) NPM + `stratum-apps-gatekeeper` stack (lives in `stratum-core/gateway`).
- Hosting business application logic or runtime code (responsibility of Tier 3 consumer workloads).

---

## 3. Architecture

### 3.1 Multi-Org Topological Confinement (Linux Namespaces + `DOCKER-USER`)

```mermaid
flowchart TB
    CF_EDGE["Cloudflare Edge (Per-Org Account, 7844 TCP/UDP)"]

    subgraph HostKernel ["Linux Host Kernel: Network Namespaces + DOCKER-USER Firewall"]
        EGRESS(("stratum_egress<br/>bridge NAT, enable_icc=false"))
        DMZ_NET(("stratum_dmz<br/>internal: true, 172.16.0.0/24"))
        DBProxy["stratum-database-nginx<br/>(DMZ alias: stratum-database-core)"]
        DBCore[("stratum_database_internal<br/>Postgres 16 + MongoDB 8.0")]

        subgraph OrgIsland ["Tier 2: stratum-org (${TENANT_ORG})"]
            CF["stratum-tunnel-${TENANT_ORG}<br/>(cloudflared, profile: tunnel)"]
            ING_NET(("stratum_${TENANT_ORG}_ingress<br/>internal: true, /28"))
            OrgNginx["stratum-org-${TENANT_ORG}-nginx<br/>(profile: multi-org)"]
            ORG_NET(("stratum_${TENANT_ORG}_internal<br/>internal: true"))
            Valkey[("Valkey 8.1 ACL<br/>(profile: cache)")]
            DedDB[("Optional Dedicated DBs<br/>Postgres / MongoDB")]
        end

        subgraph Workloads ["Tier 3: Consumer Workloads"]
            App1["Web / API Workload<br/>(multi-org or -dedicated)"]
        end
    end

    CF_EDGE <-->|"7844/udp+tcp"| EGRESS <--> CF
    CF -->|"HTTP :80 (allow TENANT_INGRESS_SUBNET)"| ING_NET --> OrgNginx
    OrgNginx -->|"HTTP/WS"| ORG_NET
    ORG_NET --> Valkey
    ORG_NET --> DedDB
    ORG_NET --> App1
    App1 -->|":5432 / :27017 (stratum-database-nginx)"| OrgNginx
    OrgNginx -.->|"L4 Egress (stream deny DMZ/ingress)"| DMZ_NET --> DBProxy --> DBCore
```

---

## 4. Prerequisites & Valkey Migration Notice

### 4.1 Upstream Tier 1 Contracts (`stratum-core`)
`stratum-org` depends upward on **[stratum-core](https://github.com/sandra-puerto/stratum-core)** providing:
- `stratum_egress` (`enable_icc=false`, `DOCKER-USER` kernel firewall applied by `stratum-core/scripts/init-core-networks.sh` and `stratum-firewall.sh`).
- `stratum_dmz` (`internal: true`, `172.16.0.0/24`).
- `stratum-database-core` (`:5432`, `:27017`) on `stratum_dmz` (unless using `dedicated-db` / `multi-org-dedicated`).

### 4.2 Mandatory Queue Drain Notice When Migrating from Redis to Valkey
> [!WARNING]
> **Drain All Active Queues Before Migrating from Legacy Redis to Valkey 8.1:**  
> Stratum configures the in-memory broker as volatile (`--save "" --appendonly no`, per ADR-0003 / ADR-0005). When upgrading an existing organization island from a legacy Redis container to `valkey` (`valkey/valkey:8.1-alpine`), **drain all pending asynchronous queues (Laravel Queue, Celery, background workers) and gracefully close active sessions before stopping Redis and starting Valkey**.

### 4.3 Nominative Trademark Note (Redis®)
The network alias `redis` on the `valkey` service and any client environment variables such as `REDIS_CLIENT`, `REDISCLI_AUTH`, or `SPRING_DATA_REDIS_*` are retained **strictly in a nominative, descriptive sense** to preserve **RESP2/RESP3 wire-protocol compatibility** for downstream framework drivers connecting to Valkey.

### 4.4 System Requirements

| Item | Requirement | Notes |
|---|---|---|
| **Docker Engine** | 24.0 or later | Linux kernel with network namespaces and `DOCKER-USER` netfilter |
| **Docker Compose** | v2.20 or later | Compose V2 plugin (`docker compose`) |
| **Host Public Ports** | None (`0.0.0.0` / `::` prohibited) | **Zero Public Ports** standard (ADR-0007) |

---

## 5. Configuration & Deployment

### 5.1 Key Environment Variables (`.env.example`)

| Variable | Required | Default | Description |
|---|---|---|---|
| `TENANT_ORG` | **Yes** | `tenant` | Lowercase alphanumeric org slug (`[a-z0-9]`, no spaces or hyphens) |
| `COMPOSE_PROFILES` | **Yes** | `multi-org,cache` | Explicit additive profiles: `multi-org`, `cache`, `tunnel`, `relational`, `document`, `dedicated-db` |
| `TENANT_INGRESS_SUBNET` | Yes | `172.31.10.0/28` | Non-overlapping `/28` CIDR for `stratum_${TENANT_ORG}_ingress` |
| `STRATUM_DMZ_SUBNET` | Yes | `172.16.0.0/24` | Shared DMZ CIDR blocked from inbound HTTP/stream on the router |
| `VALKEY_PASSWORD` | If `cache` | *(Change me)* | Password written to `/tmp/users.acl` (`0600`) for Valkey 8.1 |
| `VALKEY_MAXMEMORY` | No | `256mb` | Hard RAM ceiling for Valkey |
| `VALKEY_MAXMEMORY_POLICY` | No | `allkeys-lru` | Eviction policy for Valkey |
| `CF_TUNNEL_TOKEN` | If `tunnel` | *(Change me)* | Cloudflare Zero Trust token passed via `TUNNEL_TOKEN` env var |
| `POSTGRES_PASSWORD` | If `relational`/`dedicated-db` | *(Change me)* | Dedicated PostgreSQL 16 password (`scram-sha-256`) |
| `MONGO_ROOT_USERNAME` / `MONGO_ROOT_PASSWORD` | If `document`/`dedicated-db` | `stratum_admin` | Dedicated MongoDB 8.0 credentials *(review SSPL v1)* |

### 5.2 Deployment Procedure

1. Copy and harden `.env`:
   ```bash
   cp .env.example .env && chmod 600 .env
   ```
2. Set a unique `TENANT_ORG` (e.g., `acme`), non-overlapping `TENANT_INGRESS_SUBNET`, and cryptographic secrets in `.env`.
3. Validate and start the island with explicit profiles:
   ```bash
   docker compose config --quiet
   docker compose --profile multi-org --profile cache --profile tunnel up -d
   ```
   *(Or rely on `COMPOSE_PROFILES=multi-org,cache,tunnel` in `.env` and run `docker compose up -d`.)*

---

## 6. Operations & Health Verification

```bash
# Inspect health of boundary router and Valkey
docker inspect --format '{{.Name}}: {{.State.Health.Status}}' stratum-org-${TENANT_ORG}-nginx stratum-org-${TENANT_ORG}-valkey

# Verify local Nginx healthz probe (blocked from DMZ/org_internal with 403)
docker compose exec nginx-org-boundary curl -fsS http://127.0.0.1:80/healthz

# Test and hot-reload Nginx after adding routes in nginx/conf.d/*.conf
docker compose exec nginx-org-boundary nginx -t -c /tmp/nginx.conf && \
docker compose exec nginx-org-boundary nginx -s reload

# Verify Valkey ACLs (PING succeeds; CONFIG is denied with NOPERM)
docker compose exec valkey sh -c 'REDISCLI_AUTH="$VALKEY_PASSWORD" valkey-cli ping'
```

Declarative workload routes in `nginx/conf.d/*.conf` are also managed via `stratum-cli` (`stratum route list <tenant>`, `stratum route add <tenant> ...`, `stratum route remove <tenant> ...`).

---

## 7. Security Hardening & Shared Responsibility

### 7.1 Hardening Controls Implemented
1. **Linux Network Namespace Isolation (`internal: true`):** Both `stratum_${TENANT_ORG}_ingress` and `stratum_${TENANT_ORG}_internal` enforce `internal: true` and `enable_ipv6: false`. Only `cloudflared` attaches to `stratum_egress` (`enable_icc=false`, `DOCKER-USER` firewall).
2. **Unidirectional HTTP Ingress Barrier (`CON-01`):** `nginx/nginx.conf.template` enforces `allow ${TENANT_INGRESS_SUBNET}; deny all;` in both `http {}` and the default server (using `try_files` precontent phase ordering so `access` phase runs before `404`/`200` responses). `/healthz` allows `127.0.0.1` only.
3. **Stream L4 Protection:** `stream {}` denies `${STRATUM_DMZ_SUBNET}` and `${TENANT_INGRESS_SUBNET}` via `ngx_stream_access_module`.
4. **Valkey 8.1 ACL Hardening:** Executes as `999:1000` (`valkey`) with `read_only: true`, `cap_drop: [ALL]`, `/tmp/users.acl` (`0600`), disabling `ACL`, `CONFIG`, `MODULE`, `DEBUG`, `SHUTDOWN`, `SAVE`, `BGSAVE`, `BGREWRITEAOF`, `REPLICAOF`, and `SLAVEOF`, without exposing secrets in process arguments.
5. **Boundary Router Privileges:** `read_only: true`, `no-new-privileges:true`, `cap_drop: [ALL]` retaining solely `CHOWN`, `DAC_OVERRIDE`, `NET_BIND_SERVICE`, `SETGID`, and `SETUID` required to bind `:80` and drop workers to `nginx`.
6. **Zero Public Ports:** Zero `ports:` directives published on `0.0.0.0`, `::`, or host interfaces.

### 7.2 Shared Responsibility & Residual Risks
- **Intra-Organization Lateral Risk:** Within standard `multi-org` deployments, all workloads of the same organization share the internal bridge `stratum_${TENANT_ORG}_internal`. Stratum provides inter-organization isolation via Linux network namespaces, kernel `DOCKER-USER` egress rules, and container hardening; **the deploying operator assumes shared responsibility for lateral risk between applications inside the same organization's internal network** (especially custom or third-party workloads).
- **Mitigation for High-Risk Workloads:** Deploy sensitive applications (such as Overleaf or Nextcloud) with **`multi-org-dedicated`** so each workload's databases and caches stay confined inside a private `<app>_internal` (`internal: true`) network, and enforce per-service least-privilege database credentials (`<org>_<service>`).

---

## 8. Troubleshooting

| Symptom | Probable Cause | Resolution |
|---|---|---|
| `network stratum_dmz` or `stratum_egress` not found | `stratum-core` bootstrap or `dmz/` not running | Run `stratum-core/scripts/init-core-networks.sh` and `stratum-core/dmz/` first |
| `Pool overlaps with other one on this address space` | `TENANT_INGRESS_SUBNET` collides with another org | Assign a free `/28` CIDR in `.env` (e.g., `172.31.10.16/28`) |
| `403 Forbidden` when probing router from `stratum_dmz` or `org_internal` | Expected security barrier (`CON-01`) | Traffic must enter via `cloudflared` in `stratum_${TENANT_ORG}_ingress` |
| Nginx fails on startup | Syntax error in `nginx/nginx.conf.template` or `nginx/conf.d/*.conf` | Validate template: `docker run --rm -e TENANT_INGRESS_SUBNET=172.31.10.0/28 -e STRATUM_DMZ_SUBNET=172.16.0.0/24 -v "$PWD/nginx/nginx.conf.template:/etc/nginx/nginx.conf.template:ro" -v "$PWD/nginx/conf.d:/etc/nginx/conf.d:ro" nginx:1.28-alpine /bin/sh -c 'envsubst "\$TENANT_INGRESS_SUBNET \$STRATUM_DMZ_SUBNET" < /etc/nginx/nginx.conf.template > /tmp/nginx.conf && nginx -t -c /tmp/nginx.conf'` |

---

## 9. Author & Ownership

**Stratum Organization Island Tier** was designed, architected, and documented by **Sandra Gabriela Puerto Torres (SGPT)** and is the intellectual property of the author and all her associated brands (including **Isora Cloud Group**).

* **Architecture & Systems Design:** Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group
* **AI Engineering & Implementation:**
  * **Google Antigravity AI:** Lead agentic pair programming, Valkey 8.1 ACL migration, `org_ingress` isolation & CI hardening.
  * **DeepSeek:** Initial v1 foundational synthesis.
* **Approach:** *Systems must be financially viable, structurally isolated, and resilient to operational turbulence without requiring oversized cloud budgets.*
* **Websites:** [https://stratum.isora.com.co](https://stratum.isora.com.co) · [https://sandrapuerto.com](https://sandrapuerto.com)
* **General Inquiries:** [contact@isora.com.co](mailto:contact@isora.com.co)
* **Security Operations:** [security@isora.com.co](mailto:security@isora.com.co)
* **Legal & IP:** [legal@isora.com.co](mailto:legal@isora.com.co)

---

## 10. Document Control

| Field | Value |
|---|---|
| Repository | `stratum-org` |
| Component | `organization-island` |
| Titular / Architect | Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group |
| Revision | 3.0.0 |
| Status | Production |
| Classification | Public Architecture Specification |
| License | Apache-2.0 |

---

## 11. Legal Disclaimer & Trademarks Notice

> **IMPORTANT LEGAL NOTICE / AVISO LEGAL:**  
> **No Guarantee of Outcome (Obligación de medio, no de resultado):**  
> `stratum-org` provides architectural blueprints and reference configurations to isolate tenant workloads using Linux kernel network namespaces and container hardening. It is provided on an **"AS IS"** basis, without warranties of any kind, whether express, implied, statutory, or otherwise, including but not limited to the implied warranties of merchantability, fitness for a particular purpose, title, security, or non-infringement.
>
> Architectural isolation reduces operational lateral movement risks, but does **NOT** guarantee absolute immunity against container escape, kernel vulnerabilities, or human error in network configuration. Operators remain solely responsible for validating their own firewall configurations, container capabilities, and access controls. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for upstream container licenses (including MongoDB SSPL v1).

### Trademarks & Nominative Fair Use

All product names, trademarks, registered trademarks, service marks, and company names mentioned in this repository (including **Nginx®**, **Docker®**, **Valkey™**, **Redis®** [strictly nominative RESP wire-protocol compatibility], **PostgreSQL®**, **MongoDB®**, and **Cloudflare®**) are the property of their respective holders. Their use is nominative and descriptive only, and does not imply affiliation or endorsement.
