# Stratum-Org — Organization Island Infrastructure

> **«Aislamiento por diseño, no por disciplina»** — *(“Isolation by design, not by discipline”)*  
>  
> Marco de infraestructura como código que delimita a cada organización en una red interna dedicada, con su propio enrutamiento de capa 7 dentro del ecosistema **Stratum Sovereign Multi-Tenant Architecture**.  
> *Stratum es una arquitectura de referencia y un conjunto de herramientas para operar múltiples organizaciones (inquilinos) sobre una misma infraestructura, con aislamiento de red por organización y un plano de control administrativo en línea de comandos. Está diseñada para reducir la dependencia de la disciplina operativa en el aislamiento entre inquilinos, y no constituye garantía de resultado.*
>
> 📖 **[Manual de Operación y Despliegue Paso a Paso](docs/MANUAL_DE_USO.md)**

[![Architecture](https://img.shields.io/badge/Architecture-Stratum%20Org%20v1.1-4f46e5?style=for-the-badge&logo=docker&logoColor=white)](#1-overview)
[![Author](https://img.shields.io/badge/Author-Sandra%20Puerto%20%7C%20Isora-f59e0b?style=for-the-badge&logo=linkedin&logoColor=white)](https://stratum.isora.com.co)
[![Boundary](https://img.shields.io/badge/Boundary-Layer%207%20Nginx%20Client-0284c7?style=for-the-badge&logo=nginx&logoColor=white)](nginx/nginx.conf)
[![Security](https://img.shields.io/badge/Security-Dual--Homed%20%7C%20No--Host--Ports-emerald?style=for-the-badge)](SECURITY.md)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=for-the-badge)](LICENSE)

**Repository:** `stratum-org`  
**Component:** `organization-island`  
**Revision:** 1.1.0  
**Status:** Production  

---

## 1. Overview

`stratum-org` is the **Organization Island Tier** of the Stratum Platform. It acts as the sovereign administrative boundary and isolation anchor for a single client or tenant organization.

In the Stratum Architectural Pattern, **Workloads (like web applications, APIs, microservices) never attach directly to the shared platform DMZ (`stratum_dmz`)**. Doing so would create a flat network where compromised applications could probe or attack neighbor workloads. Instead, each organization instantiates this island to:

1. **Provision and Own the Organization Network:** Declaratively establishes `stratum_${TENANT_ORG}_internal`, an isolated bridge network where all workloads of that tenant reside.
2. **Deploy the Organization Boundary Client:** A dual-homed Layer 7 Nginx reverse proxy that safely terminates ingress from `stratum_dmz` and dispatches requests to the organization's internal workloads.

| Service | Lifecycle | Role | Image | Wire Protocol / Port |
|---|---|---|---|---|
| `cloudflared` | Daemon (Optional) | Sovereign Tenant Cloudflare Tunnel | `cloudflare/cloudflared:latest` | Outbound QUIC/WebSocket (Delivers to NPM) |
| `nginx-org-boundary` | Daemon | Organization Boundary Client (L7 Ingress Proxy) | `nginx:latest` | HTTP :80 (Bridging DMZ and Org Internal) |

---

## 2. Purpose and Scope

**In scope.**

- Declarative creation and lifecycle management of the tenant network `stratum_${TENANT_ORG}_internal`.
- Dual-homed network isolation: bridging `stratum_dmz` and `stratum_${TENANT_ORG}_internal` without exposing internal topology.
- Layer 7 HTTP and WebSocket ingress routing with dynamic Docker DNS resolution (`127.0.0.11`).
- Eliminating host port collisions across multiple client organizations.
- Complete tenant agnosticism: all resource names parameterized via `${TENANT_ORG}`.

**Out of scope.**

- Public Internet ingress and TLS certificate acquisition (responsibility of `stratum-core/gateway`).
- Hosting business application logic or code (responsibility of consumer workloads).
- Central database provisioning (responsibility of `stratum-core/database`).
- Exposing ports to physical host interfaces (`0.0.0.0` or `127.0.0.1`).

---

## 3. Architecture

### 3.1 Three-Tier Stratum Topological Confinement

```mermaid
graph TB
    subgraph Edge ["🌐 Zero-Trust Edge"]
        User["👥 Users (tenant.example.com)"] --> Tunnel["Cloudflare Tunnel"]
    end

    subgraph PlatformCore ["🖥️ Tier 1: Platform Core (stratum-core)"]
        Tunnel --> NPM["Nginx Proxy Manager (gateway/)"]
        NPM --> DMZ_Net(("stratum_dmz<br/>(Shared Platform DMZ)"))
        DBProxy["stratum-database-nginx (database/)"]
    end

    subgraph OrgIsland ["🏢 Tier 2: Organization Island (stratum-org)"]
        DMZ_Net --> OrgNginx["stratum-org-${TENANT_ORG}-nginx<br/>(Dual Gatekeeper: L7 Ingress + L4 Egress)"]
        OrgNginx --> OrgNet(("stratum_${TENANT_ORG}_internal<br/>(Private Sovereign Network)"))
        OrgNginx -.->|Layer 4 Egress Forwarder| DBProxy
    end

    subgraph Workloads ["📦 Tier 3: Consumer Workloads"]
        OrgNet --> App1["stratum-app-${TENANT_ORG}-overleaf<br/>(LaTeX Studio)"]
        OrgNet --> App2["stratum-app-${TENANT_ORG}-api<br/>(Backend Services)"]
        App1 -->|Split-Horizon TCP :27017| OrgNginx
        App2 -->|Split-Horizon TCP :5432| OrgNginx
    end

    classDef edge fill:#0284c7,stroke:#0369a1,stroke-width:2px,color:#fff;
    classDef core fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#fff;
    classDef org fill:#0f172a,stroke:#10b981,stroke-width:2px,color:#fff;
    classDef apps fill:#1e293b,stroke:#ec4899,stroke-width:2px,color:#fff;

    class User,Tunnel edge;
    class NPM,DMZ_Net,DBProxy core;
    class OrgNginx,OrgNet org;
    class App1,App2 apps;
```

---

## 4. Prerequisites

Before deploying the Organization Island boundary proxy, the following platform dependencies and system requirements must be satisfied:

### 4.1 Strict Upward-Only Upstream Dependencies (Tier 2 Contracts)

`stratum-org` operates strictly under the **Upward-Only Architectural Dependency Model**:
- **Upstream Anchor (Tier 1):** Depends exclusively UPWARD on **[Stratum-Core](https://github.com/sandra-puerto/stratum-core)**. Must be deployed and operational, providing:
  - The shared platform DMZ network (`stratum_dmz`) to which this island attaches.
  - The ingress tunnel transport network (`stratum_gateway_internal`) delivering traffic from Cloudflare Tunnels to NPM with zero core restarts.
  - The centralized Layer 4 database proxy (`stratum-database-core` on `stratum_dmz` for ports 5432 and 27017).
- **Zero Downward Coupling:** `stratum-org` declares **zero downward dependencies** on concrete consumer workloads. It does not require or hardcode specific applications (such as Overleaf or Laravel). Workloads attach upward into the boundary interfaces provided by this island (`stratum_${TENANT_ORG}_internal` and `nginx/conf.d/*.conf`).

### 4.2 System Requirements

| Item | Requirement | Notes |
|---|---|---|
| **Docker Engine** | 24.0 or later | Must support Compose V2 specification |
| **Docker Compose** | v2.20 or later | Compose plugin (`docker compose`) |
| **Operating System** | Linux (x86_64 or arm64) | Production host running Docker daemon |
| **Host Ports** | None (`0.0.0.0` or `127.0.0.1`) | Pure zero-trust internal networking |

---

## 5. Configuration

### 5.1 Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `TENANT_ORG` | **Yes** | `tenant-slug` | Unique alphanumeric identifier for the organization (e.g., `acme`, `icg`, `sgpt`) |
| `CF_TUNNEL_TOKEN` | No | *(Empty)* | Cloudflare Zero Trust tunnel token for sovereign organization ingress |
| `COMPOSE_PROFILES` | No | *(Empty)* | Set to `tunnel` to automatically run cloudflared when token is provided |
| `TENANT_NETWORK` | No | `stratum_${TENANT_ORG}_internal` | Internal bridge network name owned by this island |
| `STRATUM_DMZ_NETWORK` | No | `stratum_dmz` | Shared DMZ network provisioned by `stratum-core/dmz` |
| `NGINX_IMAGE` | No | `nginx:latest` | Official Nginx image for the boundary proxy |
| `TZ` | No | `America/Bogota` | System timezone for logs |

### 5.2 Deployment Procedure

1. Copy the configuration template:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` with the tenant's unique slug:
   ```bash
   TENANT_ORG=acme
   ```

3. Launch the organization boundary:
   ```bash
   docker compose up -d
   ```

4. Verify network creation:
   ```bash
   docker network ls | grep stratum_acme_internal
   ```

---

## 6. Deployment Runbook

### 6.1 Order of Operations

1. `stratum-core/dmz/` — creates `stratum_dmz`.
2. `stratum-core/gateway/` — deploys Cloudflare Tunnel & NPM.
3. `stratum-core/database/` — deploys persistence engines & L4 proxy.
4. **`stratum-org/` (this component)** — provisions `stratum_${TENANT_ORG}_internal` and boots the boundary proxy.
5. **Workloads (`Workload`, etc.)** — boots and binds to `stratum_${TENANT_ORG}_internal`.

---

## 7. Operations & Administration

### 7.1 Health Verification

```bash
docker inspect --format '{{.Name}}: {{.State.Health.Status}}' stratum-org-${TENANT_ORG:-tenant}-nginx
```

Verify internal HTTP liveness probe:
```bash
docker exec stratum-org-${TENANT_ORG:-tenant}-nginx wget -qO- http://127.0.0.1:80/healthz
```

### 7.2 Declarative Workload Route Management (`stratum route`)

Because tenant organizations operate unpredictable and evolving application stacks (e.g., Overleaf, Laravel, internal APIs, portals), `stratum-org` utilizes a modular routing architecture based on `nginx/conf.d/*.conf`.

Workload routes are managed safely and declaratively via the centralized platform control plane (**`stratum-cli`**):

```bash
# List all active routes for this organization
stratum route list <tenant_slug>

# Add a workload route (writes nginx/conf.d/<service>.conf and triggers zero-downtime reload)
stratum route add <tenant_slug> overleaf --domain latex.example.com

# Remove a route
stratum route remove <tenant_slug> overleaf
```

*(Alternatively, route files can be created or committed manually in `nginx/conf.d/<service>.conf` and reloaded via `docker exec stratum-org-${TENANT_ORG}-nginx nginx -s reload`).*

---

## 8. Security Hardening Controls

1. **Dual-Homed Network Confinement:** The boundary proxy is the only container with access to both `stratum_dmz` and `stratum_${TENANT_ORG}_internal`. Workloads are strictly invisible from the DMZ.
2. **`read_only: true` Root Filesystem:** Container root filesystem is mounted read-only.
3. **Volatile Memory Mounts (`tmpfs`):** Volatile runtime state is confined to `/tmp` (32m), `/var/run` (16m), and `/var/cache/nginx` (64m).
4. **Least-Privilege POSIX Capabilities:** Drops all capabilities (`cap_drop: [ALL]`) and retains only `CHOWN`, `NET_BIND_SERVICE`, `SETGID`, and `SETUID`.
5. **Zero Host Exposure:** Publishes 0 ports to physical host interfaces.

---

## 9. Design Rationale

1. **Why One Boundary Client Per Organization:**  
   Placing one proxy per application introduces unnecessary container overhead and duplicates Nginx processes. Placing a single monolithic proxy for all tenants breaks tenant isolation. A single boundary client per organization is designed to enforce strict sovereign ingress boundaries per tenant.
2. **Why Consumer Workloads Do Not Join the DMZ:**  
   The DMZ is an untrusted zone where ingress proxies live. If workloads were placed in the DMZ, any compromised container could scan neighbor applications on the same bridge. Confinining workloads to `stratum_${TENANT_ORG}_internal` enforces *isolation by design*.

---

## 10. Troubleshooting

| Symptom | Probable Cause | Resolution |
|---|---|---|
| `network stratum_dmz declared as external, but could not be found` | `stratum-core/dmz` is not running | Deploy `stratum-core/dmz` first |
| Boundary proxy returns `502 Bad Gateway` on workload requests | Workload container not started or wrong hostname | Ensure workload is attached to `stratum_${TENANT_ORG}_internal` and running |
| Nginx fails on startup | Syntax error in `nginx/nginx.conf` | Test configuration: `docker run --rm -v $(pwd)/nginx/nginx.conf:/etc/nginx/nginx.conf:ro nginx:latest nginx -t` |

---

## 11. Author & Ownership

**Stratum Organization Island Tier** was designed, architected, and documented by **Sandra Gabriela Puerto Torres** and is the intellectual property of the author and all her associated brands (including **Isora Cloud Group**).

* **Architecture & Systems Design:** Sandra Gabriela Puerto Torres / Isora Cloud Group
* **Engineering & Synthesis:** AI-Augmented Engineering (Google Gemini, DeepSeek, Claude)
* **Approach:** *Systems must be financially viable, structurally isolated, and resilient to operational turbulence without requiring oversized cloud budgets.*
* **Websites:** [https://stratum.isora.com.co](https://stratum.isora.com.co) · [https://sandrapuerto.com](https://sandrapuerto.com)
* **General Inquiries:** [contact@isora.com.co](mailto:contact@isora.com.co)
* **Security Operations:** [security@isora.com.co](mailto:security@isora.com.co)
* **Legal & IP:** [legal@isora.com.co](mailto:legal@isora.com.co)

---

## 12. Document Control

| Field | Value |
|---|---|
| Repository | `stratum-org` |
| Component | `organization-island` |
| Titular / Architect | Sandra Gabriela Puerto Torres / Isora Cloud Group |
| Revision | 1.1.0 |
| Status | Production |
| Classification | Public Architecture Specification |
| License | Apache-2.0 |

---

## 13. Legal Disclaimer & Trademarks Notice

> **IMPORTANT LEGAL NOTICE / AVISO LEGAL:**  
> **No Guarantee of Outcome (Obligación de medio, no de resultado):**  
> `stratum-org` provides architectural blueprints and reference configurations to isolate tenant workloads within dedicated network bridges. It is provided on an **"AS IS"** basis, without warranties of any kind, whether express, implied, statutory, or otherwise, including but not limited to the implied warranties of merchantability, fitness for a particular purpose, title, security, or non-infringement.
>
> Architectural isolation reduces operational lateral movement risks, but does **NOT** guarantee absolute immunity against container escape, kernel vulnerabilities, or human error in network configuration. Operators remain solely responsible for validating their own firewall configurations, container capabilities, and access controls.

### Trademarks & Nominative Fair Use

All product names, trademarks, registered trademarks, service marks, and company names mentioned in this repository (including **Nginx®**, **Docker®**, and **Cloudflare®**) are the property of their respective holders. Their use is nominative and descriptive only, and does not imply affiliation or endorsement.
