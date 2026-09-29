---
name: frontend-vanilla-ruralconecta
description: Patrones del frontend estático HTML/CSS/JS Vanilla de RuralConecta (páginas, Fetch, XSS, estados vacíos, CSS tokens, ARIA). Usar al editar frontend/, HTML, styles.css, módulos JS, UI, responsive o consumo de la API.
---

# Frontend Vanilla — RuralConecta

## Páginas y scripts

| Página | Script | Rol |
|---|---|---|
| `index.html` | `js/main.js` | Landing + nav |
| `municipios.html` | `main.js` + `municipios.js` | Catálogo → `servicios.html?municipio=ID` |
| `categorias.html` | `main.js` + `categorias.js` | Catálogo → `servicios.html?categoria=ID` |
| `servicios.html` | `main.js` + `servicios.js` | Lista filtrada, agrupa por categoría |
| `servicio-detalle.html` | `main.js` + `servicio-detalle.js` | Ficha por `?id=` |

Estilos únicos: `css/styles.css`. No crear hojas paralelas salvo pedido explícito.

## Cabecera compartida

Toda página debe mantener:

- `lang="es"`, viewport, descripción.
- Header con logo, `#menu-toggle` (`aria-expanded`, `aria-controls="site-nav"`), nav Inicio / Municipios / Categorías / Servicios.
- `main.js` con `defer` (menú móvil + header `.scrolled`).
- `aria-current="page"` en el enlace activo.

## Consumo de API

Cada módulo de datos define `getApiBaseUrl()` que hoy apunta a producción:

`https://ruralconecta-backend.onrender.com/api`

Patrón:

1. `fetch` + comprobar `response.ok`.
2. Parse JSON; lista = `Array.isArray(data) ? data : (data.results || [])`.
3. Estados: carga, vacío, error de red.
4. Query params en servicios: `?municipio=` y opcional `&categoria=`.
5. Detalle: `GET /servicios/{id}/`. 404 → mensaje claro.

Si se añade entorno local, centralizar la URL (hoy está duplicada en cada JS). No introducir Axios ni frameworks.

## XSS

Cualquier dato de API interpolado en `innerHTML` debe pasar por `escapeHtml()`. Preferir `textContent` cuando el nodo ya existe (como en detalle).

```javascript
function escapeHtml(str) {
  if (!str) return '';
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#039;');
}
```

## UI de listados

- Tarjetas: `article` + `role="listitem"`; grillas con `role="list"`.
- Clases existentes: `municipio-card`, `categoria-card`, `servicio-card`, `btn btn-outline-primary`, `empty-state`.
- Estados vacíos con `.empty-state` / `.empty-state-title` / `.empty-state-desc`.
- Enlaces de detalle: `servicio-detalle.html?id=${id}`.

## CSS

Usar tokens de `:root` (`--color-primary`, `--color-accent`, `--spacing-*`, `--radius-*`). No hardcodear verdes/ocre nuevos si ya hay variable.

Breakpoints reales en `styles.css`:

- `max-width: 1023px`
- `max-width: 767px` (menú hamburguesa; `main.js` cierra menú a `>= 768`)
- `max-width: 480px` y `360px`

Verificar desktop y móvil si cambia layout. Flujo real: click, filtros, detalle — no solo captura.

## Copy

Español claro, orientado a usuarios rurales. No añadir frameworks CSS (Bootstrap, Tailwind) al MVP.
