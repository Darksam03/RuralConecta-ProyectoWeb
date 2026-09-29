---
name: django-drf-servicios
description: Convenciones de la API REST Django/DRF de RuralConecta (ViewSets, serializadores anidados, filtros por ID o nombre). Usar al editar models, serializers, views, urls, admin, endpoints /api/, CORS o settings del backend.
---

# API Django / DRF — `apps.services`

## Ubicación

- Proyecto Django: `backend/` (módulo `config`).
- App: `backend/apps/services/`.
- API montada en `path('api/', include('apps.services.urls'))`.
- Router: `DefaultRouter` en `apps/services/urls.py`.

## Endpoints actuales

| Recurso | Rutas |
|---|---|
| Municipios | `GET/POST /api/municipios/`, `GET/PUT/PATCH/DELETE /api/municipios/{id}/` |
| Categorías | `GET/POST /api/categorias/`, detalle por id |
| Servicios | `GET/POST /api/servicios/`, detalle por id |

El frontend del MVP solo consume **GET**. No romper el contrato JSON de lectura.

## Serializador de Servicio

En **lectura**, `municipio` y `categoria` van **anidados** (objetos con `id`, `nombre`, etc.).

En **escritura**, usar `municipio_id` y `categoria_id` (`PrimaryKeyRelatedField`, `write_only`, `source` al FK).

No sustituir los anidados por IDs planos en GET: el JS espera `servicio.municipio.nombre` y `servicio.categoria.nombre`.

## Filtros en `ServicioViewSet.get_queryset`

Query params: `municipio`, `categoria`.

- Si el valor es dígitos → filtrar por FK id (`municipio_id` / `categoria_id`).
- Si no → `nombre__iexact` (case-insensitive).
- Se pueden combinar ambos params.

Usar `select_related('municipio', 'categoria')`. `pagination_class = None` en servicios (el frontend trata lista o `results`).

## Cómo añadir un campo o recurso

1. Modelo + migración (`python manage.py makemigrations` / `migrate`).
2. Serializers (anidar si el frontend lo necesita).
3. ViewSet + registro en el router si es recurso nuevo.
4. Admin (`list_display` / `search_fields` / `list_filter`).
5. Tests en `apps/services/tests.py`.
6. Actualizar `docs/api/especificacion-api.md` y, si aplica, `docs/base-datos/modelo-datos.md`.

## ORM y seguridad

Consultas solo con ORM (nunca SQL crudo con input de usuario). Validación vía serializadores DRF.

## Settings relevantes

- Apps: `corsheaders`, `rest_framework`, `django_filters`, `apps.services`.
- `CorsMiddleware` primero. `WhiteNoise` después de `SecurityMiddleware`.
- Secretos solo por env: `DJANGO_SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `DATABASE_URL`.
- Si `DEBUG=False`: SSL redirect, HSTS, cookies secure, `SECURE_PROXY_SSL_HEADER`.

CORS permitidos hoy: `http://localhost:5500`, `http://127.0.0.1:5500`, `https://ruralconecta-frontend.onrender.com`. Al añadir origen de frontend, actualizar `CORS_ALLOWED_ORIGINS`.

## Comandos locales

Desde `backend/` con venv activo:

```bash
python manage.py migrate
python manage.py seed_data
python manage.py runserver
python manage.py test
```

API local: `http://127.0.0.1:8000/api/`.
