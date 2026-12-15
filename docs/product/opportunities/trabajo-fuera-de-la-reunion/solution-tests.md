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
- **Designed:** 2026-12-10 · revisado 2026-12-14 (ajustes del ensayo sintético, ver [corrections.md](../../corrections.md))
- **Belief under test:** «Las apps de Miro, Jira y Mural abiertas dentro de una reunión de Teams muestran el contenido a participantes sin cuenta en esa herramienta: internos sin licencia y externos de otra organización.» (Registro #8)
- **Risk:** [feasibility]. Responsable: tech.
- **Test type:** technical-test
- **What we do:**
  1. En un tenant de prueba, abrir las apps de Miro, Jira Cloud y Mural dentro de una reunión: como pestaña y compartida en el escenario.
  2. Entrar con tres tipos de participante: (a) interno sin cuenta ni licencia en la herramienta, (b) invitado de otro tenant de Microsoft 365, (c) participante anónimo sin cuenta Microsoft.
  3. Para cada una de las 9 combinaciones, registrar: ¿ve el contenido sin iniciar sesión en la herramienta? ¿Es legible? ¿Qué pide (login, licencia, permiso)? ¿Qué política de IT tuvo que habilitarse?
- **With whom:** sin usuarios. Una persona de tech y tres cuentas de prueba.
- **Material needed:** un tenant de prueba con las apps habilitadas; tres cuentas de prueba, una por tipo de participante; un tablero o proyecto de ejemplo con contenido no sensible en cada herramienta; una planilla de captura de 9 filas (app × tipo de participante: ve sí/no, qué pide, política necesaria). Queda afuera a propósito: la campaña, la guía para IT y cualquier usuario real.
- **Material:** [materials/t1-activar-apps-en-reunion/](materials/t1-activar-apps-en-reunion/): guion, set de prueba con clave de respuesta, planilla de captura y cálculo. Criterios de conteo: vale pestaña o escenario; «ve» = lee 3 de 3 elementos de control, con el zoom de la propia app si hace falta (el zoom del sistema o de pantalla no vale); si hizo falta zoom se anota en `legible = no`, que se reporta aparte; en escenario vale que quien presenta mueva la vista, no que comparta pantalla ni dicte; tope de 10 min de intento, sin contar la espera por políticas: si no leyó los 3 elementos en ese tiempo, `ve = no`; una política habilitada no descuenta, se anota.
- **Duration:** una tarde (≤ 4 h).
- **Signal and threshold:** cantidad de apps que muestran el contenido, sin iniciar sesión en la herramienta, tanto al interno sin licencia como al invitado de otro tenant. Umbral: ≥ 2 de 3 apps.
- **Decision rule:** continue si ≥ 2 de 3 apps muestran el contenido a (a) y (b) · change si solo lo muestran a internos (a): A2 se acota a reuniones internas, la creencia y la propuesta de valor se reescriben sin «deja de haber gente afuera», y esa versión necesita su propio test de valor · discard si ninguna app muestra el contenido sin cuenta en la herramienta: A2 queda reducida al costo de entrar, que es el más bajo (4/7 conductores no pierden tiempo).
- **Expected provenance:** real
- **Next step if it passes:** concierge con 5 conductores reales: guía y ayuda para configurar la app, y observar si la usan en lugar del enlace en sus próximas reuniones (creencia de valor de A2, a registrar entonces). En paralelo, conversación con IT de una cuenta de un sector regulado (creencia de habilitación de A2, Registro #10; las políticas que T1 anote son la lista de lo que IT tiene que habilitar). La combinación (c) de este test también informa la factibilidad de A4.

## T2. version-vigente-invitados: concierge con enlace de solo lectura

- **Test status:** ready
- **Designed:** 2026-12-10 · revisado 2026-12-14 (ajustes del ensayo sintético, ver [corrections.md](../../corrections.md))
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
- **Material:** [materials/t2-version-vigente-invitados/](materials/t2-version-vigente-invitados/): guion del concierge, instrucciones del enlace, mensaje modelo, preguntas al participante, mensaje de reclutamiento, planilla de captura y cálculo. Criterios de conteo: sin respuesta a la pregunta 1 cuenta como no abrió (y se informa); sin respuesta a la pregunta 2, «cubierta con ver» sale solo de lo que anotó el conductor; filtros de reclutamiento agregados: la organización permite compartir el enlace o el export, y hay ≥ 2 reuniones en las 2 semanas. Cuenta como cambio cualquier cosa que el participante quiso dejar en el artefacto (una corrección, un dato, un estado o un comentario anclado a un elemento), la dicte, la mande por mail o por chat; una pregunta u opinión que no pide tocar el artefacto no cuenta. Cada cambio se clasifica en `tipo_aporte`: corrección / dato o estado / comentario. También queda no cubierta una necesidad de cambio que el participante contó en la pregunta 2 aunque no la haya pedido ni mandado. Si un conductor se aparta del guion (presenta el enlace como un estudio, pide opiniones o recuerda que lo abran), las señales se calculan con y sin ese conductor, y si la decisión cambia, el test es inconclusive.
- **Duration:** 2 semanas (de 2 a 4 reuniones por conductor).
- **Signal and threshold:** participante-reunión «cubierta con ver» = no pidió edición ni dictó ni mandó un cambio para que otro lo transcribiera. Umbral: ≥ 70% de los participante-reunión cubiertos con ver, **y** ≥ 50% de los participantes sin acceso abrió el enlace después de la reunión al menos una vez. Además, entre externos: ≥ 70% de sus participante-reunión cubiertos con ver. Base mínima: 15 participante-reunión en total y 10 de externos; si al cerrar las 2 semanas hay menos de 10 de externos, se extiende una semana con los conductores que tienen externos; si aun así no llega, inconclusive.
- **Decision rule:** discard si < 40% está cubierto con ver · change si está entre 40% y 69% (si la necesidad de editar se concentra en un tipo de participante o de aporte, una versión con comentarios o sugerencias para invitados, que necesita su propio test), o si se cumple el 70% pero < 50% abre el enlace después (el problema es hacerlo llegar, no la vista) · change también si el total cumple pero los externos quedan < 70%: A4 se acota a internos sin licencia, o se prueba una versión para externos según `tipo_aporte` (con comentarios si la mayoría de sus cambios son comentarios), cada una con su propio test · continue si ≥ 70% del total y ≥ 70% de los externos está cubierto con ver, y ≥ 50% abre el enlace después.
- **Expected provenance:** real
- **Next step if it passes:** test técnico de factibilidad, a cargo de tech: que Miro, Atlassian y Figma muestren el contenido en solo lectura a invitados sin cuenta dentro de una reunión de Teams (creencia a registrar entonces; T1 ya da una parte). Después, un Wizard of Oz de la vista dentro de Teams.

## Resultados

> **Ensayo sintético (2026-12-14).** Ninguno de los dos tests se corrió con personas o tenants reales. Los resultados de abajo los generó la IA para ensayar el análisis (`synthetic`). Sirven para probar el material y la forma de leerlo, **no para decidir**: no mueven las creencias #8 y #9, y los tests siguen en `ready`, esperando la corrida real. Las planillas simuladas están aparte de las reales, que siguen vacías.

### T1 · activar-apps-en-reunion: ensayo sintético

- **Qué se simuló:** la corrida técnica de las 9 combinaciones (app × participante). Planilla: [materials/t1-activar-apps-en-reunion/planilla-ensayo-sintetico.csv](materials/t1-activar-apps-en-reunion/planilla-ensayo-sintetico.csv).
- **Procedencia:** `synthetic`.
- **Señal:** 2 de 3 apps muestran el contenido a (a) y a (b) sin iniciar sesión: Miro y Mural. Jira Cloud pide cuenta Atlassian con licencia a los tres tipos de participante.
- **Resultado del ensayo:** `passed` (umbral ≥ 2 de 3). La regla diría `continue`. **Resultado real: `not run`.**
- **Lo que el ensayo deja ver:**
  - En ningún caso funcionó con la configuración por defecto. Miro necesitó cambiar el permiso del tablero a «cualquiera con el enlace puede ver». Mural necesitó que el admin del workspace activara los enlaces de visitante. Para (b), además, una política de Teams que permite apps de terceros a invitados. El umbral cuenta esto como `sí`, pero estas políticas son la creencia de habilitación de IT, todavía sin registrar.
  - Solo se ve en el escenario compartido. La pestaña pide iniciar sesión en las tres apps.
  - Mural (b) se leyó 3 de 3 recién al hacer zoom. La regla de conteo no dice si el zoom vale: hay que aclararlo antes de la corrida real.
  - (c), el participante anónimo, no ve el contenido en ninguna app. Para A4, ese es el riesgo de factibilidad más claro.

### T2 · version-vigente-invitados: ensayo sintético

- **Qué se simuló:** 5 conductores, 2 semanas, 27 participante-reunión, 11 participantes sin acceso (7 externos y 4 internos sin licencia). 4 de los 5 conductores tienen externos. Planilla: [materials/t2-version-vigente-invitados/planilla-ensayo-sintetico.csv](materials/t2-version-vigente-invitados/planilla-ensayo-sintetico.csv).
- **Procedencia:** `synthetic`.
- **Señal:** cubiertas con ver 19/27 = **70,4 %**. Abrieron el enlace después 7/11 = **63,6 %**. La base es de 27 filas (el mínimo es 15).
- **Resultado del ensayo:** `passed` por el borde. La regla diría `continue`. **Resultado real: `not run`.**
- **Desglose:**

  | Corte | Cubiertas con ver | Abrieron después |
  |---|---|---|
  | Externos | 10/17 = 58,8 % | 4/7 = 57,1 % |
  | Internos sin licencia | 9/10 = 90 % | 3/4 = 75 % |
  | C2 (Jira, export PDF) | 2/6 = 33,3 % | 2/3 |
  | Todos menos C2 | 17/21 = 81 % | 5/8 |

- **Lo que necesitaban cambiar, agrupado por tipo de aporte:** estimaciones y estados de tickets (4, todos en C2), correcciones de texto o de datos (2), prioridades nuevas (1) y mover tarjetas (1).
- **Otros conteos:** 2 filas trabajaron sobre una versión vieja: una captura y un PDF de la semana anterior. 3 filas tienen `abrio_despues = sin respuesta` y un participante (C5-P1) no respondió ninguna semana. Según el criterio del material, esas filas cuentan como que no abrió.
- **Lo que el ensayo deja ver:**
  - El total pasa por **una sola fila**: con una más sin cubrir quedaría en 66,7 %, en la rama `change`.
  - El promedio esconde dos poblaciones. A los internos sin licencia les alcanza con ver. Los externos, sobre todo los proveedores en planificación con Jira, son contribuyentes, no lectores. La creencia #9 junta los dos grupos.
  - No está definido si un comentario cuenta como «dictó o mandó un cambio». C3-P1 mandó correcciones por mail cuando con un comentario le alcanzaba. Hay que definirlo en el material antes de la corrida real, no después.

### Ensayo sintético 2: datos de `notas/ensayo/tests/` (cargado el 2026-12-14)

> **Ensayo sintético.** Los archivos venían marcados `source: real`, pero están en una carpeta `ensayo` y tienen fechas de enero y febrero de 2027, posteriores a la carga. Por decisión del equipo se cargan como `synthetic`: no deciden, no anotan las creencias #8 y #9, y los tests siguen en `ready`. A diferencia del primer ensayo, este se lee con el diseño ajustado del 2026-12-14.

#### T1 · activar-apps-en-reunion

- **Datos:** [notas/ensayo/tests/t1-activar-apps-en-reunion-resultados.md](../../../../notas/ensayo/tests/t1-activar-apps-en-reunion-resultados.md). 9 de 9 combinaciones corridas, en 4 h 25 min (el tope era 4 h).
- **Procedencia:** `synthetic`.
- **Señal:**
  - Miro cuenta: lo ven (a) y (b), en escenario, con el tablero en «cualquiera con el enlace» y la política de apps de Teams para invitados.
  - Jira no cuenta: pide cuenta Atlassian con licencia, y el acceso anónimo obliga a abrir el proyecto a todo internet.
  - Mural (a) sí. Mural (b) **quedó sin completar**: en escenario leyó 2 de 3 elementos, el tercero recién cuando la organizadora movió la vista, y se pasó del tope de 10 min.
- **Resultado del ensayo:** `inconclusive`. El cálculo dice que una fila (a) o (b) sin resultado que puede cambiar la señal deja el test inconcluso. Con R08 en sí serían 2 de 3 (continue); con R08 en no, 1 de 3, una combinación que la tabla no prevé. **Resultado real: `not run`.**
- **Lo que el ensayo deja ver:**
  - Falta una regla: **¿vale que quien presenta mueva la vista?** En escenario, el visitante de Mural sigue la vista de quien presenta y no puede moverse solo. Hay que definirlo antes de la corrida real, junto con qué pasa si se supera el tope de 10 min.
  - (c), el participante anónimo, no ve el contenido en ninguna app; en Mural queda la pantalla en blanco.
  - Cada habilitación depende de una persona: la admin de Mural tardó unos 8 min en responder. Es un dato para la creencia #10.
  - Problemas de ejecución: un perfil «limpio» tenía una sesión de Miro guardada; faltan las capturas de R06 y R09; no se anotó la versión de la app de Mural.

#### T2 · version-vigente-invitados

- **Datos:** [notas/ensayo/tests/t2-version-vigente-invitados-resultados.md](../../../../notas/ensayo/tests/t2-version-vigente-invitados-resultados.md). 5 conductores, 26 participante-reunión y 12 participantes sin acceso (6 externos y 6 internos sin licencia). Hubo semana de extensión: a las 2 semanas había 9 filas de externos, menos que el mínimo de 10.
- **Procedencia:** `synthetic`.
- **Cálculo de `cubierta_con_ver`:** no venía completo; lo cerré con la regla del material. En R25 el conductor no anotó ningún cambio, pero la participante dijo que mandó una corrección por WhatsApp. Como manda la fuente que dice «sí», la fila queda no cubierta.
- **Señal:**

  | Señal | Resultado | Umbral |
  |---|---|---|
  | Cubiertas con ver, total | 20/26 = 76,9 % | ≥ 70 % |
  | Cubiertas con ver, externos | 10/14 = 71,4 % | ≥ 70 % (base ≥ 10) |
  | Abrieron el enlace después | 6/12 = 50 % | ≥ 50 % |

- **Resultado del ensayo:** `passed`. La regla diría `continue`, pero las tres señales quedan en el borde. **Resultado real: `not run`.**
- **Desglose:** internos sin licencia, 10/12 = 83,3 % cubiertos y 4/6 abrieron después. Externos, 2/6 abrieron después. C2 (Jira, export PDF): 5/8 = 62,5 %. Sin C2, el total sube a 83,3 %.
- **`tipo_aporte`:** 5 cambios de dato o estado (estimaciones, estados, tarjetas, prioridades) y 1 de corrección (R25). R14 tenía dos comentarios sin `tipo_aporte` anotado.
- **Otros conteos:** 3 filas sobre una versión vieja (R05, R09, R10); en R09 y R10 el PDF nuevo se subió 20 min tarde. 1 fila con `abrio_despues = sin respuesta` (R07).
- **Lo que el ensayo deja ver:**
  - **R14 muestra un hueco en la regla.** La participante tenía comentarios y no los mandó porque no sabía dónde dejarlos. Según la regla literal está cubierta, aunque ver no le alcanzó. Contada como no cubierta, los externos quedan en 64,3 % y la decisión pasa a change. Hay que definir si una necesidad de cambio no expresada cuenta, antes de la corrida real.
  - **La apertura depende de un conductor que se salió del guion.** C3 presentó el enlace como parte de un estudio y pidió opiniones, y sus participantes abrieron el 100 %. Sin C3, la apertura cae a 4/10 = 40 % y el test fallaría.
  - **Fallas de ejecución del concierge:** el PDF llegó tarde a una reunión, y un participante de una filial con otro dominio de correo quedó clasificado como interno.

### Ensayos: conclusión

En los dos ensayos, T2 pasa por una sola fila y T1 depende de una sola regla de conteo. Antes de correr los tests de verdad conviene cerrar tres reglas:

1. **T1:** si vale que quien presenta mueva la vista, y qué pasa si se supera el tope de 10 min.
2. **T2:** si una necesidad de cambio que el participante no expresó cuenta como no cubierta.
3. **T2:** reforzar en el guion que el conductor use el mensaje modelo sin agregar nada.

**Aplicado el 2026-12-14** en el diseño de T1 y T2 y en su material (guion y cálculo de T1; cálculo, guion del concierge y mensaje modelo de T2); queda en [corrections.md](../../corrections.md). Con estas reglas, el ensayo 2 se leería así: en T1, Mural (b) cuenta, porque la vista la movió quien presenta, pero se pasó del tope, así que `ve = no` y queda 1 de 3 apps; en T2, R14 queda no cubierta (externos 9/14 = 64,3 %, change) y C3 se marca como desvío. Es solo un ejercicio y no decide nada.

## Decisión

**Sin decisión.** Los dos resultados son de un ensayo sintético y, por regla, no deciden ni anotan creencias. A2 y A4 siguen `testing-several`, igual que antes.

Lo que el ensayo propuso revisar en el diseño **antes** de la corrida real. **Aplicado el 2026-12-14** en T1, T2, su material y el registro (#10); queda en [corrections.md](../../corrections.md):

1. **T1:** aclarar si el zoom vale para leer los elementos de control. Registrar la creencia de habilitación de IT, porque el ensayo sugiere que A2 vive o muere en las políticas, no en las apps.
2. **T2:** definir si un comentario cuenta como cambio. Considerar reportar, o fijar de antemano, un umbral separado para externos: el promedio puede pasar aunque A4 falle justo para el grupo que motiva la oportunidad.

### Ejercicio: lectura del ensayo como si fuera real (2026-12-14)

> **Ejercicio sintético. No es una decisión.** Aplica las reglas de decisión, con el diseño ajustado del 2026-12-14, a los datos simulados, como si vinieran de la corrida real. Sirve para ver qué decidiría el diseño. No anota creencias, no cambia el estado de A2 ni el de A4, y no habilita especificar nada. La decisión real sale de la corrida real.

**T1 · activar-apps-en-reunion: se leería `passed` → continue**
- Miro y Mural muestran el contenido a (a) y a (b). Jira Cloud no se lo muestra a nadie sin cuenta. Son 2 de 3 apps, justo en el umbral.
- Con la regla del zoom, Mural (b) sigue contando y queda anotado `legible = no`.
- **Creencia #8 (se propondría, no se anota):** confirmada para Miro y Mural, con políticas habilitadas; contradicha para Jira.
- **Siguiente paso:** el concierge de valor con 5 conductores y, en paralelo, la conversación con IT. Esa conversación pone a prueba la creencia #10, de la que depende A2.

**T2 · version-vigente-invitados: se leería change**
- Total: 19/27 = 70,4 % cubierto con ver. Apertura después: 7/11 = 63,6 %.
- Externos: 10/17 = 58,8 % cubierto. La base supera el mínimo de 10 y la cobertura queda por debajo del 70 %, así que corresponde **change**.
- `tipo_aporte` de los 7 cambios de externos, clasificados después sobre la planilla simulada: 5 de dato o estado (estimaciones, estados de tickets, prioridades), 2 de corrección y 0 de comentario. Una versión con comentarios no resolvería lo que piden los externos.
- **Decisión que se leería:** A4 se acota a internos sin licencia (9/10 = 90 % cubiertos), con su propio test, porque el resultado aplica a lo que se probó.
- **Creencia #9 (se propondría, no se anota):** debilitada para externos. Con un solo test chico corresponde «debilitada», no «contradicha».

**En una línea:** A2 seguiría, atada a la creencia #10. A4 se achicaría a internos sin licencia.
