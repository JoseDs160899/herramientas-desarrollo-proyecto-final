# Contenedores — RegistraU (Proyecto Final)

RegistraU se empaqueta con **Docker** y se orquesta con **Docker Compose**. La imagen incluye Node.js 22, Express y SQLite.

## 1. Objetivo

- Empaquetar la aplicación de forma reproducible.
- Ejecutarla igual en local y en el servidor cloud.
- Persistir datos SQLite fuera del ciclo de vida del contenedor.
- Cumplir el requisito de contenedores del Proyecto Final (Semana 18).

## 2. Archivos del repositorio

| Archivo | Descripción |
|---------|-------------|
| `Dockerfile` | Define la imagen de producción |
| `docker-compose.yml` | Servicio `registrau`, puertos, variables y volumen |
| `.dockerignore` | Excluye archivos innecesarios del contexto de build |
| `docs/DOCKER.md` | Esta guía |
| `docs/DESPLIEGUE.md` | Procedimiento de despliegue cloud con contenedores |

## 3. Requisitos

- Docker Engine 24+ (o compatible)
- Docker Compose v2+ (`docker compose`)
- Puerto libre `3000` (o variable `PORT`)

## 4. Construcción de la imagen

```bash
docker compose build
```

Qué hace el `Dockerfile`:

1. Parte de `node:22-bookworm-slim`.
2. Instala dependencias con `npm ci --omit=dev`.
3. Copia `src/`, `public/` y configuración.
4. Expone el puerto `3000`.
5. Ejecuta como usuario no root (`node`).
6. Define healthcheck contra `/api/health`.

Variables de entorno en la imagen:

| Variable | Valor |
|----------|--------|
| `NODE_ENV` | `production` |
| `HOST` | `0.0.0.0` |
| `PORT` | `3000` |

## 5. Ejecución local

```bash
docker compose up -d
```

Abrir en el navegador:

```text
http://127.0.0.1:3000
```

Verificar salud:

```bash
curl -fsS http://127.0.0.1:3000/api/health
```

Respuesta esperada:

```json
{"ok":true,"app":"RegistraU","version":"0.1.0"}
```

Detener:

```bash
docker compose down
```

> `docker compose down` no elimina el volumen de datos por defecto. Para borrar también los datos: `docker compose down -v`.

## 6. Persistencia de datos (SQLite)

| Elemento | Valor |
|----------|--------|
| Volumen Docker | `registrau-data` |
| Ruta en contenedor | `/app/data` |
| Archivo DB | `/app/data/registrau.db` |

Los registros se conservan aunque el contenedor se recree.

## 7. Comandos de operación

```bash
# Estado
docker compose ps

# Logs en vivo
docker compose logs -f registrau

# Reinicio
docker compose restart registrau

# Rebuild + redeploy
docker compose build
docker compose up -d --remove-orphans

# Entrar al contenedor (diagnóstico)
docker exec -it registrau-app sh
```

## 8. Healthcheck

Tanto el `Dockerfile` como `docker-compose.yml` consultan:

```text
GET /api/health
```

Estados típicos en `docker compose ps`:

- `starting` → arrancando
- `healthy` → listo para tráfico
- `unhealthy` → revisar logs

## 9. Relación con CI/CD

| Etapa | Herramienta | Rol del contenedor |
|-------|-------------|--------------------|
| CI | GitHub Actions (`.github/workflows/ci.yml`) | Valida código, estructura (`Dockerfile`, `docker-compose.yml`) y `npm test` |
| CD | GitHub Actions (`.github/workflows/cd.yml`) | En el servidor: `docker compose build` + `docker compose up -d` |

Detalle del despliegue cloud: `docs/DESPLIEGUE.md`.

## 10. Evidencias sugeridas (informe)

1. Archivos `Dockerfile` y `docker-compose.yml` en el repositorio.
2. `docker compose ps` con estado `healthy`.
3. Captura de la app en `http://167.148.33.105:3000`.
4. Ejecución exitosa del workflow **CD** en GitHub Actions.
