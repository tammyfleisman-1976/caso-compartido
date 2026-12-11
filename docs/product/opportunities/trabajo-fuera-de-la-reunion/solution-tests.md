---
created: 2026-12-10 20:54
opportunity: trabajo-fuera-de-la-reunion
solutions: docs/product/opportunities/trabajo-fuera-de-la-reunion/solutions.md
status: ready
---

# Tests de solución para: el trabajo de la reunión vive fuera de la reunión

## Por qué testear

Se prueban A2 (`activar-apps-en-reunion`) y A4 (`version-vigente-invitados`). Toda la evidencia es sobre el problema y es sintética: el dolor de quien queda afuera está documentado (7/7, 3 incidentes con costo), pero nadie usó una app dentro de la reunión ni una vista de solo lectura para invitados. Que alguna de las dos alivie el dolor sigue siendo una creencia.

## T1. activar-apps-en-reunion: acceso sin cuenta a la app dentro de la reunión

- **Test status:** ready
- **Designed:** 2026-12-10
- **Belief under test:** «Las apps de Miro, Jira y Mural abiertas dentro de una reunión de Teams muestran el contenido a participantes sin cuenta en esa herramienta: internos sin licencia y externos de otra organización.» (Registro #8)
- **Risk:** [feasibility]. Responsable: tech.
- **Test type:** technical-test
- **What we do:**
  1. En un tenant de prueba, abrir las apps de Miro, Jira Cloud y Mural dentro de una reunión: como pestaña y compartida en el escenario.
  2. Entrar con tres tipos de participante: (a) interno sin cuenta ni licencia en la herramienta, (b) invitado de otro tenant de Microsoft 365, (c) participante anónimo sin cuenta Microsoft.
  3. Para cada una de las 9 combinaciones, registrar: ¿ve el contenido sin iniciar sesión en la herramienta? ¿Es legible? ¿Qué pide (login, licencia, permiso)? ¿Qué política de IT tuvo que habilitarse?
- **With whom:** sin usuarios. Una persona de tech y tres cuentas de prueba.
- **Material needed:** un tenant de prueba con las apps habilitadas; tres cuentas de prueba, una por tipo de participante; un tablero o proyecto de ejemplo con contenido no sensible en cada herramienta; una planilla de captura de 9 filas (app × tipo de participante: ve sí/no, qué pide, política necesaria). Queda afuera a propósito: la campaña, la guía para IT y cualquier usuario real.
- **Material:** [materials/t1-activar-apps-en-reunion/](materials/t1-activar-apps-en-reunion/): guion, set de prueba con clave de respuesta, planilla de captura y cálculo. Criterios de conteo: vale pestaña o escenario; «ve» = lee 3 de 3 elementos de control; una política habilitada no descuenta, se anota.
- **Duration:** una tarde (≤ 4 h).
- **Signal and threshold:** cantidad de apps que muestran el contenido, sin iniciar sesión en la herramienta, tanto al interno sin licencia como al invitado de otro tenant. Umbral: ≥ 2 de 3 apps.
- **Decision rule:** continue si ≥ 2 de 3 apps muestran el contenido a (a) y (b) · change si solo lo muestran a internos (a): A2 se acota a reuniones internas, la creencia y la propuesta de valor se reescriben sin «deja de haber gente afuera», y esa versión necesita su propio test de valor · discard si ninguna app muestra el contenido sin cuenta en la herramienta: A2 queda reducida al costo de entrar, que es el más bajo (4/7 conductores no pierden tiempo).
- **Expected provenance:** real
- **Next step if it passes:** concierge con 5 conductores reales: guía y ayuda para configurar la app, y observar si la usan en lugar del enlace en sus próximas reuniones (creencia de valor de A2, a registrar entonces). En paralelo, conversación con IT de una cuenta de un sector regulado (creencia de habilitación de A2). La combinación (c) de este test también informa la factibilidad de A4.

## T2. version-vigente-invitados: concierge con enlace de solo lectura

- **Test status:** ready
- **Designed:** 2026-12-10
- **Belief under test:** «Quienes participan sin acceso a la herramienta externa (externos, sin licencia) necesitan ver y leer la versión vigente durante la reunión y después, y en la mayoría de los casos no necesitan editarla.» (Registro #9)
- **Risk:** [value]
- **Test type:** concierge
- **What we do:**
  1. Reclutar 5 conductores.
  2. Antes de cada reunión de su serie recurrente, el equipo arma a mano un enlace de solo lectura de la versión vigente del artefacto. Se usa el enlace de solo lectura de la herramienta si existe; si no, un export (PDF o imagen) en una URL fija que el equipo actualiza justo después de cada reunión.
  3. El conductor manda el enlace a quienes no tienen acceso al inicio de la reunión y de nuevo al cerrarla.
  4. Nadie sin acceso recibe permiso de edición durante el test.
  5. Por cada reunión, el conductor completa la planilla. Al final de cada semana, cada participante sin acceso responde dos preguntas por mensaje.
- **With whom:** 5 conductores reales del segmento: cuentas de más de 100 licencias, con una reunión recurrente semanal o quincenal de más de 5 personas donde al menos una no tiene acceso a la herramienta. Al menos 3 de los 5 con externos de otra organización. Se reclutan por Customer Success; no del pool de la encuesta, que es sintético. Se excluye a quien trabaja para empresas de herramientas de colaboración.
- **Material needed:** instrucciones por herramienta para generar el enlace de solo lectura o el export; un mensaje modelo para que el conductor mande el enlace; dos preguntas para el participante («¿abriste el enlace después de la reunión?», «¿necesitaste cambiar algo del documento? ¿Cómo lo hiciste?»); una planilla de captura por participante y reunión: abrió durante / después, pidió edición, dictó o mandó un cambio para que otro lo transcribiera, trabajó sobre una versión vieja, qué necesitaba cambiar. Queda afuera a propósito: cualquier integración con Teams, comentarios, edición, diseño y marca.
- **Material:** [materials/t2-version-vigente-invitados/](materials/t2-version-vigente-invitados/): guion del concierge, instrucciones del enlace, mensaje modelo, preguntas al participante, mensaje de reclutamiento, planilla de captura y cálculo. Criterios de conteo: sin respuesta a la pregunta 1 cuenta como no abrió (y se informa); sin respuesta a la pregunta 2, «cubierta con ver» sale solo de lo que anotó el conductor; filtros de reclutamiento agregados: la organización permite compartir el enlace o el export, y hay ≥ 2 reuniones en las 2 semanas.
- **Duration:** 2 semanas (de 2 a 4 reuniones por conductor).
- **Signal and threshold:** participante-reunión «cubierta con ver» = no pidió edición ni dictó ni mandó un cambio para que otro lo transcribiera. Umbral: ≥ 70% de los participante-reunión cubiertos con ver, **y** ≥ 50% de los participantes sin acceso abrió el enlace después de la reunión al menos una vez. Base mínima: 15 participante-reunión; con menos, inconclusive.
- **Decision rule:** discard si < 40% está cubierto con ver · change si está entre 40% y 69% (si la necesidad de editar se concentra en un tipo de participante o de aporte, una versión con comentarios o sugerencias para invitados, que necesita su propio test), o si se cumple el 70% pero < 50% abre el enlace después (el problema es hacerlo llegar, no la vista) · continue si ≥ 70% está cubierto con ver y ≥ 50% abre el enlace después.
- **Expected provenance:** real
- **Next step if it passes:** test técnico de factibilidad, a cargo de tech: que Miro, Atlassian y Figma muestren el contenido en solo lectura a invitados sin cuenta dentro de una reunión de Teams (creencia a registrar entonces; T1 ya da una parte). Después, un Wizard of Oz de la vista dentro de Teams.

## Resultados

{Lo agrega /analyze-solution-tests.}

## Decisión

{Lo agrega /analyze-solution-tests.}
