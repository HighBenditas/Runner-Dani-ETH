# Dani-ETH — Backend Runner y Frontend

Repositorio que contiene el sistema de runners de Dani-ETH, encargado de registrar herramientas, administrar sus versiones y ejecutar herramientas de seguridad dentro de contenedores Docker.

El proyecto incluye:

- Un API Gateway desarrollado con FastAPI.
- Un registro de herramientas y versiones.
- Un ejecutor de herramientas basado en Docker.
- Redis como servicio auxiliar.
- Imágenes Docker individuales para cada herramienta.
- Un frontend desarrollado con React, TypeScript y Vite.

> Utiliza las herramientas únicamente sobre sistemas propios, entornos de laboratorio o equipos para los que tengas autorización explícita.

---

## 1. Estructura del proyecto

```text
.
├── backend_runner/
│   ├── api_gateway/        # Punto de entrada principal de la API
│   ├── tool_registry/      # Registro de herramientas y versiones
│   ├── tool_executor/      # Ejecución de herramientas en Docker
│   ├── tools/              # Dockerfiles y scripts de las herramientas
│   ├── scripts/            # Seeder y scripts auxiliares
│   ├── shared/             # Modelos y componentes compartidos
│   ├── docker-compose.yml
│   ├── .env.example
│   └── setup.ps1
├── frontend/               # React + TypeScript + Vite
├── .gitignore
└── README.md
```

---

## 2. Requisitos

Antes de levantar el proyecto, instala:

- Git.
- Docker Desktop con contenedores Linux.
- Node.js 20 o superior.
- npm.
- Acceso a una base de datos PostgreSQL.

La base PostgreSQL no está incluida en `docker-compose.yml`. Debes utilizar una base existente, por ejemplo PostgreSQL local, Supabase, Neon u otro servidor compatible.

---

## 3. Variables de entorno del backend

En PowerShell, entra a la carpeta del backend:

```powershell
cd backend_runner
Copy-Item .env.example .env
```

Edita `backend_runner/.env`:

```env
DATABASE_URL=postgresql+asyncpg://postgres.ucsspxcvdqlirvhxuzce:jvP2vFJvgKKygcUJ@aws-1-sa-east-1.pooler.supabase.com:5432/postgres?ssl=require
REDIS_URL=redis://redis:6379
TOOL_REGISTRY_URL=http://tool_registry:8003/
```

Ejemplo de formato:

```env
DATABASE_URL=postgresql+asyncpg://postgres:password@host:5432/postgres
TOOL_REGISTRY_URL=http://tool_registry:8003
```

No subas el archivo `.env` al repositorio.

---

## 4. Levantar el backend y las imágenes Docker

Desde la carpeta `backend_runner`:

```powershell
docker compose up --build -d
```

Este comando:

1. Construye los servicios FastAPI.
2. Levanta Redis.
3. Construye las imágenes de las herramientas.
4. Levanta el API Gateway, Tool Registry y Tool Executor.
5. Ejecuta el seeder para registrar las herramientas en la base de datos.

Para revisar el estado:

```powershell
docker compose ps
```

Para revisar las imágenes creadas:

```powershell
docker image ls
```

También puedes filtrar las imágenes del proyecto:

```powershell
docker image ls "backend_runner-*"
```

### Script de instalación para Windows

La carpeta `backend_runner` incluye `setup.ps1`:

```powershell
.\setup.ps1
```

Este script elimina contenedores, volúmenes e imágenes anteriores de varias herramientas y luego reconstruye el sistema. Úsalo solamente cuando quieras hacer una instalación limpia.

---

## 5. Servicios y puertos

| Servicio | Puerto del equipo | Puerto interno | Documentación |
|---|---:|---:|---|
| API Gateway | `8002` | `8000` | `http://localhost:8002/docs` |
| Tool Registry | `8003` | `8003` | `http://localhost:8003/docs` |
| Tool Executor | `8004` | `8004` | `http://localhost:8004/docs` |
| Redis | `6379` | `6379` | No utiliza Swagger |
| Frontend | `5173` | `5173` | `http://localhost:5173` |

El API Gateway es el punto de entrada recomendado para el frontend y para otros servicios.

---

## 6. Imágenes de herramientas

Docker Compose construye las siguientes imágenes:

| Herramienta | Imagen Docker | Uso principal |
|---|---|---|
| Nmap | `backend_runner-nmap` | Escaneo de puertos y detección de servicios |
| Nuclei | `backend_runner-nuclei` | Detección de vulnerabilidades mediante templates |
| SQLMap | `backend_runner-sqlmap` | Pruebas autorizadas de inyección SQL |
| XSStrike | `backend_runner-xsstrike` | Pruebas autorizadas de vulnerabilidades XSS |
| cURL | `backend_runner-curl` | Peticiones HTTP y revisión de respuestas |
| ls | `backend_runner-ls` | Listado de archivos dentro del contenedor |
| cat | `backend_runner-cat` | Lectura de archivos dentro del contenedor |

Cada herramienta tiene su propio Dockerfile y un archivo `run.py` dentro de:

```text
backend_runner/tools/NOMBRE_HERRAMIENTA/
```

El Tool Executor monta el socket de Docker del equipo para crear contenedores de estas imágenes cuando recibe una tarea.

---

## 7. Registro automático de herramientas

El servicio `seeder` registra automáticamente las herramientas después de que Tool Registry queda disponible.

Para ejecutar nuevamente el seeder:

```powershell
docker compose run --rm seeder
```

Para revisar su salida:

```powershell
docker logs runner-seeder
```

---

## 8. Endpoints principales

### API Gateway — puerto 8002

URL base:

```text
http://localhost:8002
```

#### Estado básico

```http
GET /
```

#### Objetivos y sesiones

```http
POST /objetivos/
POST /sesiones/
```

#### Herramientas

```http
GET  /proxy/herramientas
GET  /proxy/herramientas/para-orquestador
GET  /proxy/herramientas/{nombre}
POST /proxy/herramientas
PUT  /proxy/herramientas/{nombre}
```

#### Versiones

```http
GET  /proxy/herramientas/{nombre}/versiones
GET  /proxy/herramientas/{nombre}/versiones/fallback
POST /proxy/herramientas/{nombre}/versiones
PUT  /proxy/herramientas/{nombre}/versiones/{version}/activar
PUT  /proxy/herramientas/{nombre}/versiones/{version}/marcar-fallida
```

#### Ejecución de herramientas

```http
POST /proxy/ejecutar
GET  /proxy/tareas/{tarea_id}
```

### Tool Registry — puerto 8003

URL base:

```text
http://localhost:8003
```

Endpoints principales:

```http
GET  /herramientas/
GET  /herramientas/para-orquestador
GET  /herramientas/{nombre}
POST /herramientas/
PUT  /herramientas/{nombre}

GET  /herramientas/{nombre}/versiones
GET  /herramientas/{nombre}/versiones/fallback
POST /herramientas/{nombre}/versiones
PUT  /herramientas/{nombre}/versiones/{version}/activar
PUT  /herramientas/{nombre}/versiones/{version}/marcar-fallida
```

### Tool Executor — puerto 8004

URL base:

```text
http://localhost:8004
```

Endpoints principales:

```http
POST /ejecutar/
GET  /ejecutar/tareas/{tarea_id}
```

La documentación completa generada por FastAPI se encuentra en `/docs`.

---

## 9. Probar la API

### Listar herramientas

En PowerShell:

```powershell
Invoke-RestMethod -Method Get `
  -Uri "http://localhost:8002/proxy/herramientas"
```

### Ejecutar Nmap en un objetivo autorizado

```powershell
$body = @{
    herramienta = "nmap"
    params = @{
        objetivo = "scanme.nmap.org"
        tipo_escaneo = "-sV"
        velocidad = 3
        puertos = "80,443"
    }
} | ConvertTo-Json -Depth 5

Invoke-RestMethod -Method Post `
  -Uri "http://localhost:8002/proxy/ejecutar" `
  -ContentType "application/json" `
  -Body $body
```

La respuesta entrega un `tarea_id`.

### Consultar una tarea

```powershell
Invoke-RestMethod -Method Get `
  -Uri "http://localhost:8002/proxy/tareas/ID_TAREA"
```

Reemplaza `ID_TAREA` por el identificador recibido.

---

## 10. Variables de entorno del frontend

En otra terminal:

```powershell
cd frontend
Copy-Item .env.example .env
```

Edita `frontend/.env`:

```env
Configuración real del frontend DANI-ETH
Este archivo NO se sube a git (está en .gitignore)
--- Firebase ---
VITE_FIREBASE_API_KEY=AIzaSyBIqoLNdYs2LifveuFBQOla6Qiu2dSYwpc
VITE_FIREBASE_AUTH_DOMAIN=gestion-f83ec.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=gestion-f83ec
VITE_FIREBASE_STORAGE_BUCKET=gestion-f83ec.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=1080848023191
VITE_FIREBASE_APP_ID=1:1080848023191:web:e682df10221026eeabb3d2

--- Backend API ---
VITE_API_URL=http://localhost:8002/
```

Es importante utilizar el puerto `8002`, porque corresponde al API Gateway publicado por Docker Compose.

El frontend inicializa Firebase, por lo que las variables `VITE_FIREBASE_*` deben contener la configuración de un proyecto válido.

---

## 11. Levantar el frontend con Node.js

Desde `frontend`:

```powershell
npm install
npm run dev
```

Abre:

```text
http://localhost:5173
```

Para detener el frontend, presiona:

```text
Ctrl + C
```

---

## 12. Levantar el frontend con Docker

El frontend tiene su propio Dockerfile, aunque actualmente no está incluido como servicio dentro del `docker-compose.yml` de `backend_runner`.

Desde la carpeta `frontend`:

```powershell
docker build -t danieth-frontend .
docker run --rm -p 5173:5173 --env-file .env danieth-frontend
```

Abre:

```text
http://localhost:5173
```

---

## 13. Logs

Todos los servicios:

```powershell
cd backend_runner
docker compose logs -f
```

Servicios específicos:

```powershell
docker logs -f runner-api-gateway
docker logs -f runner-tool-registry
docker logs -f runner-tool-executor
docker logs -f runner-seeder
docker logs -f runner-redis
```

---

## 14. Detener el sistema

Desde `backend_runner`:

```powershell
docker compose down
```

Para eliminar también los volúmenes administrados por Docker Compose:

```powershell
docker compose down --volumes
```

Este comando no elimina la información almacenada en una base PostgreSQL externa.

---

## 15. Reconstruir el proyecto

Cuando cambies código, dependencias o Dockerfiles:

```powershell
docker compose down
docker compose up --build -d
```

Para reconstruir únicamente un servicio:

```powershell
docker compose build api_gateway
docker compose up -d api_gateway
```

Cambia `api_gateway` por `tool_registry` o `tool_executor` según corresponda.

---

## 16. Problemas conocidos de esta rama

### Puerto del frontend

El archivo `.env.example` original del frontend utiliza:

```env
VITE_API_URL=http://localhost:8000
```

Para trabajar con el `docker-compose.yml` actual debe cambiarse a:

```env
VITE_API_URL=http://localhost:8002
```

### Listado general de tareas

El API Gateway contiene una ruta `GET /proxy/tareas`, pero el Tool Executor de esta rama solamente expone la consulta de una tarea individual:

```http
GET /ejecutar/tareas/{tarea_id}
```

Por lo tanto, el listado general de tareas necesita implementar el endpoint correspondiente en Tool Executor antes de utilizarse.

### Funciones adicionales del frontend

El frontend contiene llamadas a rutas como:

```text
/campaign/*
/api/v1/teams
/api/v1/assets
```

Esas rutas no forman parte de los tres servicios FastAPI incluidos actualmente en `backend_runner`. Las pantallas que dependan de ellas necesitarán el backend correspondiente o una adaptación para trabajar únicamente con los endpoints `/proxy`.

---

## 17. Comandos rápidos

### Backend

```powershell
cd backend_runner
Copy-Item .env.example .env
docker compose up --build -d
docker compose ps
```

### Frontend

```powershell
cd frontend
Copy-Item .env.example .env
npm install
npm run dev
```

### URLs

```text
Frontend:      http://localhost:5173
API Gateway:   http://localhost:8002/docs
Tool Registry: http://localhost:8003/docs
Tool Executor: http://localhost:8004/docs
```
