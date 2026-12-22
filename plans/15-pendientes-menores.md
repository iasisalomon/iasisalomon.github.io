# Plan 15: pendientes menores

Estado: hecho (2026-12-22), con la opción A en el punto 2; pnpm build pasa.

## 1. Textos

### Toolbox: un solo tiempo verbal

En "Cómo lo encaré", el primer punto quedó en presente y el segundo en pasado.
Pasar el primero a pasado en
`src/data/caseStudies/{en,es}/challenge-toolbox.md:19`. El punto de Docker
describe cómo está armado y puede seguir en presente.

- **ES:** "**Backend (Node.js)**: descargué cada CSV de la API externa, descarté
  las líneas mal formadas y las descargas fallidas, y entregué los datos limpios
  en JSON, con un filtro opcional por nombre de archivo. Testeado con Mocha y
  Chai."
- **EN:** "**Back end (Node.js)** — downloaded each CSV from the external API,
  discarded malformed lines and failed downloads, and served the clean data as
  JSON, with an optional filter by file name. Tested with Mocha and Chai."

### "Sobre mí" en español

`about.proofEngineering`, `src/i18n/es.json:43`. El inglés no cambia.

- **Ahora:** "Ingeniería práctica: deploys privados, y desafíos técnicos y
  proyectos de práctica con código que podés abrir."
- **Nuevo:** "Ingeniería práctica: deploys privados, y también desafíos técnicos
  y proyectos de práctica con código que podés abrir."

### AxieCon: el "—" de la Stadium Series

`src/data/caseStudies/{en,es}/axiecon-barcelona.md:73`, columna Campeón. Un guion
solo parece un error de carga. Poner "Not recorded" / "Sin dato", o el nombre si
Iasi lo consigue (está anotado en [content-needed.md](content-needed.md)).

### Borrador del post de delivery

`plans/draft-delivery-post.md:48-49` habla de "client onboarding", pero los 30
minutos son por usuario nuevo.

- **Ahora:** "Each new client onboarding took an estimated **30 minutes of manual
  work**"
- **Nuevo:** "Onboarding each new user took an estimated **30 minutes of manual
  work**"

## 2. Descripciones cortas para buscadores

**Problema.** La meta description de un caso de estudio sale de `outcome`, que es
también el resumen visible (`src/views/CaseStudyPage.astro:61-62`). Tienen entre
151 y 252 caracteres, y Google suele cortar cerca de los 155.

**Decisión de Iasi: el campo nuevo.** Cambia la estructura de los datos.

- **A (recomendada):** campo opcional `metaDescription` en los casos de estudio.
  El resumen visible queda como está.
- **B:** acortar `outcome`. No agrega campos, pero el resumen de la página pierde
  detalle.

Con la opción A:

1. `src/content.config.ts:58`: agregar `metaDescription: z.string().max(160).optional()`.
   Con el máximo, un texto largo falla en el build.
2. `src/views/CaseStudyPage.astro:61`:
   `description={entry.data.metaDescription ?? entry.data.outcome ?? project.description}`.
3. `README.md:83`: sumar `metaDescription` a la lista de frontmatter opcional.
4. Agregar el campo en los archivos de la tabla.

| Archivo | Texto | Largo |
|---|---|---|
| `en/anviz-cloud-sync` | How a LAN-only Anviz access clock was synced to the cloud at zero monthly cost, with hours per person and an auditable history of every correction. | 147 |
| `es/anviz-cloud-sync` | Cómo un reloj de accesos Anviz pasó de la red local a la nube a costo mensual cero, con horas por persona y un historial auditable de cada corrección. | 150 |
| `en/personnel-portal` | A company portal built around the person: records, onboarding, permissions and hours, on Vue, Cloudflare Workers and Supabase, with every change logged. | 152 |
| `es/personnel-portal` | Un portal de empresa centrado en la persona: ficha, onboarding, permisos y horas, con Vue, Cloudflare Workers y Supabase, y cada cambio registrado. | 147 |
| `en/muba` | Leading AI-assisted delivery of a multi-tenant platform for nursing homes: scope, architecture, reviews and more than 1,600 automated API tests. | 144 |
| `es/muba` | Delivery asistido por IA de una plataforma multi-tenant para geriátricos: alcance, arquitectura, revisiones y más de 1.600 tests automatizados. | 143 |
| `en/interlaced-onboarding-automation` | User onboarding automated from support ticket to Google Workspace account, with retries and human escalation: about 30 minutes saved per new user. | 146 |
| `es/interlaced-onboarding-automation` | Alta de usuarios automatizada, del ticket de soporte a la cuenta de Google Workspace, con reintentos y escalada: unos 30 minutos menos por usuario. | 147 |
| `en/axiecon-barcelona` | Hosting and producing AxieCon Barcelona, Sky Mavis' first global conference: sold out, 1,000+ attendees and a $1M esports prize pool. | 133 |
| `es/axiecon-barcelona` | Conducción y producción de AxieCon Barcelona, la primera conferencia global de Sky Mavis: entradas agotadas, más de 1.000 asistentes y US$1M en premios. | 152 |
| `es/calliv` | Herramienta web que convierte la lectura de una placa de laboratorio en una curva de calibración ajustada. Dos versiones: Vue y Nuxt con Vuex. | 142 |
| `en/challenge-toolbox` | A containerized full-stack app that downloads CSV files from an external API, cleans them on the server and shows them in a React interface. | 140 |
| `es/challenge-toolbox` | Aplicación full-stack en contenedores que descarga archivos CSV de una API externa, los limpia en el servidor y los muestra en una interfaz en React. | 149 |

`en/calliv` ya tiene 151 y no necesita el campo.

La home en español también se pasa (192). Con A o con B, cambiar
`site.description` en `src/i18n/es.json:4`, que además usa el RSS:

> Technical Delivery Manager con más de 5 años en equipos remotos de tecnología.
> Delivery, automatización e IA. Rosario, Argentina; horario de EE. UU.

Son 148 caracteres.

## 3. Orden de títulos en `/projects/`

La página pasa de `h1` a `h3`, porque las tarjetas usan siempre `h3`. En la home
está bien: ahí cuelgan de un `h2`.

- `src/components/ProjectCard.astro`: prop opcional para el nivel, con `h3` por
  defecto.

  ```astro
  type Props = ProjectCardProps & { heading?: 'h2' | 'h3' };

  const { heading: Heading = 'h3', title, /* … */ } = Astro.props;
  ```

  Reemplazar `<h3 class="project-card__title">` y su cierre (líneas 33-36) por
  `<Heading class="project-card__title">`.
- `src/views/ProjectsIndexPage.astro:57`: pasar `heading="h2"`.
- No hace falta CSS: `.project-card__title` (línea 121) ya fija tamaño y márgenes,
  y Bootstrap usa el mismo peso e interlineado para `h2` y `h3`.

## Listo cuando

- Toolbox no mezcla tiempos verbales y la tabla de AxieCon no tiene un "—".
- Ninguna meta description pasa de 160 caracteres.
- `/projects/` y `/es/projects/` van de `h1` a `h2`, y las tarjetas se ven igual.
- Los textos nuevos están en los dos idiomas, donde corresponde.
