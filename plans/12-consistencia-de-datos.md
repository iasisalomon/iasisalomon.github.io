# Plan 12: datos que se contradicen

Estado: hecho (2026-12-22). Respuestas de Iasi: los 30 minutos son por usuario
nuevo; BYOD presencial fueron 200; se quitó el resultado de la Stadium Series de
la columna "Champion"; en MUBA se sacó la duración. Falta la revisión en pantalla.

Regla: no inventar ni estimar. Si un dato no se puede confirmar, se saca.

## Se puede hacer ya

### 1. "Tres casos de estudio" en "Sobre mí"

`about.proofWork` (línea 42 de `src/i18n/en.json` y `es.json`) cuenta tres
casos y la home muestra cuatro. Sacar el número, para que no vuelva a quedar
viejo, y nombrar los que queden destacados. Con la opción A del
[plan 11](11-arreglos-interfaz.md):

- EN: "Case studies with results: a company portal that grew out of an
  access-control clock, an AI-assisted platform for nursing homes, and
  onboarding automation that saves ~{minutes} minutes per onboarding."
- ES: "Casos de estudio con resultados: un portal de empresa que nació de un
  reloj de accesos, una plataforma con IA para geriátricos y una automatización
  que ahorra ~{minutes} minutos por onboarding."

En la línea 43, `proofEngineering` promete "deployments… with code you can
open", pero "Self-hosted deployments" no tiene repositorio. Cambiar a:

- EN: "Hands-on engineering: private deployments, plus technical challenges and
  practice projects with code you can open."
- ES: "Ingeniería práctica: deploys privados, y desafíos técnicos y proyectos de
  práctica con código que podés abrir."

### 2. Toolbox: el texto promete más que el repo

El repositorio está enlazado desde la página, así que cualquiera lo puede
comparar (revisado el 2026-12-22).

| Dice (`challenge-toolbox.md`, líneas 19 y 21) | En el repo |
|---|---|
| La transformación está aislada y se puede testear sin depender del transporte | `getAndTransformFiles` descarga, escribe a disco y transforma en una sola función; los tests llaman a la API externa |
| Empezar a trabajar es un solo comando | Hay un `docker-compose.yml` en `api/` y otro en `frontend/` |

Texto nuevo, en inglés:

- "**Back end (Node.js)** — downloads each CSV from the external API, discards
  malformed lines and failed downloads, and serves the clean data as JSON, with
  an optional filter by file name. Tested with Mocha and Chai."
- "**DevOps (Docker)** — the API and the front end each have their own Docker
  setup, so either one starts with a single command."

En español:

- "**Backend (Node.js)**: descarga cada CSV de la API externa, descarta las
  líneas mal formadas y las descargas fallidas, y entrega los datos limpios en
  JSON, con un filtro opcional por nombre de archivo. Testeado con Mocha y Chai."
- "**DevOps (Docker)**: la API y el frontend tienen cada uno su configuración de
  Docker, así que cualquiera de los dos arranca con un solo comando."

En "What it demonstrates" / "Qué demuestra", sacar el ítem sobre separar
transporte, transformación y presentación. La alternativa es refactorizar el
repo para que el texto sea cierto.

## Espera respuestas

### 3. MUBA: "about eight months"

`muba.md:41` dice unos ocho meses, pero el proyecto figura "Feb 2026 – present"
y ya pasaron más de diez.

- **Hace falta:** commits y tests de hoy, o la fecha en la que se contaron.
- **Cambio:** poner la fecha del corte ("as of December 2026" / "a diciembre de
  2026") en lugar de una duración. Si cambian los tests, actualizar también las
  líneas 4 y 40, en los dos idiomas.

### 4. AxieCon: asistentes, jugadores y un campeón que falta

`axiecon-barcelona.md`, en los dos idiomas:

- La línea 61 dice "más de 1.000 personas" en total; las líneas 72 y 77, 2.000
  jugadores presenciales en el torneo BYOD, que era solo para quienes tenían
  entrada. No pueden ser ciertas las dos.
- La línea 73 pone el 2.º y el 3.er puesto de la Stadium Series en la columna
  "Champion".

- **Hace falta:** el número real de asistentes y de jugadores BYOD, con fuente
  si existe, y quién ganó la Stadium Series.
- **Cambio:** si no aparece el ganador, escribir "Winner not listed; 2nd and
  3rd: YGG Elite" o renombrar la columna a "Results" / "Resultados".
- El "1,000+" también está en `projects.json` y en la línea 4: cambiarlo en
  todos los lugares a la vez.

### 5. Interlaced: ¿30 minutos por qué?

| Lugar | Unidad |
|---|---|
| `about.proofWork` | por contratación ("every hire") |
| `experience.json:43`, hero, tarjeta | por onboarding |
| Caso de estudio, línea 9 | por cliente nuevo |
| Caso de estudio, el flujo | crea la cuenta de **un usuario** nuevo |

- **Hace falta:** confirmar si los 30 minutos son por usuario o por empresa
  cliente.
- **Cambio:** si es por usuario, que parece lo más probable, usar "per new user"
  / "por usuario nuevo" en todos lados y titular el caso "User onboarding
  automation" / "Automatización del alta de usuarios". El `slug` no cambia.
- `projects.json:460` y `:461` tienen el 30 escrito a mano: solo `card.facts`
  acepta `{onboardingMinutesSaved}`.

### 6. "60+ hires" en el borrador por escala

[scale-view.md](scale-view.md) pone "60+ hires onboarded" como evidencia de
Interlaced. En el sitio, 60+ es el equipo de HomeTeam. Corregirlo antes de
construir esa vista, salvo que Interlaced tenga su propia cifra.

## Listo cuando

- Cada número aparece con el mismo valor y la misma unidad en EN, ES, home y
  casos de estudio.
- Ninguna afirmación sobre Toolbox contradice su repositorio.
