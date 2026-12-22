# Plan 13: redacción

Estado: hecho (2026-12-22). Puntos 1 a 3 aplicados. Iasi decidió dejar el
ensayo de Einstein tal cual (tampoco se tocó "Bibliografía"). Falta que lea el
español.

## 1. Post de Axie en inglés

`src/data/blog/en/axie-thoughts-1.md`. Aparece en la home y es el texto con más
errores. Corregir gramática y ortografía **sin cambiar las ideas ni el tono**:
es un texto de 2022 y tiene que seguir sonando a Iasi.

| Dice | Corregido |
|---|---|
| Why it seems SLP cannot find a bottom? (descripción) | Why SLP can't seem to find a floor, and what inflation, incentives and coin sinks have to do with it. |
| a twitter message from a fellow Lunacian that was really frustrated | a Twitter message from a fellow Lunacian who was really frustrated |
| I debated myself if I should write | I debated whether to write |
| too huge for a twitter MD response, an article portal | too long for a Twitter DM; an article portal |
| rewrote the literal with the sentiment I felt they were written | rewrote them with the sentiment I felt they were written with |
| Please take in mind | Please keep in mind |
| Everyday we are making | Every day we make |
| the priorities we establish to our spendings | the priorities we set for our spending |
| Some time you will be on the peak… and some on a valley | Sometimes you will be at a peak… and sometimes in a valley |
| in my case it does… working everyday | in my case it is… working on every day |
| people who are really sad besides being rich | people who are really sad despite being rich |
| World of warcraft | World of Warcraft |
| legality of it's transaction and exchange | legality of its transactions and exchange |
| SLP inflation had it start at this point | SLP inflation started at this point |
| SLP was thought as a utility token… and were coherent | SLP was conceived as a utility token… consistent |
| the rhythm of devaluation | the pace of devaluation |
| but when it doesn't you need to be very specific on what | but when it isn't, you need to be very specific about what |
| Less incentives | Fewer incentives |
| a long story of inflationary economies | a long history of inflationary economies |
| 686,4% | 686.4% |
| giving away montures for gold | giving away mounts for gold |
| Fact is… the same amount as the previous one | The fact is… that the next "paycheck" will be the same as the previous one |
| binance / Axie infinity / axie | Binance / Axie Infinity / Axie |
| my first bearish market | my first bear market |

Es la lista de lo más notorio, no la completa: leer el texto entero.

Una oración está incompleta en los dos idiomas ("Inflationary economies…",
primera línea):

- EN: "When the supply of a coin exceeds its demand, either too much of it is
  being issued, or people have lost trust in it, or both."
- ES: "Cuando la oferta de una moneda supera su demanda, es porque la emisión es
  demasiado alta, porque la gente perdió la confianza en ella, o por las dos cosas."

Descripción en español, a la par de la inglesa: "Por qué el SLP parece no
encontrar su piso, y qué tienen que ver la inflación, los incentivos y los
sumideros de monedas."

No poner `updatedDate`: el contenido no cambia.

## 2. Textos de interfaz y casos de estudio

- **Subtítulo del blog en la home** (`writing.subtitle`, línea 70). "Selected
  older essays" le resta valor a lo que presenta, y la fecha ya está en cada
  tarjeta. No nombra temas que un post nuevo de delivery dejaría afuera:
  - EN: "Essays on technology, business and society."
  - ES: "Ensayos sobre tecnología, negocios y sociedad."
- **"SOW"** en `personnel-portal.md:86` es jerga interna:
  - EN: "Modules for training and statements of work are planned, not built yet."
  - ES: "Los módulos de capacitación y de órdenes de trabajo están planificados,
    pero todavía no construidos."
  - Confirmar con Iasi que "órdenes de trabajo" es lo que ese módulo va a manejar.
- **"Stack"** como etiqueta en AxieCon encabeza "Event Production · Community".
  En `CaseStudyPage.astro:40`, usar "Skills" / "Habilidades" cuando el área no
  sea `software-engineering` ni `operations`.

## 3. Aclaración en el post de Axie (decisión de Iasi)

El post dice que no representa a Sky Mavis, pero no que trabajabas ahí. Según
`experience.json`, eras Support Specialist desde octubre de 2021 y el post es de
enero de 2022. Quien lea las dos cosas lo va a notar, sobre todo porque el texto
habla del valor de un token de la empresa. Propuesta:

- EN: "I was working at Sky Mavis when I wrote this. The opinions are my own and
  don't represent Axie Infinity or Sky Mavis in any way."
- ES: "Cuando escribí esto trabajaba en Sky Mavis. Las opiniones son mías y no
  representan de ninguna manera a Axie Infinity ni a Sky Mavis."

## 4. Erratas de Einstein en español (decisión de Iasi)

Es el texto original premiado. Opciones: corregir solo erratas (recomendado) o
dejarlo tal cual. No reescribir oraciones.

| Línea | Dice | Corregido |
|---|---|---|
| 33 | vacía sino es compartida | vacía si no es compartida |
| 37 | en función las pocas ideas | en función de las pocas ideas |
| 41 | ¡Con que pasión lo odio! | ¡Con qué pasión lo odio! |
| 56 | entra en conflicto comienza a sentirse | entra en conflicto y comienza a sentirse |
| 56 | su liderazgo que lo obligan | su liderazgo, que lo obliga |
| 57 | La celeridad… lo impulsan | La celeridad… lo impulsa |
| 57 | 2 Agosto de 1939 | 2 de agosto de 1939 |
| 63 | medioambiente ,superpoblación | medioambiente, superpoblación |
| 64 | la presión… se incrementaron | la presión… se incrementó |
| 75 | diferentes : para | diferentes: para |
| 75 | la Universal Derechos Humanos de la UN | la Declaración Universal de Derechos Humanos de la ONU |
| 91 | por siempre desvelaran | por siempre desvelarán |
| 91 | ser objeto estudio | ser objeto de estudio |
| 99 | un fragmento de García Lorca resume… genio -. | un fragmento de García Lorca que resume… genio: |

"Bibliografía" / "Bibliography" es texto suelto en los dos idiomas: pasarlo a
encabezado (`##`).

## Listo cuando

- El post de Axie en inglés se lee sin errores de principio a fin.
- Cada cambio está hecho en los dos idiomas cuando corresponde.
- Iasi leyó los textos en español: siguen siendo borradores sin revisar.
