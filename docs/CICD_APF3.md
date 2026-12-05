# CI/CD y Cloud — RegistraU (APF3 → Proyecto Final)

Documentación del entorno cloud, integración continua y entrega continua. El despliegue actual usa **contenedores Docker**.

Guías complementarias:

- Contenedores: `docs/DOCKER.md`
- Despliegue cloud: `docs/DESPLIEGUE.md`

## 1. Resumen del entorno cloud

| Dato | Valor |
|------|--------|
| Proveedor / VM | Servidor Debian 13 (cloud) |
| IP pública | `167.148.33.105` |
| SO | Debian GNU/Linux 13 (trixie) |
| Usuario de despliegue | `deploy` |
| Carpeta de aplicaciones | `/home/deploy/apps/herramientas-desarrollo-proyecto-final` |
| Puerto de la app | `3000` |
| URL | `http://167.148.33.105:3000` |
| Runtime de producción | Docker Compose (`registrau-app`) |

## 2. Acceso SSH

```bash
ssh -i ~/.ssh/id_rsa deploy@167.148.33.105
```

El usuario `deploy` tiene:

- Autenticación por clave SSH
- Permisos para operar Docker (grupo `docker`)
- Carpeta de aplicaciones lista para CD

## 3. Preparación del servidor

### 3.1. Usuario y SSH

1. Usuario `deploy` creado.
2. Clave pública en `/home/deploy/.ssh/authorized_keys`.
3. Carpeta `/home/deploy/apps`.
4. Login verificado por SSH.

### 3.2. Contenedores

- Docker Engine instalado.
- Docker Compose plugin disponible.
- Usuario `deploy` habilitado para `docker compose`.

### 3.3. Firewall (UFW)

| Regla | Puerto | Uso |
|-------|--------|-----|
| OpenSSH | 22 | Administración y CD por SSH |
| App RegistraU | 3000/tcp | Acceso HTTP |

## 4. Integración Continua (CI)

Archivo: `.github/workflows/ci.yml`

1. Checkout
2. Node.js 22
3. `npm ci`
4. Verificación de estructura (incluye `Dockerfile` y `docker-compose.yml`)
5. `npm test`

Historial: https://github.com/JoseDs160899/herramientas-desarrollo-proyecto-final/actions

## 5. Entrega Continua (CD)

Archivo: `.github/workflows/cd.yml`

Flujo:

1. Push a `main` (o disparo manual).
2. SSH al servidor como `deploy`.
3. Actualizar código.
4. `docker compose build`
5. `docker compose up -d`
6. Verificar `/api/health` local y URL pública.

Secretos GitHub:

| Secreto | Descripción |
|---------|-------------|
| `SSH_HOST` | `167.148.33.105` |
| `SSH_USER` | `deploy` |
| `SSH_PRIVATE_KEY` | Clave de Actions |
| `SSH_PORT` | `22` |

## 6. Evidencias

| Evidencia | Ubicación |
|-----------|-----------|
| Servidor / SSH / checklist | `evidencias/apf3-01-*.png`, `apf3-02-*.png` |
| Historial Actions | `evidencias/apf3-03-actions-historial.png`, `apf3-06-github-actions.png` |
| App en cloud | `evidencias/apf3-05-registrau-cloud.png` |
| Contenedor / despliegue | `docs/DESPLIEGUE.md`, Actions CD exitoso |

## 7. Comandos útiles

```bash
cd /home/deploy/apps/herramientas-desarrollo-proyecto-final
docker compose ps
docker compose logs -f registrau
curl -fsS http://127.0.0.1:3000/api/health
sudo ufw status numbered
```

## 8. Checklist

| Requisito | Estado |
|-----------|--------|
| Servidor cloud | Listo |
| Usuario `deploy` + SSH | Listo |
| Docker + Compose | Listo |
| Puerto 3000 abierto | Listo |
| Workflow CI | Listo |
| Workflow CD con contenedores | Listo |
| URL verificada | Listo (`http://167.148.33.105:3000`) |
| Documentación contenedor/despliegue | Listo |

## 9. Relación con entregas

- **APF3:** CI/CD y primera ejecución en nube.
- **Proyecto Final:** contenedor + despliegue con plataforma de contenedores documentado y verificable.
