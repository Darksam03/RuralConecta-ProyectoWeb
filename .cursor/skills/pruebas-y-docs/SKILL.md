---
name: pruebas-y-docs
description: Pruebas APITestCase y sincronización de docs/ con el código. Usar al cambiar filtros de la API, tests.py, README, o archivos en docs/ (API, backend, frontend, despliegue, evidencias).
---

# Pruebas y documentación

## Tests backend

Archivo: `backend/apps/services/tests.py`.

Estilo actual: `django.test.TestCase` + `APIClient` (no hace falta `APITestCase` si se replica el patrón existente).

`setUp` crea municipios (p. ej. Andes, Amagá), categorías y servicios aislados por municipio.

Cobertura mínima que no se debe romper:

- Filtrar `/api/servicios/?municipio={id}` → solo ese municipio; objetos anidados `item['municipio']['id']`.
- Filtrar por nombre (`?municipio=Andes`) e `iexact` con tildes (`Amagá`).
- Aislamiento: servicios de un municipio no aparecen en el otro.

Al cambiar filtros (categoría, combinación), añadir tests del mismo estilo: crear fixtures, `GET`, `assertEqual` status 200, inspeccionar JSON.

Ejecutar:

```bash
cd backend
python manage.py test
```

No hay suite automatizada de frontend; validar a mano o con el navegador: carga, vacío, error, filtros, detalle, menú móvil.

## Documentación que debe coincidir con el código

| Si cambias | Actualiza |
|---|---|
| Endpoints, JSON, filtros | `docs/api/especificacion-api.md`, README tabla API |
| Modelos | `docs/base-datos/modelo-datos.md` |
| Estructura Django | `docs/backend/backend.md`, `docs/arquitectura/estructura-backend.md` |
| Páginas/JS | `docs/frontend/frontend.md`, `docs/arquitectura/estructura-frontend.md` |
| Render, env, build | `docs/despliegue/despliegue.md` |
| Alcance/requisitos | `docs/arquitectura/especificacion-tecnica.md` |
| Evidencias de UI | `docs/evidencias/evidencias.md` |

La especificación API aún menciona `/api/v1/` en diagramas históricos; **las URLs reales son `/api/`** (sin v1). No reintroducir `/api/v1/` en código.

README es la fuente de instalación local (venv, `.env`, migrate, seed, Live Server 5500).

No reescribir docs completas por un cambio menor: actualizar solo las secciones afectadas.
