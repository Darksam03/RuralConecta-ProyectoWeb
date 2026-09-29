---
name: modelo-datos-seed
description: Modelo relacional Municipio-Categoria-Servicio, Django Admin y comando seed_data. Usar al cambiar models.py, migraciones, seed_data.py, catálogo de municipios/categorías, datos de prueba o el panel /admin/.
---

# Modelo de datos y semilla

## Relación

```text
Municipio (1) ── (N) Servicio (N) ── (1) Categoria
```

FK con `on_delete=CASCADE` y `related_name='servicios'`.

## Campos

**Municipio:** `nombre` (único, max 100), `subregion` (max 100). Ordering: `nombre`.

**Categoria:** `nombre` (único), `descripcion` (Text, blank), `icono` (Char, blank). El frontend usa `nombre` para emojis; `icono` es slug (`salud`, etc.).

**Servicio:** FKs + `nombre`, `descripcion`, `direccion`, `horarios`, `requisitos`, `contacto`.

No añadir campos al JSON público sin actualizar serializador, frontend de detalle/listado y `docs/base-datos/modelo-datos.md`.

## Admin

- Municipio: `list_display` id/nombre/subregion; search nombre/subregion.
- Categoria: id/nombre/icono; search nombre/descripcion.
- Servicio: id/nombre/municipio/categoria; `list_filter` municipio y categoria; search nombre/descripcion/direccion/contacto.

## `seed_data`

Comando: `python manage.py seed_data` (`apps/services/management/commands/seed_data.py`).

Usa `get_or_create` por `nombre` en municipios y categorías (idempotente). Municipios iniciales del Suroeste: Jardín, Andes, Amagá, Betania, Támesis, Jericó, Urrao.

Categorías del MVP: Salud, Educación, Transporte, Servicios públicos, Apoyos sociales.

Al sembrar servicios, reutilizar las instancias creadas; no duplicar si el comando se reejecuta (revisar si el create de servicios no es idempotente y no romper datos de producción al “arreglarlo” sin acuerdo).

## Dominio

Textos de servicios: contexto rural antioqueño (veredas, cabecera, horarios reales-tipo, contactos de ejemplo). No inventar integraciones con entidades gubernamentales reales como si fueran oficiales.

## Migraciones

Tras cambiar modelos, generar migración en `apps/services/migrations/`. No editar a mano migraciones ya aplicadas en Render salvo procedimiento explícito de despliegue.
