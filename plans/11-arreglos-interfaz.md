# Plan 11: arreglos de interfaz y accesibilidad

Estado: implementado (2026-12-22), con la opción A del punto 1; `pnpm build` pasa.
Falta la revisión en pantalla. No necesitaba datos de Iasi, salvo
la decisión del punto 1.

Los puntos marcados (*) salen de leer el código: confirmarlos en pantalla.

## 1. Cuatro tarjetas en una grilla de tres (*)

"Trabajos destacados" (`src/components/SelectedWork.astro:26`) usa `col-lg-4`.
Desde que se sumó el portal hay cuatro destacados, así que el cuarto cae solo
en una segunda fila. El 2026-11-07 se había decidido mostrar tres
([plan-paginas-archivo.md](plan-paginas-archivo.md)).

**Decisión de Iasi:**

- **A (recomendada): volver a tres.** El portal reemplaza a Anviz Cloud Sync:
  es su continuación y ya enlaza a ese caso. En `projects.json`, pasar
  `anviz-cloud-sync` a `"featured": false`. Conserva su `card`, su página y su
  lugar en `/projects/`, igual que AxieCon.
- **B: dejar cuatro en 2×2.** Usar `col-md-6` cuando son cuatro, como hace
  `Writing.astro:30` con dos. Dos filas con foto no entran en una pantalla y
  rompen la idea de "una sección, una pantalla".

## 2. Menú cortado en celulares apaisados (*)

El menú abierto (`.navbar-collapse`, `src/components/Navbar.astro:339`) cuelga
de una barra fija y no tiene alto máximo. Con ocho enlaces no entra en una
pantalla de unos 375px de alto, y "Hablemos" queda fuera de alcance.

Agregar a esa regla:

```css
max-height: calc(100vh - var(--navbar-height));
max-height: calc(100dvh - var(--navbar-height));
overflow-y: auto;
overscroll-behavior: contain;
```

## 3. Descripciones cortadas en las tarjetas (*)

`.project-card__text` corta a cinco líneas (`src/components/ProjectCard.astro:157`),
unos 185 caracteres en escritorio. Se pasan el portal, Anviz, y MUBA e
Interlaced en español. Acortar en `projects.json`; no subir el límite de líneas.

| Proyecto | Campo | Texto nuevo |
|---|---|---|
| personnel-portal | `description.en` | A company portal that grew out of an access-clock dashboard: people records, onboarding, permissions and hours in one place, with every change logged. |
| | `description.es` | Portal de empresa que nació del panel de un reloj de accesos: fichas, onboarding, permisos y horas en un solo lugar, con cada cambio registrado. |
| anviz-cloud-sync | `description.en` | Took a LAN-only access-control clock to the cloud at zero monthly cost, with a from-scratch protocol client and an auditable edit history. |
| | `description.es` | Llevé a la nube un reloj de accesos que solo hablaba por red local, a costo mensual cero: protocolo implementado desde cero e historial auditable. |
| muba | `card.description.es` | Definí el alcance y lideré el delivery asistido por IA de una plataforma multi-tenant para geriátricos: legajos, facturación y enfermería. |
| interlaced-onboarding-automation | `card.description.es` | Automaticé la creación de usuarios desde el ticket de soporte: cuenta en Google Workspace, avisos, reintentos automáticos y escalada a una persona. |

Todos tienen 150 caracteres o menos.

## 4. Falta `<main>` en artículos y casos de estudio

`src/layouts/LongformLayout.astro:95` usa
`<article class="longform" id="main-content">` sin `<main>`. Envolverlo:

```astro
<main id="main-content">
  <article class="longform">…</article>
</main>
```

El `id` pasa al `<main>`, así "Saltar al contenido" funciona igual que en el
resto del sitio. El CSS de `.longform` no cambia.

## 5. Contraste (mínimo 4,5:1 para texto)

| Dónde | Hoy | Cambio | Queda |
|---|---|---|---|
| Filtro activo, tema oscuro (`global.css:533`) | 2,84 | Token nuevo `--color-on-accent`: `#fff` en claro, `#0e1116` en oscuro | 6,65 |
| Iniciales de testimonios (`TestimonialCard.astro:80`) | 2,84 | El mismo token | 6,65 |
| Redes del footer al pasar el mouse (`CustomFooter.astro:119`) | 2,84 | `color: var(--color-footer-bg)` | 5,95 |
| Texto legal del footer (`CustomFooter.astro:131`) | 4,43 | Opacidad de `0.45` a `0.55` | 5,95 |
| Etiqueta apagada de los switches (`Navbar.astro:253`) | 4,40 | Opacidad de `0.45` a `0.55` | 5,88 |
| Texto gris sobre fondo claro (`global.css:27`) | 4,45 | `#6c757d` a `#667079` | 4,79 |
| Fin del degradado de Ingeniería (`global.css:62`) | 4,32 | `#00897b` a `#00796b` | 5,32 |

El gris nuevo no alcanza a los `.text-muted` del tema claro: ese color lo pone
Bootstrap. Quitar el prefijo `[data-theme="dark"]` de la regla
`.text-muted` (`global.css:108`) para que los dos temas usen el token.

## 6. Filtros de los archivos

`src/utils/archiveFilter.ts:46` cancela todos los clics, así que Ctrl+clic no
abre otra pestaña. Antes del `preventDefault()`:

```ts
if (e.metaKey || e.ctrlKey || e.shiftKey || e.altKey || e.button !== 0) return;
```

Corregir también los comentarios que dicen que funciona sin JavaScript
(`archiveFilter.ts:3`, `BlogIndexPage.astro:26`, `ProjectsIndexPage.astro:25`):
sin JavaScript el enlace abre la lista completa, sin filtrar.

## 7. Menores

- **404:** "Casos de estudio" lleva a `/#work` (`NotFoundPage.astro:35`).
  Apuntarlo a `localePath(lang, '/projects/')` con el texto
  `t('projects.heading')`, y borrar `notFound.caseStudies` de `en.json` y
  `es.json` (las dos, o falla el build).
- **Testimonios:** `<figure role="listitem">` no es un rol válido para un
  `figure` con `figcaption`. Pasar a `<ul>` y `<li>` con la figura adentro, y
  ajustar los selectores de `Testimonials.astro`: el carrusel de celulares
  apunta a `> .quote`.
- **Copiar email:** dos clics seguidos borran el segundo aviso antes de tiempo
  (`Contact.astro:279`). Guardar el temporizador y cancelarlo en cada clic.
- **README:**
  - Línea 79: el `enum` de categorías se arma desde `BLOG_CATEGORIES`; no hay
    nada que sincronizar a mano.
  - Línea 119: el menú ya no cambia a categorías del blog.
  - Línea 148: `portfolio.ts` no existe; valida `src/content.config.ts`.
  - Línea 161: actualizar los enlaces de la página 404.

## Listo cuando

- "Trabajos destacados" no deja una tarjeta sola en escritorio.
- Ninguna tarjeta termina en "…", en ninguno de los dos idiomas.
- En un celular apaisado (812×375) se llega a "Hablemos".
- Cada página tiene un solo `<main>`.
- `pnpm build` pasa.

La revisión en pantalla (escritorio, celular y celular apaisado; claro y
oscuro; EN y ES) se hace al final y con permiso de Iasi para abrir el navegador.
