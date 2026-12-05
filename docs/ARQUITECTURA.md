# Arquitectura de RegistraU

## Vista general

La solución mantiene una separación básica de responsabilidades para facilitar el trabajo colaborativo, el versionado y el despliegue.

```text
Navegador
   │
   │ HTTP / JSON
   ▼
Frontend (public/)
   │
   │ API REST
   ▼
Backend Node.js (src/server.js)
   │
   ├── Validaciones (src/validation.js)
   │
   ▼
Persistencia SQLite (src/db.js)
   │
   ▼
data/registrau.db
```

## Despliegue con contenedores

```text
GitHub (main)
   │
   │ CI: npm test
   ▼
CD (GitHub Actions + SSH)
   │
   ▼
Servidor cloud
   │
   ├── docker compose build
   └── docker compose up -d
         │
         ▼
      Contenedor registrau-app
         │
         ├── Node 22 + Express
         └── Volumen registrau-data → /app/data (SQLite)
```

## Componentes

### Frontend

`public/index.html`, `public/styles.css` y `public/app.js` implementan el panel principal, formulario, listado, búsqueda, edición y mensajes de validación.

### Backend

`src/server.js` expone endpoints HTTP para salud del sistema, indicadores y operaciones sobre registros. Cuando Express está instalado se utiliza como servidor principal; para facilitar la ejecución local también existe un modo de compatibilidad con `node:http`.

### Validación

`src/validation.js` contiene reglas reutilizables para campos obligatorios, documento, correo, teléfono y condición.

### Persistencia

`src/db.js` utiliza SQLite y crea automáticamente la tabla `registros`. El campo `documento` es único para evitar duplicidades. En contenedor, la base se almacena en el volumen Docker `registrau-data`.

### Contenedor

- `Dockerfile`: imagen de producción.
- `docker-compose.yml`: servicio, puertos, healthcheck y volumen.
- Documentación: `docs/DOCKER.md`.
