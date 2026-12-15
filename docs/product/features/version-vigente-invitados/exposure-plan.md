# Plan de exposición: Versión vigente para invitados
created: 2026-12-14 21:05

Spec: [spec.md](spec.md) (borrador; evidencia sintética, creencia más riesgosa #9 sin test real)

## Hipótesis

Creemos que quienes participan sin acceso a la herramienta (internos sin licencia e invitados de otra organización) en series recurrentes van a abrir la versión vigente después de la reunión y van a dejar de trabajar sobre versiones viejas, porque el costo de quedar afuera aparece después de la reunión y hoy no tienen dónde mirar la versión que quedó.

Estamos equivocados si, en las primeras 4 semanas de una serie con la versión vigente activa, menos del 50% de los participantes sin acceso la abre después de la reunión al menos una vez, o si en el 30% o más de sus participaciones igual piden edición, dictan o mandan cambios para que otro los transcriba (también si eso pasa solo entre los invitados de otra organización).

## Secuencia de creencias

1. **Las conductoras marcan la versión vigente.** Sin ellas la función no arranca (insight 5). Si no la marcan, no hay nada que los participantes puedan abrir y las creencias 2 y 3 no se pueden leer.
2. **Los internos sin licencia la abren después de la reunión y les alcanza con ver.** Es el centro de la hipótesis y del supuesto #14. Se prueba primero con internos porque no depende de que IT habilite externos.
3. **A los invitados de otra organización también les alcanza con ver.** Es el supuesto #15, la parte de la #9 que los ensayos de T2 dejaron en duda. Solo se puede leer si la 2 se sostuvo: si los internos no la abren, una falla con externos no dice nada nuevo.

## Niveles

### Nivel 1 — La conductora marca la versión vigente y los internos la leen en la reunión

- **Qué se revela:** los controles de IT (por proveedor y por grupo; externos desactivado); la opción de la conductora para marcar un artefacto de una herramienta conectada como versión vigente, con la lista de quién la va a poder abrir; la vista de solo lectura con zoom, desde el panel de la reunión, para internos. **Sigue oculto:** la actualización al cierre, la versión vigente en la reunión pasada y en la serie, y el acceso de externos.
- **Creencia:** las conductoras de series recurrentes con participantes sin licencia marcan un artefacto como versión vigente en sus reuniones, en vez de seguir compartiendo pantalla o mandando enlaces.
- **Audiencia:** conductoras de series recurrentes (al menos semanales) que trabajan sobre un artefacto de Miro, Mural, Figma o Jira, con al menos un participante interno sin licencia, en organizaciones donde IT habilitó la función.
- **Duración:** 3 semanas (tres reuniones de una serie semanal).
- **Validación:** **Avanzar si** al menos el 40% de esas conductoras marca una versión vigente en 2 de sus primeras 3 reuniones. **Parar si** menos del 20% la marca en al menos una reunión, o si la mayoría la marca una vez y no vuelve. Entre 20% y 40%: revisar dónde está la opción y cómo se llama antes de abrir el nivel 2.

### Nivel 2 — La versión del cierre queda en la reunión y en la serie

- **Qué se revela:** todo lo del nivel 1, más la actualización al cierre con fecha y hora, el acceso desde la reunión pasada y desde la serie, el historial por reunión y el aviso cuando alguien abre una copia que ya no es la vigente. **Sigue oculto:** el acceso de externos.
- **Creencia:** los internos sin licencia abren la versión vigente después de la reunión, sin pedir el enlace, y les alcanza con verla para dejar de trabajar sobre versiones viejas.
- **Audiencia:** participantes internos sin licencia de las series del nivel 1 donde la conductora marcó una versión vigente.
- **Duración:** 4 semanas (la ventana que fija la hipótesis).
- **Validación:** **Avanzar si** al menos el 50% de esos participantes la abre después de la reunión al menos una vez desde la reunión o la serie, y en menos del 30% de sus participaciones piden edición, dictan o mandan cambios para que otro los transcriba. **Parar si** menos del 50% la abre después (el problema es encontrarla: revisar el punto de entrada, por ejemplo desde Outlook) o si el 30% o más pide editar (el problema es el valor: ver no alcanza, también para internos).

### Nivel 3 — Los invitados de otra organización la ven

- **Qué se revela:** todo lo del nivel 2, más el acceso de invitados de otro tenant de Microsoft 365, con cada apertura en el registro de auditoría unificado y el corte de acceso al salir de la serie. Solo en organizaciones donde IT active el permiso de externos.
- **Creencia:** a los invitados de otra organización también les alcanza con ver la versión vigente: la abren después de la reunión y no piden edición ni mandan cambios en la mayoría de sus participaciones.
- **Audiencia:** invitados de otra organización en series del nivel 2 que ya pasaron su validación, en organizaciones donde IT activó el acceso de externos.
- **Duración:** 4 semanas.
- **Validación:** **Avanzar si** al menos el 50% de los invitados la abre después de la reunión al menos una vez y menos del 30% de sus participaciones pide edición o manda cambios. **Parar si** el 30% o más pide editar o comentar: la versión con comentarios (fuera de alcance en la spec) necesita su propio test antes de seguir.

## Mecanismo de revelado

Se usa **desarrollo incremental**, como se pidió. Cada nivel se publica a toda la población de despliegue cuando está construido. Encaja así:

- **Los controles de IT reemplazan a los flags.** Como cada nivel llega a todas las organizaciones, los controles de IT tienen que estar en el nivel 1, no después. Funcionan como compuerta por organización, pero la decide IT y no el equipo: la muestra se elige sola.
- **Las audiencias son la población que se mide, no la que se expone.** Con incremental no se puede limitar un nivel a series recurrentes ni a participantes sin licencia; todos lo ven. Las validaciones se leen sobre ese subconjunto.
- **El nivel 3 queda sesgado.** Solo lo ven las organizaciones cuya IT activa externos, probablemente las menos reguladas. Un buen resultado ahí no dice cómo se comportan los invitados de bancos o aseguradoras.
- **Parar es caro.** Si un nivel falla, se retira para todos, lo que va en contra de que los niveles se acumulan. Con #9, #11 y #12 sin probar, publicar el nivel 1 a todos es una apuesta mayor que con flags.

## Validaciones en paralelo

- **#9 (T2 con datos reales).** Antes del nivel 1, idealmente: es la creencia más riesgosa y hoy solo tiene ensayos sintéticos. Si da change por externos, el nivel 3 no se abre sin comentarios.
- **#11 (factibilidad con proveedores).** Confirmar con Miro, Mural, Figma y Jira que Teams puede generar y actualizar la copia. Si alguno no lo permite, el nivel 1 sale sin ese proveedor.
- **#12 (viabilidad con proveedores).** Confirmar que no bloquean ni cobran aparte la copia para usuarios sin licencia. Tiene que estar cerrado antes del nivel 1, porque con incremental llega a todos.
- **#13 (IT de cuentas reales).** Conversación con IT, incluidos sectores regulados, sobre los controles y sobre cómo entran los externos (cuenta de invitado o B2B directo). Tiene que estar cerrada antes del nivel 3.
- **#2 (retención).** Que las herramientas que citan las cuentas que bajan de plan sean de trabajo en reunión. Si es falsa, los niveles pueden validar y la función igual no mueve la retención.

## Preguntas abiertas para el equipo de producto

- **¿Cómo se sabe quién es «participante sin acceso»?** Teams no sabe quién tiene licencia en Miro. Las validaciones de los niveles 2 y 3 dependen de ese dato. ¿Se infiere por quién no abre el artefacto original, se le pregunta a la conductora, o se mide sobre todos los participantes que abren la versión vigente?
- **¿Cómo se mide «pide edición, dicta o manda cambios»?** No es un evento del producto. Hace falta una encuesta corta, entrevistas o una muestra de chats con consentimiento.
- **¿Conviene empezar con un solo proveedor?** Con incremental, un proveedor (por ejemplo, el que más aparece en las entrevistas) baja el riesgo de #11 y #12 sin necesitar flags.
- **¿El nivel 1 espera a T2 con datos reales?** Si no espera, la creencia más riesgosa se prueba en producción con todos.
- **Pendientes de las críticas** (no aplicados en la spec): acceso desde Outlook, copiar números a Excel, cómo entran los externos y una métrica para el comprador. Si el nivel 2 falla por encontrarla, el acceso desde Outlook es lo primero que hay que revisar.
