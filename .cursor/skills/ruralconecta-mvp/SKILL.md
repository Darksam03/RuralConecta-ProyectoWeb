---
name: ruralconecta-mvp
description: Guarda el alcance del MVP RuralConecta, el stack desacoplado y lo que no se debe introducir. Usar al añadir features, cambiar arquitectura, stack, routing o cuando el usuario pida nuevas funcionalidades, IA, auth, React, FastAPI o app móvil.
---

# RuralConecta — Guardarraíles del MVP

Plataforma web para consultar servicios y trámites rurales en municipios de Antioquia. Arquitectura **API REST desacoplada**: frontend estático + Django/DRF + PostgreSQL.

## Stack obligatorio

| Capa | Tecnología |
|---|---|
| Frontend | HTML5 semántico, CSS3, JavaScript Vanilla (Fetch). Sin React, Vue, Angular, bundlers ni JSP. |
| Backend | Python 3.10+, Django 6.x, DRF, Django ORM. Sin FastAPI, Pydantic ni SQLAlchemy. |
| Datos | PostgreSQL. Conexión vía `DATABASE_URL` y `dj-database-url`. |
| Despliegue | Render: Web Service (Gunicorn + WhiteNoise) + Static Site. |

Una sola app Django de dominio: `apps.services` (modelos Municipio, Categoria, Servicio).

## Flujo de usuario (máximo 3 interacciones)

`index.html` → `municipios.html` → `categorias.html` (opcional) → `servicios.html?municipio=&categoria=` → `servicio-detalle.html?id=`

## Dentro del alcance

- Catálogos GET de municipios, categorías y servicios.
- Filtros de servicios por municipio y/o categoría (ID o nombre).
- Ficha de servicio: nombre, descripción, municipio, dirección, horarios, requisitos, contacto.
- Django Admin para gestión de datos.
- UI en **español**, ligera, responsive, accesible (ARIA en menú).

## Fuera del alcance (no implementar salvo pedido explícito y cambio de alcance)

Pasarelas de pago, sistemas clínicos, agendamiento real, integraciones gubernamentales, chat/WebSockets, IA, app nativa, auth multi-rol avanzada.

## Idioma y tono

- UI y copy en español (Colombia).
- Nombres de archivos y código en español donde el proyecto ya lo hace (`categorias.html`, `servicios.js`).
- Commits semánticos y descriptivos.

## Antes de ampliar

1. Confirmar que cabe en el MVP o documentar el cambio de alcance.
2. No mezclar capas: HTML estructura, CSS estilo, JS comportamiento, Django/DRF negocio, PostgreSQL persistencia.
3. No duplicar lógica entre módulos JS; extraer solo si ya existe el mismo patrón en 3+ archivos.
