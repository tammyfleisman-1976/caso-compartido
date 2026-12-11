---
created: 2026-12-09 21:53
opportunity: trabajo-fuera-de-la-reunion
status: testing-several
chosen: activar-apps-en-reunion, version-vigente-invitados
tests: solution-tests.md
---

# Soluciones para: el trabajo de la reunión vive fuera de la reunión

## Qué dice hoy la evidencia

- #3 [value] quedó `weakened` (entrevistas, synthetic). Llevar al equipo al enlace casi no cuesta. El costo está en el trabajo de después y en quien queda afuera; con externos, 9/9 reuniones tienen problemas (encuesta, synthetic).
- #1 [product] quedó `weakened`. La causa principal es «el trabajo ya vivía ahí» (12/29 en la encuesta, 6/7 conductores en entrevistas; synthetic).
- #2 [viability] sigue sin verificar, y el research de mercado la contradice de forma débil (secondary). Si es falsa, ninguna alternativa mueve la retención.
- Toda la evidencia es sobre el problema y es sintética. No hay evidencia sobre ninguna solución.

## Punto de partida: lo que se hace hoy

Se copia a mano lo que quedó en la herramienta a Jira, Confluence, Word o PowerPoint: entre 40 min y 6 h por semana. A quien no tiene acceso se le comparte pantalla, se le dicta o se le mandan capturas, PDF o Excel por correo. Quien conduce termina operando la herramienta por los demás. Fuentes: [entrevistas](../../evidence/insights/2026-12-09-2035-trabajo-fuera-de-la-reunion-entrevistas.md) (synthetic), [encuesta](../../evidence/insights/2026-12-09-2031-trabajo-fuera-de-la-reunion.md) (synthetic).

## Alternativas

### A1. Colaboración nativa mejorada (`colaboracion-nativa`)

Mejorar Whiteboard y las notas (escala, plantillas, marcos) para que el trabajo se haga en Teams. Es la idea que el brief tenía guardada. Ataca la salida a otra herramienta. Persona: Valeria (primary). Reemplaza a Miro, Mural y FigJam en la reunión.

### A2. Activar las apps dentro de la reunión (`activar-apps-en-reunion`)

Una campaña para quienes conducen, para que sepan abrir Miro o Jira dentro de la reunión, y una guía de políticas para que IT las habilite. No requiere software nuevo y es lo más chico que podría funcionar. Ataca la parte de llevar a todos al mismo lugar. Persona: Valeria (primary). Reemplaza el enlace en el chat y la pantalla compartida.

### A3. Que el resultado viaje solo (`resultado-que-viaja`)

Lo trabajado en la reunión persiste a lo largo de la serie, se sincroniza con el sistema de registro y se exporta al documento oficial. Ataca el trabajo de después. Personas: Valeria (primary) y la asistente que hace la minuta (sin persona todavía). Reemplaza la copia manual y el reenvío de enlaces.

### A4. Versión vigente para invitados (`version-vigente-invitados`)

Todos los que están en la reunión, incluidos externos y gente sin licencia, ven el artefacto en una vista de solo lectura, legible, con acceso que les da la reunión misma. El enlace sigue funcionando después. Ataca quién queda afuera y la versión vieja. Personas: Martín (secondary) y los externos. Reemplaza la pantalla compartida, las capturas y los PDF.

### A5. Ritual de cierre con plantilla (`ritual-de-cierre`)

Quien conduce cierra leyendo los acuerdos y los deja en una plantilla fija de la serie, en el canal. No requiere software nuevo. Ataca el trabajo de después. Persona: Valeria (primary). Reemplaza la minuta armada después de la reunión.

## Comparación

| Alternativa | Deseable | Factible | Viable | Creencia más riesgosa |
|---|---|---|---|---|
| A1 | weak: el trabajo ya vivía afuera (12/29, 6/7); Whiteboard se abandona por persistencia, externos y escala (encuesta y entrevistas, synthetic) | to check with tech; Microsoft retira las apps independientes de Whiteboard (research, secondary) | mixed: consolidación (#4, secondary) frente a «funciones que no usamos» (brief, unverified) | «Si la pizarra nativa escalara y tuviera plantillas, quienes conducen moverían a Teams un trabajo que hoy vive en Jira, FigJam o Mural» |
| A2 | weak: ataca la parte que menos cuesta (4/7 no pierden tiempo); la app sigue pidiendo cuenta (entrevistas, synthetic; research, secondary) | mixed: la capacidad existe (research, secondary); IT bloquea en sectores regulados (brief; entrevistas, synthetic) | weak: afianza las herramientas externas (assumption) | «Si quienes conducen conocen las apps y IT las habilita, las usan en vez del enlace, y deja de haber gente afuera» |
| A3 | mixed: pain evidenced, relief not tested; 10/12 (synthetic); parte del trabajo es curaduría, no copia | to check with tech; IT aprueba integraciones (brief); Facilitator no funciona en reuniones externas (research, secondary) | mixed: no elimina licencias; depende de la #2 (assumption) | «La mayor parte del trabajo de después es copia mecánica que una salida automática reemplaza sin reescritura» |
| A4 | mixed: pain evidenced, relief not tested; 7/7 con alguien afuera, 9/9 con externos, incidentes con costo (synthetic) | to check with tech; depende de los proveedores; accesos auditables (brief) | mixed: valor que el precio por usuario no refleja (research, unverified); choca con proveedores que cobran por usuario (assumption) | «Para evitar los errores de quien queda afuera alcanza con ver la versión vigente; no hace falta editar» |
| A5 | weak: las notas se abandonan porque quedan pegadas a cada evento; el formato oficial igual termina en Word (entrevistas, synthetic) | strong: no requiere software nuevo; las notas ya existen (overview, unverified) | weak: no toca licencias (assumption) | «Quienes conducen sostienen el cierre en plantilla 4 semanas o más y eso reduce el trabajo de después» |

## Decisión

La usuaria eligió A2 y A4 para probar en paralelo. La recomendación era A3 y A4: atacan las dos ramas con el dolor más documentado y caen por creencias distintas, mientras que A2 ataca el costo de entrar, que es el más bajo, y no resuelve el acceso de quien no tiene cuenta. Motivo de la diferencia: A2 es más barata (campaña y guía para IT, sin software nuevo). Registrado en [corrections.md](../../corrections.md).

## Qué hay que probar

Diseñado en [solution-tests.md](solution-tests.md):

- A2: T1, test técnico de acceso sin cuenta a la app dentro de la reunión (Registro #8). Es la parte de la creencia que la mata más rápido.
- A4: T2, concierge de 2 semanas con enlace de solo lectura (Registro #9).

## Propuesta de valor: activar-apps-en-reunion

- Dolor que alivia: pegar el enlace, esperar a que todos entren y terminar operando la herramienta por los demás. El 77% no conoce las apps dentro de la reunión (encuesta, synthetic).
- Ganancia: el tablero está en la reunión misma; nadie sale a otra pestaña.
- Reemplaza: el enlace en el chat y la pantalla compartida; no cuesta una licencia nueva.
- A propósito no: dar acceso a quien no tiene cuenta en la herramienta externa, reducir el trabajo de después ni reemplazar la herramienta externa.

## Propuesta de valor: version-vigente-invitados

- Dolor que alivia: el invitado sin acceso mira una pantalla que no puede leer y después trabaja sobre la versión vieja (Paula, Ignacio, Patricia; entrevistas, synthetic).
- Ganancia: cualquiera que estuvo en la reunión ve la misma versión, legible, durante la reunión y después.
- Reemplaza: la pantalla compartida, las capturas y los PDF o Excel por correo.
- A propósito no: dar edición a quien no tiene licencia, reemplazar la herramienta externa ni resolver el trabajo de después.

## Creencias

- [opportunity: trabajo-fuera-de-la-reunion] [viability] Registro #2 (referenciada)
- [opportunity: trabajo-fuera-de-la-reunion] [value] Registro #3 (referenciada)
- [feature: activar-apps-en-reunion] [value] Si quienes conducen conocen las apps en reunión y las tienen habilitadas, al menos la mitad las usa en lugar del enlace durante las 4 semanas siguientes, y la cantidad de participantes que quedan afuera baja. (propuesta, pendiente de registro)
- [feature: activar-apps-en-reunion] [feasibility] IT de cuentas de más de 100 licencias habilita las apps de terceros en reunión si recibe una guía de políticas, incluso en sectores regulados. (propuesta, pendiente de registro)
- [feature: version-vigente-invitados] [value] En la mayoría de los incidentes por quedar afuera, ver la versión vigente legible, sin editar, habría evitado el error. (reformulada para el test y registrada como #9)
- [feature: activar-apps-en-reunion] [feasibility] Registro #8 (referenciada; es la parte de la creencia de valor de A2 que la mata más rápido)
- [feature: version-vigente-invitados] [feasibility] Miro, Atlassian y Figma permiten mostrar su contenido en solo lectura a invitados sin cuenta dentro de una reunión de Teams. (propuesta, pendiente de registro)

## Descartadas o en espera

- A1: discarded. La evidencia dice que el trabajo ya vive en otra herramienta (12/29, 6/7) y que Whiteboard se abandona por persistencia, externos y escala, no por falta de funciones.
- A3: parked. Fue la recomendada. Vuelve si entrevistas reales confirman que el trabajo de después es copia mecánica y no curaduría.
- A5: parked. Es la prueba más barata de la creencia de A3; vuelve junto con A3.

## Resultado

{Lo agrega /analyze-solution-tests.}
