---
role: "Desarrollador (de punta a punta)"
timeframe: "2026"
outcome: "El panel de un reloj de accesos creció hasta ser un portal con la persona como centro: ficha, onboarding, permisos y horas en un solo lugar, con cada cambio registrado y sin sumar un servidor propio."
metaDescription: "Un portal de empresa centrado en la persona: ficha, onboarding, permisos y horas, con Vue, Cloudflare Workers y Supabase, y cada cambio registrado."
heroImageAlt: "Inicio del portal con horas trabajadas, turnos, pendientes y un gráfico de horas por día"
gallery:
  - src: "/images/gallery/personnel-portal/home.webp"
    alt: "Inicio del administrador con métricas del período, gráfico de horas y lista de pendientes"
    caption: "Inicio: horas, turnos y lo que hay para resolver, comparado con el período anterior"
  - src: "/images/gallery/personnel-portal/people.webp"
    alt: "Listado de personas con filtros por empresa, rol y tipo de contrato"
    caption: "Personas: activas y desactivadas, con búsqueda, filtros y columnas a elección"
  - src: "/images/gallery/personnel-portal/person.webp"
    alt: "Ficha de una persona con el historial de cambios de sus datos"
    caption: "Ficha: qué cambió, quién, el antes y el después, con la opción de revertir"
  - src: "/images/gallery/personnel-portal/onboarding.webp"
    alt: "Pantalla de onboarding con lo que le falta a cada persona"
    caption: "Onboarding: una checklist calculada, donde cada módulo suma sus propios ítems"
  - src: "/images/gallery/personnel-portal/roles.webp"
    alt: "Roles de trabajo con las coberturas entre ellos"
    caption: "Roles de trabajo: quién puede cubrir a quién"
  - src: "/images/gallery/personnel-portal/punches.webp"
    alt: "Tabla de fichadas del mes con filtros y resumen"
    caption: "Fichadas: las marcas del reloj, con filtros, resumen y exportación a CSV"
  - src: "/images/gallery/personnel-portal/shifts.webp"
    alt: "Jornadas con horas, turnos y promedio por persona"
    caption: "Jornadas: las marcas emparejadas en horas trabajadas"
  - src: "/images/gallery/personnel-portal/review.webp"
    alt: "Lista de marcas a revisar con botones para crear la que falta"
    caption: "Marcas a revisar: ingresos o egresos faltantes y dobles marcaciones"
  - src: "/images/gallery/personnel-portal/clock-users.webp"
    alt: "Usuarios cargados en el reloj, con los que no tienen persona en el portal"
    caption: "Usuarios del reloj: quién está en el equipo y quién falta vincular"
  - src: "/images/gallery/personnel-portal/changes.webp"
    alt: "Cambios del reloj pendientes, fallidos e historial"
    caption: "Cambios: pedidos pendientes o fallidos e historial de correcciones"
  - src: "/images/gallery/personnel-portal/my-punches.webp"
    alt: "Vista de celular con las fichadas propias de una persona"
    caption: "En el celular, cada persona consulta sus propias horas"
  - src: "/images/gallery/personnel-portal/home-light.webp"
    alt: "Inicio del portal en tema claro"
    caption: "Tema claro"
---

*Las capturas salen del portal real funcionando contra datos ficticios: los nombres, documentos, correos, teléfonos, tarjetas y el equipo son inventados.*

## De dónde viene

Empezó como [Anviz Cloud Sync](/es/projects/anviz-cloud-sync/): llevar a la nube un reloj de control de accesos que solo hablaba por red local. Funcionó bien, y con las horas ya disponibles el paso siguiente fue dejar de tratar al reloj como el sistema y pasar a tratar a la **persona** como la entidad central. El reloj es ahora un módulo más del portal.

## Qué hace

- **Personas:** datos de identidad, laborales y personales, contactos de emergencia, datos bancarios y disponibilidad.
- **Onboarding:** muestra qué le falta a cada persona y lleva a donde se completa. No guarda estado: se calcula cada vez.
- **Acceso y permisos:** contraseña temporal, permisos por módulo y un administrador general que no se puede quedar sin reemplazo.
- **Reloj:** fichadas, jornadas, marcas a revisar, usuarios del equipo y cambios, con las horas del equipo como origen.
- **Mi perfil:** cada persona completa sus datos y consulta sus fichadas, también desde el celular.

![Una fichada corregida con su historial abierto, hasta la hora original del reloj](/images/gallery/personnel-portal/punch-history.webp)

Una corrección nunca tapa el original: la fila muestra quién la hizo, por qué y qué decía antes.

## Cómo está armado

El front (Vue 3 y Quasar) y la API (Express) son dos Cloudflare Workers. Para el navegador es un solo origen: el front le pasa las llamadas a la API por dentro de Cloudflare. La base es Supabase, y el agente en Python del proyecto anterior sigue escribiendo en las mismas tablas desde la red local.

| Decisión | Por qué |
| --- | --- |
| Una app por módulos, con la persona en el centro | Cada módulo tiene sus tablas y consume lo de otro solo por un contrato publicado |
| Contraseñas y bloqueo en Postgres | El plan gratis de Workers da 10 ms de CPU por pedido, y bcrypt no entra |
| Auditoría por trigger | El cambio y su registro entran juntos, sin depender de que la API se acuerde |
| Acceso a la base solo desde la API | RLS activado y sin policies: el navegador nunca habla con la base |
| El contrato con el agente no cambia | Un usuario cargado a mano en el reloj no puede romper la sincronización |

## Stack y estado

| Capa | Tecnología |
| --- | --- |
| Front | Vue 3, Quasar, Pinia, Vue Router |
| API | Express 5 en Cloudflare Workers, Zod, JWT |
| Datos | Supabase: Postgres, funciones y triggers |
| Reloj | Agente en Python sobre el protocolo binario del equipo |
| Pruebas | Vitest, con Postgres en memoria (PGlite) |
| Desarrollo | Asistido con Claude Code |

Los módulos de personas y reloj están hechos, con alrededor de 400 tests entre la API y el front. Los módulos de capacitación y de órdenes de trabajo están planificados, pero todavía no construidos.
