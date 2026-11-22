# Manual de Operación y Despliegue Paso a Paso — Stratum-Org
### Stratum Sovereign Multi-Tenant Architecture — Isolation-by-Design Tooling Suite

> **«Aislamiento por diseño, no por disciplina»**  
> *(“Isolation by design, not by discipline”)*
>
> *Stratum es una arquitectura de referencia y un conjunto de herramientas para operar múltiples organizaciones (inquilinos) sobre una misma infraestructura, con aislamiento mediante namespaces de red del kernel Linux y firewall `DOCKER-USER`. Está diseñada para reducir la dependencia de la disciplina operativa en el aislamiento entre inquilinos, y no constituye garantía de resultado.*

**Componente:** Isla de Aislamiento Organizacional (Tier 2)  
**Versión:** 3.0.0  
**Licencia:** Apache License, Version 2.0 (Apache-2.0)  
**Titularidad:** Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group  
**Avisos de Terceros:** [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md) *(incluye alerta SSPL v1 para MongoDB)*  
**Contacto y Soporte:** `contact@isora.com.co` | [https://stratum.isora.com.co](https://stratum.isora.com.co) | [https://sandrapuerto.com](https://sandrapuerto.com)

---

## 📋 Tabla de Contenidos
1. [Introducción y Topología de la Isla](#1-introducción-y-topología-de-la-isla)
2. [Requisitos Previos de Infraestructura](#2-requisitos-previos-de-infraestructura)
3. [Estructura del Directorio de la Isla](#3-estructura-del-directorio-de-la-isla)
4. [Paso 1: Configuración de Variables de Entorno (.env)](#4-paso-1-configuración-de-variables-de-entorno-env)
5. [Paso 2: Despliegue, Perfiles y Migración desde Redis a Valkey](#5-paso-2-despliegue-perfiles-y-migración-desde-redis-a-valkey)
6. [Paso 3: Verificación de Aislamiento, ACLs y Salud](#6-paso-3-verificación-de-aislamiento-acls-y-salud)
7. [Paso 4: Adición de Rutas L7 hacia Cargas de Trabajo](#7-paso-4-adición-de-rutas-l7-hacia-cargas-de-trabajo)
8. [Paso 5: Conexión con la Capa de Persistencia (Split-Horizon)](#8-paso-5-conexión-con-la-capa-de-persistencia-split-horizon)
9. [Modelo de Responsabilidad Compartida](#9-modelo-de-responsabilidad-compartida)
10. [Resolución de Problemas Frecuentes (Troubleshooting)](#10-resolución-de-problemas-frecuentes-troubleshooting)
11. [Comandos Rápidos de Referencia](#11-comandos-rápidos-de-referencia)

---

## 1. Introducción y Topología de la Isla

`stratum-org` proporciona el perímetro de red aislado para una organización en despliegues `multi-org` o `multi-org-dedicated`. Cada organización cuenta con su propia antesala de ingreso (`stratum_<org>_ingress`) y su propia red interna privada (`stratum_<org>_internal`), separadas mediante **namespaces de red del kernel Linux y reglas `DOCKER-USER`** (nunca denominamos a esto "aislamiento físico").

```
           [Cloudflare Edge (Cuenta soberana de la Org)]
                                 │ (7844/udp+tcp saliente vía stratum_egress)
                                 ▼
              ┌─────────────────────────────────────┐
              │ stratum-tunnel-<org> (cloudflared)  │
              └──────────────────┬──────────────────┘
                                 │
       [Antesala: stratum_<org>_ingress (internal: true, /28)]
                                 │ (HTTP :80 allow TENANT_INGRESS_SUBNET)
                                 ▼
        ┌──────────────────────────────────────────────────────┐
        │ Enrutador de Frontera (nginx-org-boundary)           │
        │ stratum-org-<org>-nginx                              │
        │ · HTTP :80 bloqueado (403) desde DMZ y org_internal  │
        │ · Stream L4 (:5432/:27017) hacia stratum_dmz         │
        └─────────┬──────────────────────────────┬─────────────┘
                  │                              │ (L4 egress sobre stratum_dmz)
                  ▼                              ▼
 ┌────────────────────────────────────┐  [stratum-database-core en stratum_dmz]
 │ Red Interna: stratum_<org>_internal│
 │ (internal: true, IPv6 desactivado) │
 │                                    │
 │  ┌────────────────┐ ┌────────────┐ │
 │  │ Cargas Tier 3  │◄┤ Valkey 8.1 │ │
 │  │ (Apps/Workers) │ │ (ACL 999)  │ │
 │  └───────┬────────┘ └────────────┘ │
 │          │ (stratum-database-nginx)│
 └──────────┴─────────────────────────┘
```

### Reglas de Oro de Seguridad
1. **Zero Public Ports («Cero Puertos Públicos»):** La isla **nunca** publica puertos en `0.0.0.0`, `::` ni interfaces del host anfitrión (`ports:` está prohibido).
2. **Antesala de Ingreso Unidireccional (`org_ingress`):** En modo `multi-org`, `cloudflared` conecta directamente contra `nginx-org-boundary` a través de `stratum_<org>_ingress` (`internal: true`), sin pasar por un NPM compartido. El servidor HTTP rechaza con `403 Forbidden` cualquier petición que provenga de `stratum_dmz` o de `stratum_<org>_internal`.
3. **Redes Ciegas:** Tanto `stratum_<org>_ingress` como `stratum_<org>_internal` declaran `internal: true` y `enable_ipv6: false`.
4. **Valkey 8.1 Soberano (BSD-3-Clause):** Reemplaza a Redis con ejecución no-root (`999:1000`), sistema de archivos `read_only: true` y control de comandos mediante `--aclfile` (`/tmp/users.acl`, modo `0600`).

---

## 2. Requisitos Previos de Infraestructura

Antes de desplegar una organización, verifique que Tier 1 (`stratum-core`) esté activo con las redes base y el firewall `DOCKER-USER`:

```bash
# 1. Verificar versión de Docker y Docker Compose
docker compose version
# Salida esperada: Docker Compose version v2.20+ o superior

# 2. Comprobar redes base (stratum_egress y stratum_dmz)
docker network inspect stratum_egress >/dev/null 2>&1 && echo "✅ Red stratum_egress activa" || echo "❌ Ejecutar stratum-core/scripts/init-core-networks.sh"
docker network inspect stratum_dmz >/dev/null 2>&1 && echo "✅ Red stratum_dmz activa" || echo "❌ Falta iniciar stratum-core/dmz"
```

---

## 3. Estructura del Directorio de la Isla

Cada instancia organizacional opera desde su propio directorio en el host (ejemplo: `/opt/stratum-islands/org-acme`):

```
org-acme/
├── docker-compose.yml        # Definición con perfiles explícitos y redes aisladas
├── .env                      # Variables y secretos del inquilino (chmod 600)
├── .env.example              # Plantilla de referencia con versiones fijadas
├── THIRD-PARTY-NOTICES.md    # Licencias upstream (Valkey BSD-3, MongoDB SSPL v1)
├── nginx/
│   ├── nginx.conf.template   # Plantilla renderizada vía envsubst a /tmp/nginx.conf
│   └── conf.d/               # Rutas L7 modulares para las cargas de trabajo
│       └── app-acme.conf
└── docs/
    └── MANUAL_DE_USO.md      # Este manual operativo
```

---

## 4. Paso 1: Configuración de Variables de Entorno (.env)

Copie la plantilla y restrinja permisos antes de editar:

```bash
cp .env.example .env && chmod 600 .env
nano .env
```

### Tabla de Variables Requeridas y Perfiles Operativos

| Variable | Tipo / Formato | Ejemplo | Descripción |
| :--- | :--- | :--- | :--- |
| `TENANT_ORG` | Alfanumérico minúsculas `[a-z0-9]` | `acme` | Slug único de la organización en minúsculas sin guiones ni espacios. |
| `COMPOSE_PROFILES` | Perfiles aditivos por coma | `multi-org,cache` | Perfiles explícitos: `multi-org`, `cache`, `tunnel`, `relational`, `document`, `dedicated-db` (perfil legacy `all` eliminado). |
| `TENANT_INGRESS_SUBNET` | CIDR `/28` único por org | `172.31.10.0/28` | Subred de la antesala `stratum_<org>_ingress` (no solapar con otras orgs). |
| `STRATUM_DMZ_SUBNET` | CIDR de la DMZ central | `172.16.0.0/24` | Subred DMZ bloqueada en HTTP/stream entrante del router. |
| `VALKEY_PASSWORD` | Secreto alfanumérico | *(Generar)* | Contraseña para Valkey 8.1 (`cache`), escrita en `/tmp/users.acl` (`0600`). |
| `CF_TUNNEL_TOKEN` | Token secreto | *(Opcional)* | Token de Cloudflare Zero Trust pasado por variable `TUNNEL_TOKEN` (perfil `tunnel`). |
| `POSTGRES_PASSWORD` | Secreto alfanumérico | *(Opcional)* | Contraseña PostgreSQL 16 dedicado (`scram-sha-256`, perfiles `relational` / `dedicated-db`). |
| `MONGO_ROOT_PASSWORD` | Secreto alfanumérico | *(Opcional)* | Contraseña MongoDB 8.0 dedicado (`rs0`, perfiles `document` / `dedicated-db`). |

> [!TIP]
> **Perfiles Explícitos (Sin Servicios Sin Perfil):**  
> Todos los servicios en `docker-compose.yml` declaran `profiles:`. Para levantar el enrutador de frontera junto con Valkey soberano y túnel Cloudflare use:
> `COMPOSE_PROFILES=multi-org,cache,tunnel` (o pase `--profile multi-org --profile cache --profile tunnel`).

---

## 5. Paso 2: Despliegue, Perfiles y Migración desde Redis a Valkey

> [!CAUTION]
> **ADVERTENCIA OBLIGATORIA ANTES DE MIGRAR DESDE REDIS A VALKEY 8.1:**  
> Stratum opera la caché/bus en memoria sin persistencia en disco (`--save "" --appendonly no`, ADR-0003 / ADR-0005). Si está migrando una organización existente desde un contenedor `redis` heredado hacia `valkey` (`valkey/valkey:8.1-alpine`):  
> 1. Ponga las aplicaciones cliente en modo mantenimiento o pause los despachadores de trabajos.  
> 2. **Vacíe/drene todas las colas activas** (Laravel Queue, Celery, trabajos pendientes en memoria) y espere a que los workers terminen los trabajos en curso.  
> 3. Detenga el contenedor Redis legado y levante el nuevo perfil `cache` con `valkey`.  
> *(Uso nominativo: el alias de red `redis` y variables como `REDISCLI_AUTH` o `REDIS_CLIENT` se mantienen únicamente como referencia nominativa de compatibilidad de protocolo RESP2/RESP3 frente a la marca registrada Redis®).*

### Despliegue Inicial

```bash
# Validar sintaxis de Compose sin iniciar contenedores
docker compose config --quiet

# Levantar frontera organizacional + Valkey soberano (+ túnel si aplica)
docker compose --profile multi-org --profile cache up -d
```

### Verificación del Despliegue
```bash
docker compose ps
```
Observará `stratum-org-acme-nginx` y `stratum-org-acme-valkey` en estado `Up (healthy)`.

---

## 6. Paso 3: Verificación de Aislamiento, ACLs y Salud

### Prueba 1: Pertenencia a Redes de Nginx (`nginx-org-boundary`)
Debe pertenecer exactamente a tres redes (`stratum_<org>_ingress`, `stratum_dmz` y `stratum_<org>_internal`):
```bash
docker inspect stratum-org-acme-nginx --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}'
```

### Prueba 2: Aislamiento Estricto de Valkey 8.1
`valkey` debe pertenecer **únicamente** a `stratum_acme_internal` (`internal: true`):
```bash
docker inspect stratum-org-acme-valkey --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}'
# Salida esperada: stratum_acme_internal (NUNCA stratum_dmz ni ingress)
```

### Prueba 3: Salud y Restricción ACL de Valkey (`REDISCLI_AUTH`)
`valkey-cli` en Valkey 8.1 lee la variable `REDISCLI_AUTH` (ignora `VALKEYCLI_AUTH`):
```bash
docker compose exec valkey sh -c 'REDISCLI_AUTH="$VALKEY_PASSWORD" valkey-cli ping'
# Salida esperada: PONG

docker compose exec valkey sh -c 'REDISCLI_AUTH="$VALKEY_PASSWORD" valkey-cli CONFIG GET maxmemory'
# Salida esperada: NOPERM User default has no permissions to run the 'config|get' command
```

### Prueba 4: Barrera HTTP Unidireccional (`CON-01`)
```bash
# Desde dentro del contenedor nginx (loopback): 200 OK
docker compose exec nginx-org-boundary curl -fsS http://127.0.0.1:80/healthz

# Desde cualquier contenedor en stratum_dmz o stratum_acme_internal: 403 Forbidden
```

---

## 7. Paso 4: Adición de Rutas L7 hacia Cargas de Trabajo

### Método A: Usando `stratum-cli` (Recomendado y Atómico)
```bash
stratum route add acme web-app --domain app.acme.example.com --target app-backend:8080
```

### Método B: Declaración Manual en `nginx/conf.d/app.conf`
```nginx
server {
    listen 80;
    server_name app.acme.example.com;

    location / {
        proxy_pass http://app-backend:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $forwarded_proto;
        proxy_connect_timeout 60s;
        proxy_read_timeout 300s;
    }
}
```
*(La directiva global `allow ${TENANT_INGRESS_SUBNET}; deny all;` en `http {}` protege automáticamente todos los archivos en `conf.d/*.conf`).*

Valide y recargue sin cortar conexiones:
```bash
docker compose exec nginx-org-boundary nginx -t -c /tmp/nginx.conf && \
docker compose exec nginx-org-boundary nginx -s reload
```

---

## 8. Paso 5: Conexión con la Capa de Persistencia (Split-Horizon)

Las aplicaciones en `stratum_<org>_internal` acceden a la persistencia central mediante el alias del enrutador:
* **PostgreSQL:** `stratum-database-nginx:5432`
* **MongoDB:** `stratum-database-nginx:27017`

El bloque `stream {}` de `nginx-org-boundary` bloquea el acceso L4 procedente de `stratum_dmz` y `org_ingress`, aceptando únicamente conexiones desde las cargas internas hacia `stratum-database-core`.

---

## 9. Modelo de Responsabilidad Compartida

- **Responsabilidad de Stratum:** Aislamiento entre organizaciones mediante namespaces de red del kernel Linux (`internal: true`), `stratum_egress` con `enable_icc=false` + `DOCKER-USER`, barrera de ingreso unidireccional (`allow ${TENANT_INGRESS_SUBNET}; deny all;`), ACLs en Valkey 8.1 y endurecimiento base (`read_only: true`, `cap_drop: ALL`, `no-new-privileges:true`).
- **Responsabilidad del Operador / Organización:** En el perfil estándar `multi-org`, múltiples aplicaciones de la misma organización comparten el puente `stratum_${TENANT_ORG}_internal`. El operador asume el riesgo residual de movimiento lateral **intra-organización** y debe utilizar el perfil **`multi-org-dedicated`** (`<app>_internal`) junto con roles mínimos dedicados en base de datos (`<org>_<servicio>`) para cargas de alto riesgo (p. ej. Overleaf o Nextcloud).

---

## 10. Resolución de Problemas Frecuentes (Troubleshooting)

### Problema 1: `network stratum_dmz` o `stratum_egress` `not found`
* **Causa:** No se han iniciado los prerequisitos de `stratum-core`.
* **Solución:** Ejecute `stratum-core/scripts/init-core-networks.sh` y levante `stratum-core/dmz/`.

### Problema 2: `Pool overlaps with other one on this address space`
* **Causa:** La subred configurada en `TENANT_INGRESS_SUBNET` (ej. `172.31.10.0/28`) ya está asignada a otra organización o red Docker.
* **Solución:** Cambie `TENANT_INGRESS_SUBNET` en `.env` por el siguiente bloque `/28` libre (ej. `172.31.10.16/28`) y vuelva a ejecutar `docker compose up -d`.

### Problema 3: Error `403 Forbidden` al consultar `:80` desde `stratum_dmz` o `org_internal`
* **Causa:** Comportamiento esperado por el invariante `CON-01`. Solo `cloudflared` dentro de `stratum_<org>_ingress` está autorizado en `:80`.

### Problema 4: Error `502 Bad Gateway` en una aplicación
* **Solución:** Confirme que la carga de trabajo está unida a `stratum_acme_internal` y resuelva el nombre con:
  ```bash
  docker compose exec nginx-org-boundary getent hosts app-backend
  ```

---

## 11. Comandos Rápidos de Referencia

```bash
# Estado y consumo de recursos
docker compose ps
docker stats stratum-org-acme-nginx stratum-org-acme-valkey --no-stream

# Registros del enrutador y de Valkey
docker compose logs -f nginx-org-boundary valkey

# Validar y recargar Nginx sin caída
docker compose exec nginx-org-boundary nginx -t -c /tmp/nginx.conf && \
docker compose exec nginx-org-boundary nginx -s reload

# Reiniciar la isla completa preservando perfiles
docker compose --profile multi-org --profile cache down && \
docker compose --profile multi-org --profile cache up -d
```
