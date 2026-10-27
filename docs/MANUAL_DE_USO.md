# Manual de Operación y Despliegue Paso a Paso — Stratum-Org
### Stratum Sovereign Multi-Tenant Architecture — Isolation-by-Design Tooling Suite

> **«Aislamiento por diseño, no por disciplina»**  
> *(“Isolation by design, not by discipline”)*
>
> *Stratum es una arquitectura de referencia y un conjunto de herramientas para operar múltiples organizaciones (inquilinos) sobre una misma infraestructura, con aislamiento de red por organización y un plano de control administrativo en línea de comandos. Está diseñada para reducir la dependencia de la disciplina operativa en el aislamiento entre inquilinos, y no constituye garantía de resultado.*

**Componente:** Isla de Aislamiento Organizacional (Tier 2)  
**Versión:** 1.1.0  
**Licencia:** Apache License, Version 2.0 (Apache-2.0)  
**Titularidad:** Sandra Gabriela Puerto Torres / Isora Cloud Group  
**Contacto y Soporte:** `contact@isora.com.co` | [https://sandrapuerto.com](https://sandrapuerto.com)

---

## 📋 Tabla de Contenidos
1. [Introducción y Topología de la Isla](#1-introducción-y-topología-de-la-isla)
2. [Requisitos Previos de Infraestructura](#2-requisitos-previos-de-infraestructura)
3. [Estructura del Directorio de la Isla](#3-estructura-del-directorio-de-la-isla)
4. [Paso 1: Configuración de Variables de Entorno (.env)](#4-paso-1-configuración-de-variables-de-entorno-env)
5. [Paso 2: Despliegue y Puesta en Marcha](#5-paso-2-despliegue-y-puesta-en-marcha)
6. [Paso 3: Verificación de Aislamiento y Salud](#6-paso-3-verificación-de-aislamiento-y-salud)
7. [Paso 4: Adición de Rutas L7 hacia Cargas de Trabajo](#7-paso-4-adición-de-rutas-l7-hacia-cargas-de-trabajo)
8. [Paso 5: Conexión con la Capa de Persistencia (Split-Horizon)](#8-paso-5-conexión-con-la-capa-de-persistencia-split-horizon)
9. [Resolución de Problemas Frecuentes (Troubleshooting)](#9-resolución-de-problemas-frecuentes-troubleshooting)
10. [Comandos Rápidos de Referencia](#10-comandos-rápidos-de-referencia)

---

## 1. Introducción y Topología de la Isla

`stratum-org` proporciona el perímetro de red aislado para una única organización o inquilino. Cada organización en un servidor Docker compartido debe contar con su propia instancia de esta plantilla.

```
       [Zona DMZ Compartida: stratum_dmz]
                       │
                       ▼
       ┌──────────────────────────────────────────────┐
       │ Enrutador de Frontera (Nginx Dual-Homed)     │
       │ stratum-org-<org>-nginx                      │
       └──────────────────────┬───────────────────────┘
                              │
  ┌───────────────────────────┴──────────────────────────────┐
  │ Red Interna Privada: stratum_<org>_internal (Ciega)       │
  │                                                          │
  │  ┌──────────────────────┐      ┌──────────────────────┐  │
  │  │ Cargas de Trabajo    │      │ Redis Soberano       │  │
  │  │ (Laravel, APIs, etc.)│◄────►│ (Caché / Sesiones)   │  │
  │  └──────────┬───────────┘      └──────────────────────┘  │
  │             │                                            │
  │             ▼ (Conecta a: stratum-database-nginx)        │
  │  [Enrutado vía Split-Horizon hacia Persistencia DMZ]     │
  └──────────────────────────────────────────────────────────┘
```

### Reglas de Oro de Seguridad
1. **Cero Puertos Expuestos:** La isla **nunca** publica puertos en el host anfitrión (`ports: - "80:80"` está estrictamente prohibido).
2. **Red Interna Ciega:** La red `stratum_<org>_internal` cuenta con la directiva `internal: true`, impidiendo cualquier tráfico directo a Internet no autorizado.
3. **Redis Soberano Local:** La instancia de Redis vive confinada dentro de la red del inquilino; nunca se comparte entre organizaciones (conforme a ADR-0003).

---

## 2. Requisitos Previos de Infraestructura

Antes de desplegar una nueva organización, verifique que los servicios perimetrales de Tier 1 (`stratum-core`) se encuentren activos:

```bash
# 1. Verificar versión de Docker y Docker Compose
docker compose version
# Salida esperada: Docker Compose version v2.20+ o superior

# 2. Comprobar que la red DMZ exista
docker network inspect stratum_dmz >/dev/null 2>&1 && echo "✅ Red stratum_dmz activa" || echo "❌ Falta iniciar stratum-core/dmz"

# 3. Comprobar que el gateway perimetral esté en ejecución
docker ps --filter "name=stratum-core-gateway" --format "{{.Names}}: {{.Status}}"
```

---

## 3. Estructura del Directorio de la Isla

Una instancia de organización debe organizarse como un directorio independiente en el sistema de archivos (ejemplo: `/opt/stratum-islands/org-acme` o `./org-acme`):

```
org-acme/
├── docker-compose.yml       # Definición de servicios y redes aisladas
├── .env                     # Variables de entorno específicas del inquilino
├── .env.example             # Plantilla de referencia de variables
├── nginx/
│   ├── nginx.conf           # Configuración principal con soporte stream L4
│   └── conf.d/              # Rutas L7 generadas para las cargas de trabajo
│       └── app-acme.conf    # Proxy reverso hacia servicios internos
└── docs/
    └── MANUAL_DE_USO.md     # Este manual de operación
```

---

## 4. Paso 1: Configuración de Variables de Entorno (.env)

Copie la plantilla de variables e ingrese los datos correspondientes:

```bash
cp .env.example .env
nano .env
```

### Tabla de Variables Requeridas y Perfiles Operativos

| Variable | Tipo | Ejemplo | Descripción |
| :--- | :--- | :--- | :--- |
| `TENANT_ORG` | Cadena (minúsculas, a-z0-9) | `acme` | Identificador único de la organización en minúsculas sin espacios. |
| `COMPOSE_PROFILES` | Perfiles separados por coma | `cache` | Activa componentes modulares: `cache`, `tunnel`, `relational`, `document`, `dedicated-db`, `all`. |
| `REDIS_PASSWORD` | Secreto Alfanumérico | *(Generar)* | Clave de autenticación para el Redis soberano del inquilino (perfil `cache`). |
| `CF_TUNNEL_TOKEN` | Token secreto | *(Opcional)* | Token de Cloudflare Zero Trust si la organización trae su propio túnel (perfil `tunnel`). |
| `POSTGRES_PASSWORD` | Secreto Alfanumérico | *(Opcional)* | Contraseña de PostgreSQL dedicado si la organización no comparte el Core (perfil `relational`). |
| `MONGO_ROOT_PASSWORD`| Secreto Alfanumérico | *(Opcional)* | Contraseña de MongoDB dedicado si la organización no comparte el Core (perfil `document`). |

> [!TIP]
> **Modos de Despliegue según Necesidad de la Organización:**
> * **Estándar con Caché Compartida (Recomendado):** `COMPOSE_PROFILES=cache`  
>   Levanta el enrutador Nginx y un Redis soberano único para todas las apps de esta organización.
> * **Ligero (Sin Caché local):** `COMPOSE_PROFILES=` (vacío)  
>   Levanta solo el router perimetral. Todas las cargas consumen persistencia compartida en el Core.
> * **Soberanía Estricta (Aislamiento Total de Datos):** `COMPOSE_PROFILES=cache,dedicated-db`  
>   Levanta Redis + PostgreSQL dedicado + MongoDB dedicado en la red interna de la organización.

---

## 5. Paso 2: Despliegue y Puesta en Marcha

Una vez configurado el archivo `.env`, inicie los contenedores de la isla según los perfiles seleccionados:

```bash
# Validar la sintaxis de docker-compose sin iniciar
docker compose config

# Levantar los servicios en segundo plano con el perfil de caché (recomendado)
docker compose --profile cache up -d

# O si definió COMPOSE_PROFILES=cache en su .env:
docker compose up -d
```

### Verificación del Despliegue
```bash
docker compose ps
```

Deberá observar dos contenedores en estado `Up (healthy)`:
1. `stratum-org-acme-nginx` (Enrutador de frontera L7 y proxy split-horizon).
2. `stratum-org-acme-redis` (Servidor de caché y sesiones local).

---

## 6. Paso 3: Verificación de Aislamiento y Salud

Ejecute las siguientes comprobaciones para garantizar que la isla está correctamente aislada:

### Prueba 1: Pertenencia a Redes de Nginx
El contenedor de Nginx debe estar conectado a **exactamente dos redes** (`stratum_dmz` y su red interna):
```bash
docker inspect stratum-org-acme-nginx --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}'
# Salida esperada: stratum_dmz stratum_acme_internal
```

### Prueba 2: Aislamiento Estricto de Redis
El contenedor de Redis debe estar conectado **únicamente a la red interna**:
```bash
docker inspect stratum-org-acme-redis --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}'
# Salida esperada: stratum_acme_internal (NUNCA stratum_dmz)
```

### Prueba 3: Conexión con Autenticación a Redis
```bash
docker compose exec stratum-org-acme-redis redis-cli -a "$REDIS_PASSWORD" ping
# Salida esperada: PONG
```

---

## 7. Paso 4: Adición de Rutas L7 hacia Cargas de Trabajo

Para exponer una aplicación (ej. una app web en el puerto interno 8080) hacia el Gateway central, agregue un archivo de configuración en `nginx/conf.d/`:

### Método A: Usando `stratum-cli` (Recomendado y Atómico)
```bash
stratum route add acme web-app app-backend:8080 --domain app.acme.example.com
```

### Método B: Declaración Manual en `nginx/conf.d/app.conf`
Cree el archivo `nginx/conf.d/app.conf`:

```nginx
server {
    listen 80;
    server_name app.acme.example.com;

    location / {
        proxy_pass http://app-backend:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 60s;
        proxy_read_timeout 300s;
    }
}
```

Recargue la configuración de Nginx sin interrumpir conexiones:
```bash
docker compose exec stratum-org-acme-nginx nginx -s reload
```

---

## 8. Paso 5: Conexión con la Capa de Persistencia (Split-Horizon)

Cualquier carga de trabajo que se agregue a la red interna de la organización puede conectarse a los motores centralizados de base de datos utilizando el hostname virtual:

* **PostgreSQL:** `stratum-database-nginx:5432`
* **MongoDB:** `stratum-database-nginx:27017`

### ¿Cómo Funciona?
1. La aplicación resuelve `stratum-database-nginx` dentro de la red interna, el cual es un alias que apunta a la interfaz local del enrutador Nginx de la isla.
2. El enrutador intercepta la conexión TCP en Capa 4 (`stream`) y la reenvía a través de la DMZ al proxy `stratum-database-core`.
3. El proxy central reenvía la conexión al motor en la red ciega de datos.
4. **Resultado:** La aplicación nunca conoce las IPs reales de los servidores de base de datos, y los motores de persistencia jamás están expuestos directamente a la red del inquilino.

---

## 9. Resolución de Problemas Frecuentes (Troubleshooting)

### Problema 1: `network stratum_dmz declared as external, but could not be found`
* **Causa:** La infraestructura central de `stratum-core` no ha sido iniciada.
* **Solución:**
  ```bash
  cd /ruta/a/stratum-core/dmz
  docker compose up -d
  ```

### Problema 2: `Pool overlaps with other one on this address space`
* **Causa:** La subred declarada en `ORGANIZATION_SUBNET` (ej. `172.28.10.0/24`) ya está en uso por otra organización o por Docker.
* **Solución:** Modifique la variable `ORGANIZATION_SUBNET` en su archivo `.env` por un segmento contiguo disponible (ej. `172.28.20.0/24`) y vuelva a ejecutar `docker compose up -d`.

### Problema 3: Error 502 Bad Gateway al acceder a una aplicación
* **Causa:** El contenedor de la carga de trabajo no está unido a la red `stratum_<org>_internal` o su nombre de servicio difiere del configurado en Nginx.
* **Solución:**
  1. Verifique que ambos contenedores compartan la red:
     ```bash
     docker network inspect stratum_acme_internal
     ```
  2. Compruebe la resolución de nombres desde el router:
     ```bash
     docker compose exec stratum-org-acme-nginx getent hosts app-backend
     ```

---

## 10. Comandos Rápidos de Referencia

```bash
# Ver estado y consumo de recursos de la isla
docker compose ps
docker stats stratum-org-acme-nginx stratum-org-acme-redis --no-stream

# Ver registros en tiempo real del enrutador
docker compose logs -f stratum-org-acme-nginx

# Recargar configuración Nginx
docker compose exec stratum-org-acme-nginx nginx -t && \
docker compose exec stratum-org-acme-nginx nginx -s reload

# Reiniciar la isla completa de forma segura
docker compose down && docker compose up -d
```
