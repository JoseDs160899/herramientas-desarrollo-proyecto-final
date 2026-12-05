# Despliegue cloud con contenedores — RegistraU

Documento del proceso de entrega continua (CD) y ejecución de RegistraU en el servidor cloud mediante **Docker Compose**.

## 1. Resumen del entorno

| Dato | Valor |
|------|--------|
| Servidor | Debian 13 (cloud) |
| IP pública | `167.148.33.105` |
| URL de la aplicación | `http://167.148.33.105:3000` |
| Usuario de despliegue | `deploy` |
| Ruta en servidor | `/home/deploy/apps/herramientas-desarrollo-proyecto-final` |
| Plataforma de contenedores | Docker Engine + Docker Compose |
| Contenedor | `registrau-app` |
| Imagen | `registrau:latest` |
| Puerto publicado | `3000 → 3000` |
| Volumen de datos | `registrau-data` → `/app/data` |
| Healthcheck | `GET /api/health` |

Estado verificado en producción:

- Contenedor: **Up (healthy)**
- Health: `{"ok":true,"app":"RegistraU","version":"0.1.0"}`

## 2. Arquitectura de despliegue

```text
Desarrollador
   │  git push origin main
   ▼
GitHub
   ├── CI (.github/workflows/ci.yml)
   │     checkout → Node 22 → npm ci → estructura → npm test
   │
   └── CD (.github/workflows/cd.yml)
         │  SSH (usuario deploy + clave)
         ▼
      Servidor 167.148.33.105
         │
         ├── git fetch / reset --hard origin/main
         ├── docker compose build
         └── docker compose up -d
               │
               ▼
            Contenedor registrau-app
               ├── Express + SQLite
               └── Volumen persistente registrau-data
                     │
                     ▼
                  Internet → http://167.148.33.105:3000
```

## 3. Preparación del servidor (ya realizada)

1. Usuario `deploy` con acceso SSH por clave.
2. Carpeta `/home/deploy/apps`.
3. Docker Engine y plugin Compose instalados.
4. Usuario `deploy` en el grupo `docker`.
5. Firewall UFW con puertos `22` (SSH) y `3000` (HTTP).

Conexión de administración:

```bash
ssh -i ~/.ssh/id_rsa deploy@167.148.33.105
```

## 4. Secretos de GitHub Actions (CD)

Configurados en **Settings → Secrets and variables → Actions**:

| Secreto | Uso |
|---------|-----|
| `SSH_HOST` | `167.148.33.105` |
| `SSH_USER` | `deploy` |
| `SSH_PRIVATE_KEY` | Clave privada autorizada en el servidor |
| `SSH_PORT` | `22` |

El workflow CD usa `appleboy/ssh-action` para ejecutar el despliegue remoto.

## 5. Flujo automático de CD

Archivo: `.github/workflows/cd.yml`

**Disparadores**

- `push` a la rama `main`
- `workflow_dispatch` (ejecución manual)

**Pasos remotos**

1. Clonar o actualizar el repositorio en el servidor.
2. Detener proceso PM2 legado si existiera (libera el puerto 3000).
3. `docker compose build`
4. `docker compose up -d --remove-orphans`
5. Verificar `http://127.0.0.1:3000/api/health`
6. Verificar la URL pública desde el runner de Actions

Historial:

https://github.com/JoseDs160899/herramientas-desarrollo-proyecto-final/actions

## 6. Despliegue manual en el servidor

Útil para mantenimiento o demostración en clase:

```bash
ssh -i ~/.ssh/id_rsa deploy@167.148.33.105
cd /home/deploy/apps/herramientas-desarrollo-proyecto-final
git fetch origin main
git reset --hard origin/main
docker compose build
docker compose up -d --remove-orphans
docker compose ps
curl -fsS http://127.0.0.1:3000/api/health
```

## 7. Verificación post-despliegue

### 7.1. Contenedor

```bash
docker compose ps
docker inspect -f '{{.State.Health.Status}}' registrau-app
```

Resultado esperado: `healthy`.

### 7.2. API

```bash
curl -fsS http://127.0.0.1:3000/api/health
curl -fsS http://167.148.33.105:3000/api/health
```

### 7.3. Interfaz

Abrir en navegador:

```text
http://167.148.33.105:3000
```

Comprobar:

- Carga del panel RegistraU
- Registro de ficha
- Listado / búsqueda
- Edición
- Exportación CSV (si aplica)

## 8. Operación y troubleshooting

```bash
# Logs
docker compose logs -f registrau

# Reinicio rápido
docker compose restart registrau

# Recrear desde cero (conserva volumen)
docker compose down
docker compose up -d --build

# Liberar puerto 3000 si hay conflicto
docker compose ps
ss -tlnp | grep 3000
```

Problemas frecuentes:

| Síntoma | Acción |
|---------|--------|
| Puerto ocupado | Detener PM2 u otro proceso en 3000 |
| `permission denied` en Docker | Verificar grupo `docker` del usuario `deploy` |
| Contenedor `unhealthy` | Revisar `docker compose logs registrau` |
| App vacía tras redeploy | Confirmar volumen `registrau-data` (no usar `-v` salvo que se quiera borrar datos) |

## 9. Relación con la documentación del curso

| Documento | Contenido |
|-----------|-----------|
| `docs/DOCKER.md` | Empaquetado y uso local del contenedor |
| `docs/DESPLIEGUE.md` | Este documento: cloud + CD |
| `docs/CICD_APF3.md` | Evidencias y checklist APF3 |
| `docs/ARQUITECTURA.md` | Componentes y diagrama de despliegue |
| `README.md` | Instrucciones generales del proyecto |

## 10. Checklist Proyecto Final (Semana 18)

| Requisito | Estado |
|-----------|--------|
| Contenedor (`Dockerfile`) | Cumple |
| Compose en el repositorio | Cumple |
| Despliegue con plataforma de contenedores | Cumple (Docker en cloud) |
| CD documentado y verificable | Cumple |
| URL pública | `http://167.148.33.105:3000` |
| Persistencia de datos | Volumen `registrau-data` |
