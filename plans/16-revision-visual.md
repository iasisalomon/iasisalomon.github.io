# Plan 16: revisión visual

Estado: hecho (2026-12-22). Todas las filas confirmadas. Se acortaron las
descripciones que se cortaban: AxieCon y las tarjetas de Ingeniería.

## Por qué

Los arreglos de la auditoría se revisaron en el código y en el HTML generado, no
en pantalla. Lo de abajo solo se confirma mirando.

## Qué mirar

En inglés y español, tema claro y oscuro.

| Ruta | Tamaño | Qué confirmar |
|---|---|---|
| `/#work`, `/es/#work` | Escritorio | Tres tarjetas en una fila, sin descripciones cortadas |
| `/`, `/es/` | 667×375 (celular apaisado) | El menú abierto entra en pantalla y se desplaza hasta el último ítem |
| `/`, `/es/` | Escritorio | Los testimonios de una misma fila tienen la misma altura |
| `/`, `/es/` | 375×812 | El carrusel de testimonios se desliza y frena en cada tarjeta |
| `/projects/`, `/es/projects/` | Escritorio y 375×812 | Títulos iguales a los de la home; descripciones sin cortar |
| `/projects/`, `/blog/` | Escritorio | La pestaña activa se lee en los dos temas; Ctrl+clic abre otra pestaña |
| `/projects/muba/`, `/blog/axie-thoughts-1/` | Escritorio y 375×812 | Márgenes y ancho sin cambios después de agregar `<main>` |
| `/projects/axiecon-barcelona/` | 375×812 | La tabla de torneos no rompe el ancho; el dato dice "Skills", no "Stack" |
| Una ruta inexistente | Escritorio | El 404 enlaza a Proyectos |
| Cualquiera | Escritorio | Íconos del pie legibles al pasar el mouse |

AxieCon en `/projects/` es el candidato más probable a verse cortado: su
descripción tiene 200 caracteres en inglés y 239 en español, y las que se
acortaron en la auditoría quedaron en 150 o menos.

## Qué hacer con lo que aparezca

- Un ajuste de CSS o de un texto se corrige en el momento.
- Algo más grande se anota acá antes de tocarlo.

## Listo cuando

Cada fila está confirmada o tiene su arreglo hecho.
