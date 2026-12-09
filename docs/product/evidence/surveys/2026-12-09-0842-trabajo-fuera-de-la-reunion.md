---
created: 2026-12-09 08:42
opportunity: trabajo-fuera-de-la-reunion
beliefs: "#3 [value], #1 [product] [value]"
status: draft
---

# Encuesta: el trabajo de la reunión fuera de la reunión

- **Objetivos de aprendizaje:**
  - **O1 — Frecuencia y costo (creencia #3).** ¿Con qué frecuencia quienes conducen sacan el trabajo de la reunión a una herramienta externa, cuántos minutos cuesta llevar a todos al enlace y cuántas veces alguien queda afuera o llega tarde al tema? *Decide:* si el costo es real, pasar a `/explore-solutions`; si no, bajar la prioridad de la rama. *Regla escrita antes de ver datos:* la #3 se sostiene si, entre quienes usaron una herramienta externa, ≥50% reporta 3 min o más (Q5) **y** ≥50% reporta al menos un participante con problemas (Q6). Falsa si la mayoría dice que no le cuesta nada o que todos ya tenían acceso.
  - **O2 — Causa (creencia #1).** ¿Por qué la herramienta externa: las nativas no alcanzan, el trabajo ya vive ahí, no saben que las nativas existen, o se la impone el equipo u otra área? *Decide:* qué dirección de solución explorar (mejorar lo nativo, integrar donde vive el trabajo, o dar a conocer lo que ya existe). *Regla:* la #1 es falsa si la causa principal más frecuente (Q8) es «ya estaba ahí» o «no sabía», o si la mayoría no conoce Whiteboard ni las apps en reunión (Q9).
  - **O3 — Participantes de otras organizaciones (agregado por el research del 2026-12-03).** ¿Cuánto del enlace externo se explica por reuniones con gente de otras organizaciones? *Decide:* si el acceso de externos entra en el alcance de la oportunidad.
- **Respondentes:** quienes convocan o conducen al menos una reunión de más de 5 personas en las últimas 2 semanas, en organizaciones con más de 100 empleados que usan Teams (proxy de «más de 100 licencias»). Persona: Valeria Sosa (primary). Quienes solo participan (Martín Ibarra) quedan fuera: su costo se mide a través de quien conduce (Q6).
- **Duración estimada:** 3 filtros + 11 preguntas, ~5 min.
- **Límite conocido:** las opciones de causa (Q7) salen de personas sintéticas y research secundario, no de entrevistas reales. Por eso Q7 lleva «Otro» y hay un abierto (Q10): si «Otro» supera el 15%, la lista no estaba completa.

## Filtro

S1. ¿Cuántas personas trabajan en tu organización, aproximadamente? [opción única]
   - Menos de 100 · 100 a 999 · 1.000 a 4.999 · 5.000 o más · No sé
   → descalificar si «Menos de 100». «No sé» sigue, y se analiza aparte.
   > Objetivo: segmento (corte 100–1.000 vs. más de 1.000). En el canal Teams se completa con un campo oculto con las licencias reales de la cuenta.

S2. En las últimas 2 semanas, ¿cuántas reuniones de más de 5 personas convocaste o condujiste tú? [opción única]
   - Ninguna · 1–2 · 3–5 · 6–10 · Más de 10
   → descalificar si «Ninguna».
   > Objetivo: perfil de quien conduce; corte por intensidad.

S3. Esas reuniones, ¿en qué plataforma las hiciste? [opción única]
   - Todas o casi todas en Teams · Algunas en Teams y otras en otra plataforma · Ninguna en Teams
   → descalificar si «Ninguna en Teams».
   > Objetivo: perfil (necesario sobre todo en el canal panel).

## Preguntas

Q1. De las reuniones de más de 5 personas que condujiste en las últimas 2 semanas, ¿en cuántas abriste o compartiste un enlace a una herramienta fuera de Teams para trabajar en ella durante la reunión (un tablero, una pizarra, un documento, tickets)? [opción única]
   - En ninguna · En menos de la mitad · En alrededor de la mitad · En más de la mitad · En todas
   → si «En ninguna», saltar a Q9.
   > Objetivo: O1 (frecuencia). En el canal Teams se contrasta con un campo oculto: si en el chat de la reunión que disparó la encuesta se compartió un enlace externo.

Q2. ¿Qué herramientas abriste en esas reuniones? [opción múltiple, orden aleatorio]
   - Miro · Mural · FigJam · Lucidspark · Notion · Confluence · Jira · Google Docs, Sheets o Slides · Trello, Asana o Monday · Un dashboard (Power BI, Looker, Tableau…) · Otra: ___
   > Objetivo: O1 y O2 (tipo de trabajo: pizarra vs. documento vs. tickets). De paso, insumo indirecto para la #2.

*Para las preguntas Q3 a Q8: «Pensá en la última reunión de más de 5 personas en la que abriste una de esas herramientas.»*

Q3. ¿Cuántas personas participaron, contándote? [opción única]
   - 6–8 · 9–15 · 16–30 · Más de 30
   > Objetivo: O1 (el costo de llevar a todos crece con el tamaño).

Q4. ¿Había en esa reunión personas de otra organización (clientes, proveedores, consultores)? [opción única]
   - Sí · No · No sé
   > Objetivo: O3.

Q5. Desde que compartiste el enlace hasta que todos estaban trabajando en él, ¿cuánto tiempo pasó, aproximadamente? [opción única]
   - Menos de 1 minuto · 1 a 2 minutos · 3 a 5 minutos · 6 a 10 minutos · Más de 10 minutos · No lo recuerdo
   > Objetivo: O1 (umbral de 3 minutos de la #3). Autorreporte: leerlo como orden de magnitud.

Q6. En esa reunión, ¿pasó alguna de estas cosas? [opción múltiple]
   - Alguien no pudo entrar (no tenía cuenta o permisos)
   - Alguien entró pero no podía editar
   - Alguien llegó al tema cuando ya había pasado
   - Alguien siguió solo mirando mi pantalla compartida
   - La herramienta no cargó dentro de Teams o estaba bloqueada
   - Ninguna de estas
   - No sé
   > Objetivo: O1 (participantes afuera o tarde) y O3 (cruce con Q4).

Q7. ¿Por qué hiciste ese trabajo en esa herramienta y no dentro de Teams? Marcá todas las que apliquen. [opción múltiple, orden aleatorio salvo «Otro»]
   - El trabajo ya estaba ahí (el tablero, los tickets o el documento existían antes de la reunión)
   - Lo que necesitaba hacer no se puede hacer bien dentro de Teams
   - Probé hacerlo dentro de Teams y no funcionó bien
   - No sabía que Teams tenía algo para eso
   - Es la herramienta que usa mi equipo o mi área; no la elegí yo
   - Había participantes de otra organización
   - Lo que se hace ahí queda guardado y lo uso después de la reunión
   - Por costumbre
   - Otro: ___
   > Objetivo: O2 (y O3 con «otra organización»).

Q8. De las que marcaste, ¿cuál fue la principal? [opción única, muestra solo lo marcado en Q7]
   > Objetivo: O2 (la causa que manda; es la que decide la regla de la #1).

Q9. ¿Cuál de estas frases describe mejor tu relación con cada función de Teams? [grilla, una respuesta por fila]
   - Filas: Whiteboard dentro de la reunión · Notas de la reunión (Loop) · Apps de otras empresas dentro de la reunión (por ejemplo, Miro o Jira en el panel de la reunión)
   - Columnas: La usé en el último mes · La usé antes, ya no · Sé que existe, nunca la usé · No sabía que existía
   > Objetivo: O2 (desconocimiento vs. abandono vs. uso: el falsador de la #1).

Q10. ¿Qué fue lo más difícil la última vez que llevaste a todo el grupo a trabajar en otra herramienta durante una reunión? [abierta, opcional; solo si Q1 ≠ «En ninguna»]
   > Objetivo: O1 y O2 (costos y causas que la lista no previó).

Q11. Si usaste Whiteboard o una app dentro de la reunión y dejaste de hacerlo, ¿qué pasó? [abierta, opcional; solo si en Q9 marcó «La usé antes, ya no» en alguna fila]
   > Objetivo: O2 (insuficiencia de las nativas, con detalle).

Q12. ¿Cuál es tu rol? [opción única]
   - Team Lead o líder de equipo · Gerente o jefe de área · Product Manager o Product Owner · Scrum Master o Agile Coach · Project Manager · Otro: ___
   > Objetivo: corte por rol.

## Filtro + opt-in (reclutamiento para entrevistas)

R1. ¿Trabajás para una empresa que vende, implementa o es partner de herramientas de colaboración (Microsoft, Miro, Atlassian, Notion u otras)? [Sí / No]
   → no es candidato si «Sí».

R2. ¿Aceptarías una conversación de 30 minutos sobre cómo conducís tus reuniones? [Sí / No]

R3. Si respondiste que sí, ¿cómo podemos contactarte? [abierta, opcional; solo si R2 = Sí]

> Para el equipo: candidatos a entrevista = R1 «No» + R2 «Sí» + Q1 distinto de «En ninguna». Entrevistar primero a quienes contradicen la #1 (causa principal «ya estaba ahí», «no sabía» o «la usa mi equipo») y a quienes marcaron «otra organización» en Q4.

## Distribución

| Canal | A quién llega | Alcance aprox. | Enlace |
|---|---|---|---|
| Encuesta en Teams al cerrar una reunión de más de 5 personas que la persona organizó, en cuentas de más de 100 licencias (máximo una vez por persona) | Conductores activos de cuentas que siguen siendo clientes. **Sobrerrepresenta** a quienes se quedaron y a quienes están conformes con Teams; **no llega** a cuentas que bajaron de plan o no renovaron. Responde más quien tiene minutos libres al terminar la reunión. | unknown (el universo es grande: 29% de las cuentas tiene más de 100 licencias; la tasa de respuesta es lo que limita) | `?canal=teams` + campos ocultos: licencias de la cuenta, plan, enlace externo en el chat (sí/no) |
| Panel pagado con filtro (conduce reuniones de más de 5, empresa de 100+ empleados, usa Teams) | Conductores de fuera de la base: clientes de otras cuentas, ex clientes, empresas con Teams más Slack/Google. **Sesgo:** encuestados profesionales que contestan rápido; no se puede saber si la cuenta es cliente actual. | unknown (depende del proveedor; el n se compra) | `?canal=panel` |

- **n objetivo:** 100 respuestas calificadas por canal, con al menos 30 en organizaciones de 100–999 y 30 en 1.000 o más dentro de cada canal. Por debajo de 30 por celda, los resultados son direccionales.
- **Factibilidad:** el panel garantiza el n a cambio de costo. En Teams el alcance no limita, pero la tasa de respuesta es desconocida; si en la primera revisión no hay 30 respuestas en 100–999, ampliar la muestra de ese tramo.
- **Primera revisión:** 2026-12-23.
- **Cierre:** 2027-01-08, o antes si se llega al n objetivo (llega a tiempo para la decisión del 2027-01-15 de la agenda del brief).
