# Contenedores — RegistraU (Proyecto Final)

RegistraU se empaqueta con **Docker** y se orquesta con **Docker Compose**.

## Archivos

| Archivo | Uso |
|---------|-----|
| `Dockerfile` | Imagen de producción (Node 22, Express, SQLite) |
| `docker-compose.yml` | Servicio `registrau`, puerto 3000 y volumen de datos |
| `.dockerignore` | Excluye `node_modules`, evidencias, docs, etc. |

## Requisitos

- Docker Engine
- Docker Compose v2+

## Construir y ejecutar (local o servidor)

```bash
docker compose build
docker compose up -d
```

Abrir:

```text
http://127.0.0.1:3000
```

Healthcheck:

```bash
curl -fsS http://127.0.0.1:3000/api/health
```

## Datos persistentes

SQLite se guarda en el volumen Docker `registrau-data` montado en `/app/data` dentro del contenedor. Los reinicios del contenedor no borran los registros.

## Comandos útiles

```bash
docker compose ps
docker compose logs -f registrau
docker compose restart registrau
docker compose down
```

## Relación con CI/CD

- **CI** (GitHub Actions): valida código y pruebas sin contenedor.
- **CD**: en el servidor cloud construye/levanta la app con `docker compose`.
