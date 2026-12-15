# Versión vigente para invitados
created: 2026-12-14 21:30

> **Borrador sobre una alternativa sin test real.** Toda la evidencia detrás es sintética (entrevistas, encuesta y dos ensayos de T2). La creencia más riesgosa no se probó: ver «Probado antes de la spec».

## Problema

En las reuniones con un artefacto en Miro, Mural, Figma o Jira, casi siempre hay alguien sin acceso: un externo de otra organización o un interno sin licencia. Durante la reunión mira la pantalla compartida y siente que no se perdió nada. El daño llega después: trabaja sobre una versión vieja, no encuentra el enlace o no pudo leer la letra chica. En las entrevistas, eso costó una reimpresión de 300 habladores, una historia bloqueada 3 días y medio turno de mina.

> Evidencia: "Perderme, no me perdí nada, porque estaba viendo la pantalla. El tema es lo que viene después" — Rosa Elena, [insights de entrevistas](../../evidence/insights/2026-12-09-2035-trabajo-fuera-de-la-reunion-entrevistas.md) (synthetic), insight 3
> Evidencia: "Paula había revisado la versión anterior [...] Y la del 50 nunca la vio. Se imprimieron trescientos habladores" — Valentina, mismo archivo, insight 3
> Evidencia: 7/7 reuniones de conductores con alguien sin acceso; 4/5 participantes se toparon con un enlace sin acceso — mismo archivo, insight 3

## Para quién

- **Martín** ([persona](../../personas/martin-ibarra.md), secondary): participante interno sin licencia. Es quien recibe el valor: ve la versión vigente sin pedir nada a nadie.
- **Valeria** ([persona](../../personas/valeria-sosa.md), primary): conductora. Decide qué artefacto se comparte; sin ella la función no arranca («Si yo no lo abro, nadie lo abre», insight 5).
- **Gustavo** ([persona](../../personas/gustavo-ferreyra.md), tertiary): IT de la organización del conductor. No usa la función, pero decide si se habilita y para quién; sin su permiso, la versión vigente no llega a externos (Registro #13).
- **Invitados de otra organización**: no tienen persona todavía. Su caso es el que motiva la oportunidad, pero lo que necesitan es un supuesto (ver Supuestos).

## Recorrido del usuario

Desde Martín, en la reunión semanal de cierre con el área comercial:

1. **Disparador:** Valeria trabaja la reunión sobre un tablero de Miro. Martín no tiene cuenta. Hoy miraría la pantalla compartida y diría el dato si le preguntan.
2. Al entrar a la reunión, Martín ve en el panel de la reunión «Versión vigente: tablero de cierre», sin enlaces en el chat.
3. Lo abre en su segundo monitor: una vista de solo lectura que él mismo puede agrandar para leer los números, sin iniciar sesión en Miro.
4. Valeria mueve tarjetas durante la reunión. Al cerrar, Teams actualiza la versión vigente con el estado final.
5. Dos días después le piden revisar un número. Martín abre la reunión o la serie en Teams y encuentra la misma versión vigente, la del cierre; no busca en el mail.
6. **Resultado:** Martín trabaja sobre la versión que quedó en la reunión, no sobre la que le mandaron antes. No pidió acceso ni le pidió a nadie una captura.

Los pasos 2, 3 y 5 son la función insertada donde hoy está el dolor (insight 3 y [persona de Martín](../../personas/martin-ibarra.md), «Ajustes por evidencia»). El valor llega en el paso 5.

## Historias de usuario críticas

### Valeria comparte la versión vigente con la reunión

Como Valeria, quiero marcar un artefacto de Miro, Mural, Figma o Jira como «versión vigente» de la reunión, para que quienes no tienen acceso lo vean sin que yo tenga que mandar capturas ni dar licencias.

Criterios de aceptación:
- [ ] Desde la reunión o la serie, Valeria puede elegir un artefacto de una herramienta conectada y marcarlo como versión vigente.
- [ ] Teams genera una copia de solo lectura con el permiso de Valeria; nadie recibe acceso de edición a la herramienta.
- [ ] Antes de confirmar, Valeria ve la lista de participantes que van a poder abrirla, separados en internos y de otra organización.
- [ ] Si IT no habilitó la versión vigente para ese proveedor, para el grupo de Valeria o para externos (ver «IT controla la versión vigente»), Valeria lo ve antes de confirmar y la copia queda solo para quienes sí están habilitados.
- [ ] Si Valeria pierde el acceso al artefacto original, la copia deja de actualizarse y lo indica con la fecha de la última actualización.

Se basa en: insight 5 (lo mueve quien es dueño de la reunión), [solutions.md](../../opportunities/trabajo-fuera-de-la-reunion/solutions.md) A4.

### Martín lee la versión vigente durante la reunión

Como Martín, quiero abrir la versión vigente desde la reunión sin cuenta en la herramienta, para seguir lo que se está trabajando y leerlo con el tamaño que necesito.

Criterios de aceptación:
- [ ] Un interno sin licencia en la herramienta abre la versión vigente desde el panel de la reunión sin iniciar sesión fuera de Teams.
- [ ] Puede agrandar la vista hasta leer el texto más chico del artefacto.
- [ ] La vista no tiene ningún control de edición ni de comentario.
- [ ] Un participante anónimo (sin cuenta Microsoft) no ve la versión vigente y ve un mensaje que dice que necesita entrar con su cuenta.

Se basa en: insight 3 (la letra chica de jurídica: "¿me puedes acercar el texto de abajo?", Valentina sobre Paula).

### Martín encuentra la versión vigente después de la reunión

Como Martín, quiero encontrar la versión del cierre desde la reunión o la serie, para no trabajar sobre una versión vieja ni pedir el enlace.

Criterios de aceptación:
- [ ] Al terminar la reunión, la versión vigente se actualiza con el estado del artefacto al cierre y muestra la fecha y la hora de esa actualización.
- [ ] La versión vigente se puede abrir desde la reunión pasada y desde la serie, sin buscar en el chat ni en el mail.
- [ ] Si la serie tiene una reunión nueva, la serie muestra la versión más reciente y deja ver la de cada reunión anterior.
- [ ] Si alguien abre una copia guardada de una reunión anterior, la vista indica que no es la más reciente y lleva a la vigente.

Se basa en: insight 3 (trabajar sobre la versión vieja), insight 4 (lo hecho en la reunión queda atrapado en la reunión; Rosa Elena reenvía entre 10 y 15 enlaces por semana).

### Una invitada de otra organización ve la versión vigente

Como invitada de otra organización (sin persona todavía), quiero ver la versión vigente con mi cuenta de trabajo, para revisar lo acordado sin pedir una licencia en una herramienta que no es de mi empresa.

Criterios de aceptación:
- [ ] Una invitada de otro tenant de Microsoft 365 abre la versión vigente durante la reunión y después, con su cuenta de trabajo.
- [ ] Cada apertura queda registrada para IT del organizador: quién, de qué organización, cuándo.
- [ ] Cuando el organizador la saca de la serie, deja de poder abrir la versión vigente, incluso las de reuniones anteriores.

Se basa en: insight 3 (externos, 9/9 reuniones con problemas en la encuesta), brief de la oportunidad (accesos auditables).

### IT controla la versión vigente en su organización

Como Gustavo, quiero decidir para qué proveedores, grupos y tipos de participante se habilita la versión vigente, y que la copia quede bajo las políticas que ya administro, para dejarla llegar a externos sin abrir una vía de salida de datos que no puedo auditar.

Criterios de aceptación:
- [ ] Desde el centro de administración de Teams, IT activa o desactiva la versión vigente por proveedor (Miro, Mural, Figma, Jira) y por grupo de usuarios.
- [ ] El acceso de invitados de otra organización es un permiso aparte y viene desactivado por defecto; activarlo no cambia el acceso de los internos.
- [ ] La versión vigente solo se puede crear desde un conector que IT ya aprobó; si el conector no está aprobado, la conductora no ve la opción.
- [ ] La copia se guarda como un archivo de Microsoft 365 y le aplican las políticas de retención, eDiscovery, etiquetas de sensibilidad y DLP de la organización, incluido el bloqueo de copia o descarga si la etiqueta lo indica.
- [ ] Cada apertura, creación y actualización queda en el registro de auditoría unificado de Microsoft 365, no en un registro propio de la función.
- [ ] Si la conductora deja la organización o se borra el artefacto original, la copia sigue las reglas de retención de la organización y IT puede reasignarla o eliminarla.

Se basa en: [crítica de Gustavo](reviews/2026-12-14-2044-critique.md) (sintética), brief de la oportunidad (accesos auditables, cumplimiento regulatorio), Registro #13.

## Hipótesis

Creemos que quienes participan sin acceso a la herramienta (internos sin licencia e invitados de otra organización) en series recurrentes van a abrir la versión vigente después de la reunión y van a dejar de trabajar sobre versiones viejas, porque el costo de quedar afuera aparece después de la reunión y hoy no tienen dónde mirar la versión que quedó.

Estamos equivocados si, en las primeras 4 semanas de una serie con la versión vigente activa, menos del 50% de los participantes sin acceso la abre después de la reunión al menos una vez, o si en el 30% o más de sus participaciones igual piden edición, dictan o mandan cambios para que otro los transcriba (también si eso pasa solo entre los invitados de otra organización).

## Alternativas consideradas

Explorado en: [opportunities/trabajo-fuera-de-la-reunion/solutions.md](../../opportunities/trabajo-fuera-de-la-reunion/solutions.md)

- A1 `colaboracion-nativa` — discarded: el trabajo ya vive en otra herramienta (12/29, 6/7) y Whiteboard se abandona por persistencia, externos y escala, no por funciones.
- A2 `activar-apps-en-reunion` — en prueba en paralelo (T1): ataca el costo de entrar, el más bajo, y no da acceso a quien no tiene cuenta.
- A3 `resultado-que-viaja` — parked: vuelve si entrevistas reales confirman que el trabajo de después es copia mecánica.
- A5 `ritual-de-cierre` — parked: vuelve junto con A3.

## Probado antes de la spec

Probado en: [opportunities/trabajo-fuera-de-la-reunion/solution-tests.md](../../opportunities/trabajo-fuera-de-la-reunion/solution-tests.md)

- riskiest belief not tested (declared). Registro #9 sigue sin verificar.
- T2 concierge con enlace de solo lectura — passed (synthetic, rehearsal, n=27) y passed (synthetic, rehearsal, n=26, en el borde; con las reglas ajustadas daría change por los externos) · #9. No decide.
- T1, combinación (c) — failed (synthetic, rehearsal): ningún participante anónimo vio contenido. Por eso esta spec deja afuera a los anónimos.
- T2, cuando corra con datos reales, cubre la necesidad de ver y no editar. **No cubre la entrega:** en T2 el conductor manda el enlace por el chat; en esta spec la versión vigente aparece sola en la reunión y en la serie. La apertura después medida en T2 no aplica a esta versión.
- Registro #13 sin test. Antes de habilitar la parte de externos hace falta una conversación con IT de cuentas reales (mejor si incluye sectores regulados) que muestre los controles de «IT controla la versión vigente». Hasta entonces, la historia de la invitada de otra organización depende de un supuesto de viabilidad sin evidencia.

## Fuera de alcance

- Editar o comentar sobre la versión vigente. Dos casos lo piden: Héctor tuvo que completar el tablero (insight 3) y en el ensayo 2 de T2 una invitada tenía comentarios sin dónde dejarlos. Si los datos reales de T2 dan change por externos, la versión con comentarios necesita su propio test.
- Participantes anónimos sin cuenta Microsoft.
- Vista en vivo del proveedor dentro de la reunión (es A2).
- Exportar al formato oficial o al sistema de registro (es A3).

## Supuestos

Del registro en [overview.md](../../overview.md):

- [opportunity: trabajo-fuera-de-la-reunion] [viability] Registro #2: las herramientas que citan las cuentas que bajan de plan son de trabajo en reunión. Si es falsa, esta función no mueve la retención.
- [feature: version-vigente-invitados] [value] Registro #9: quienes participan sin acceso necesitan ver la versión vigente y en la mayoría de los casos no editarla.
- [feature: version-vigente-invitados] [feasibility] Registro #11: los proveedores permiten que Teams genere y actualice la copia de solo lectura.
- [feature: version-vigente-invitados] [viability] Registro #12: los proveedores que cobran por usuario no lo bloquean ni lo cobran aparte.
- [feature: version-vigente-invitados] [viability] Registro #13: IT permite que la copia llegue a externos si puede habilitarla por proveedor y por grupo, la copia queda bajo sus políticas de Microsoft 365 y cada apertura queda en el registro de auditoría unificado. Sin test. — responsable: PM, con IT de las cuentas como quien decide.
- [feature: version-vigente-invitados] [usability] Registro #14: quien participa sin acceso encuentra la versión vigente sin pedir el enlace.
- [feature: version-vigente-invitados] [value] Registro #15: a los invitados de otra organización también les alcanza con ver.
