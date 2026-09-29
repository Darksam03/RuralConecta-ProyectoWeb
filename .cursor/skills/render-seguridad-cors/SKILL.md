---
name: render-seguridad-cors
description: Despliegue en Render, variables de entorno, CORS, secretos y hardening de Django. Usar al tocar settings.py, build.sh, requirements.txt, .env, CORS, DEBUG, ALLOWED_HOSTS o el despliegue backend/frontend.
---

# Render, entorno y seguridad

## Servicios de producción

| Servicio | Tipo | URL |
|---|---|---|
| Backend | Web Service | https://ruralconecta-backend.onrender.com |
| Frontend | Static Site | https://ruralconecta-frontend.onrender.com |
| Admin | | https://ruralconecta-backend.onrender.com/admin/ |
| API | | https://ruralconecta-backend.onrender.com/api/ |

Root estático del frontend: carpeta `frontend/`.

## Build backend

`backend/build.sh` (bash, `set -o errexit`):

1. Upgrade pip  
2. `pip install -r requirements.txt`  
3. `collectstatic --no-input`  
4. `migrate`

Start command típico: Gunicorn sobre `config.wsgi`. No quitar WhiteNoise.

Pin de dependencias en `backend/requirements.txt`. Cualquier paquete nuevo va ahí con versión.

## Variables de entorno

| Variable | Uso |
|---|---|
| `DJANGO_SECRET_KEY` | `SECRET_KEY` |
| `DEBUG` | `True`/`False` (string; se compara `.lower() == 'true'`) |
| `ALLOWED_HOSTS` | lista separada por comas |
| `DATABASE_URL` | PostgreSQL (`dj_database_url.config`) |

`.env` local está en `.gitignore`. Nunca commitear secretos, `credentials.json` ni dumps con contraseñas.

## CORS

Orígenes explícitos en `CORS_ALLOWED_ORIGINS`. El frontend de producción y Live Server 5500 ya están. Un dominio nuevo de frontend **debe** añadirse o las peticiones fallarán.

## Hardening cuando `DEBUG=False`

SSL redirect, HSTS (1 año + subdomains + preload), cookies de sesión/CSRF secure, `SECURE_PROXY_SSL_HEADER` para Render.

No activar `DEBUG=True` en el Web Service de producción.

## Frontend vs backend

El JS puede apuntar al API de Render aunque el HTML se abra en local: CORS debe incluir el origen local. Si se trabaja 100% local, el backend en `:8000` y el origen del Live Server deben coincidir con CORS.

## XSS / SQLi (recordatorio)

ORM en backend; `escapeHtml` / `textContent` en frontend. No interpolar JSON crudo en HTML.
