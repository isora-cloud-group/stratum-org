# Manual de Operación y Despliegue Paso a Paso — Stratum-Org
### Stratum Sovereign Multi-Tenant Architecture — Isolation-by-Design Tooling Suite

> **«Aislamiento por diseño, no por disciplina»**  
> *(“Isolation by design, not by discipline”)*
>
> *Stratum es una arquitectura de referencia y un conjunto de herramientas para operar una o múltiples organizaciones sobre una misma infraestructura con namespaces de red del kernel Linux y firewall `DOCKER-USER`. No constituye garantía de resultado.*

**Componente:** Isla Organizacional Universal (Tier 2)  
**Versión:** 3.1.0  
**Licencia:** Apache License, Version 2.0 (Apache-2.0)  
**Titularidad:** Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group  
**Avisos de Terceros:** [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md)  
**Contacto:** `contact@isora.com.co` | [https://stratum.isora.com.co](https://stratum.isora.com.co)

---

## 📋 Tabla de Contenidos
1. [Introducción y Topología Universal (`stratum-org`)](#1-introducción-y-topología-universal-stratum-org)
2. [Requisitos Previos del Host Linux](#2-requisitos-previos-del-host-linux)
3. [Estructura del Directorio](#3-estructura-del-directorio)
4. [Paso 1: Despliegue del Túnel Soberano (`tunnel/`)](#4-paso-1-despliegue-del-túnel-soberano-tunnel)
5. [Paso 2: Despliegue del Enrutador y Valkey ACL](#5-paso-2-despliegue-del-enrutador-y-valkey-acl)
6. [Paso 3: Adición de Rutas L7 y Usuarios Valkey ACL](#6-paso-3-adición-de-rutas-l7-y-usuarios-valkey-acl)
7. [Paso 4: Conexión L4 hacia Persistencia Central](#7-paso-4-conexión-l4-hacia-persistencia-central)
8. [Verificación, Responsabilidad Compartida y Troubleshooting](#8-verificación-responsabilidad-compartida-y-troubleshooting)

---

## 1. Introducción y Topología Universal (`stratum-org`)

A partir de **v3.1.0**, `stratum-org` es la unidad organizacional universal tanto para despliegues con **una sola organización** como con **múltiples organizaciones**. Cada organización ejecuta:

1. **`tunnel/` (`stratum-tunnel-<org>`):** Contenedor `cloudflared` (`UID 65532`, métricas deshabilitadas) unido únicamente a `stratum_tunnel` (`10.201.0.64/26`) y a su bahía privada `stratum_<org>_ingress` (`/28`, `internal: true`, `stratum.role=bay`), a la cual se conecta el NPM central (`stratum-core/gateway/`).
2. **`nginx-org-boundary`:** Enrutador dual unido únicamente a `stratum_dmz` y `stratum_<org>_internal` (`/28`, `internal: true`). Autodetecta `ROUTER_DMZ_IP` y `ROUTER_ORG_IP` al iniciar, vincula HTTP `:80` solo a `${ROUTER_DMZ_IP}` (`allow ${NPM_DMZ_IP}; deny all;`) y reenvía tráfico L4 (`:5432`/`:27017`) solo desde `${ROUTER_ORG_IP}` hacia `stratum-database-core`.
3. **`valkey`:** Broker en memoria **Valkey 8.1** (`BSD-3-Clause`) con archivo persistente `/data/users.acl` (`user default off`, `user healthcheck -@all +ping` y usuarios `<org>_<app>` restringidos por prefijo).

*(Nota: Las bases de datos PostgreSQL/MongoDB fueron retiradas de `stratum-org` en v3.1.0; utilice `stratum-core/database/` para cargas `delegated` o las bases propias de cada carga en `--profile isolated`.)*

---

## 2. Requisitos Previos del Host Linux

Verifique antes de iniciar una organización que Tier 1 (`stratum-core`) está operativo y `/etc/docker/daemon.json` tiene configurado el pool `10.200.0.0/16` (`/28`):

```bash
docker network inspect stratum_tunnel stratum_dmz >/dev/null && echo "OK Redes base listas"
```

---

## 3. Estructura del Directorio

```
org-acme/
├── docker-compose.yml        # Enrutador nginx-org-boundary + Valkey 8.1 ACL
├── .env / .env.example       # TENANT_ORG, NPM_DMZ_IP, VALKEY_HEALTHCHECK_PASSWORD
├── nginx/
│   ├── nginx.conf.template   # Plantilla con ROUTER_DMZ_IP y ROUTER_ORG_IP
│   └── conf.d/*.conf         # Vhosts L7 (deben incluir /tmp/stratum_http_listen.conf)
└── tunnel/
    ├── docker-compose.yml    # cloudflared + bahía stratum_<org>_ingress
    └── .env / .env.example   # TENANT_ORG, CF_TUNNEL_TOKEN
```

---

## 4. Paso 1: Despliegue del Túnel Soberano (`tunnel/`)

```bash
cd tunnel/
cp .env.example .env && chmod 600 .env
# Edite TENANT_ORG=acme y CF_TUNNEL_TOKEN=<token>
docker compose up -d
cd ..
```

Para que Central NPM conserve esta bahía ante recreaciones, use `stratum org create acme` o conecte manualmente y regenere `gateway/docker-compose.bays.yml` (o ejecute `stratum doctor --reconcile`).

---

## 5. Paso 2: Despliegue del Enrutador y Valkey ACL

```bash
cp .env.example .env && chmod 600 .env
# Edite TENANT_ORG=acme y genere un VALKEY_HEALTHCHECK_PASSWORD seguro:
VALKEY_HC=$(openssl rand -base64 24 | tr -dc 'a-zA-Z0-9' | head -c 24)
sed -i "s|^VALKEY_HEALTHCHECK_PASSWORD=.*|VALKEY_HEALTHCHECK_PASSWORD=$VALKEY_HC|" .env

docker compose up -d
```

---

## 6. Paso 3: Adición de Rutas L7 y Usuarios Valkey ACL

* **Con `stratum-cli` (recomendado):**
  ```bash
  stratum route add acme web --domain app.acme.com --target app-laravel:80
  stratum db create acme laravel -e valkey
  ```
* **Manual en `nginx/conf.d/app.conf`:** Incluya siempre `/tmp/stratum_http_listen.conf` para mantener el enlace exclusivo en `ROUTER_DMZ_IP`:
  ```nginx
  server {
      include /tmp/stratum_http_listen.conf;
      server_name app.acme.com;

      location / {
          proxy_pass http://app-laravel:80;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header X-Forwarded-Proto $forwarded_proto;
      }
  }
  ```
  Luego valide y recargue:
  ```bash
  docker compose exec nginx-org-boundary nginx -t -c /tmp/nginx.conf && \
  docker compose exec nginx-org-boundary nginx -s reload
  ```

---

## 7. Paso 4: Conexión L4 hacia Persistencia Central

Las cargas en modo `delegated` se conectan al alias del enrutador dentro de `stratum_<org>_internal`:
* PostgreSQL: `stratum-database-nginx:5432`
* MongoDB: `stratum-database-nginx:27017`
* Valkey 8.1: `valkey:6379` (con usuario `<org>_<app>` y prefijo `<org>_<app>:`)

---

## 8. Verificación, Responsabilidad Compartida y Troubleshooting

```bash
# Prueba loopback Nginx (403 a otras IPs de DMZ, rechazada en org_internal)
docker compose exec nginx-org-boundary curl -fsS http://127.0.0.1:80/healthz

# Prueba healthcheck ACL de Valkey
docker compose exec valkey valkey-cli --user healthcheck --no-auth-warning -a "$VALKEY_HEALTHCHECK_PASSWORD" ping
```

* **Riesgo residual NPM central y red interna:** Revise `SECURITY.md`. Si requiere aislamiento estricto de una aplicación respecto a hermanas de la misma organización, despliéguela con `--profile isolated`.
* **Bahía no conectada en NPM:** Ejecute `stratum doctor --reconcile`.
