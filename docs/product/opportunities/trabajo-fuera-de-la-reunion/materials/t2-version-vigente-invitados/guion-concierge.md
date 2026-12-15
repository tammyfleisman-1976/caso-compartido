# T2 · Guion del concierge

Test: [T2 en solution-tests.md](../../solution-tests.md#t2-version-vigente-invitados-concierge-con-enlace-de-solo-lectura). El equipo hace a mano lo que haría la funcionalidad: tener lista, antes y después de cada reunión, una versión vigente de solo lectura para quien no tiene acceso. Duración: 2 semanas por conductor (de 2 a 4 reuniones). Si al cerrar hay menos de 10 participante-reunión de externos, los conductores con externos siguen una semana más.

Piezas: [mensaje-reclutamiento.md](mensaje-reclutamiento.md) · [instrucciones-enlace.md](instrucciones-enlace.md) · [mensaje-modelo.md](mensaje-modelo.md) · [preguntas-participante.md](preguntas-participante.md) · [planilla-de-captura.csv](planilla-de-captura.csv) · [calculo.md](calculo.md)

## Roles

- **Conductor:** quien conduce la reunión recurrente. Manda el enlace y completa la planilla.
- **Equipo:** una persona de producto por conductor. Arma y actualiza el enlace, junta las respuestas y cuida que el test se haga como está diseñado.
- **Participante sin acceso:** externo de otra organización o interno sin licencia en la herramienta. Recibe el enlace y contesta dos preguntas por semana.

## 0. Arranque con cada conductor (una llamada de 30 min, antes de la primera reunión)

1. Confirmar que la serie cumple el criterio: semanal o quincenal, más de 5 personas, al menos una sin acceso a la herramienta.
2. Listar a los participantes sin acceso. A cada uno se le da un id (`C1-P1`, `C1-P2`…) y se anota si es externo o interno sin licencia. La lista con los nombres queda en manos del equipo, **fuera del repo**; en la planilla van solo los ids.
3. Elegir la forma del enlace con [instrucciones-enlace.md](instrucciones-enlace.md): enlace de solo lectura de la herramienta o export en una URL fija. Que el conductor confirme que su organización permite compartir ese contenido con esos participantes. Si no lo permite, la serie no entra al test.
4. Acordar las reglas del test:
   - nadie sin acceso recibe permiso de edición mientras dura;
   - si un participante sin acceso necesita cambiar algo, se hace como siempre (lo dicta, lo manda por correo, lo pide), y el conductor lo anota;
   - el conductor completa la planilla el mismo día de la reunión.
5. Pasarle el [mensaje-modelo.md](mensaje-modelo.md) y mostrarle la planilla. Pedirle que lo use **tal cual**: que no presente el enlace como parte de un estudio, no pida opiniones ni recuerde a nadie que lo abra. Explicarle por qué: si lo presenta distinto, cambia lo que se mide.

## 1. Antes de cada reunión (equipo, ≤ 30 min, hasta 2 h antes)

1. Abrir el artefacto vigente con el acceso del conductor.
2. Si es enlace de la herramienta: verificar que muestra la versión actual y que abre sin iniciar sesión, desde una ventana privada.
3. Si es export: generar el PDF o la imagen y reemplazar el archivo en la URL fija (la URL no cambia). Verificar desde una ventana privada.
4. Avisarle al conductor «listo» por mensaje.

Lo que ve el participante: nada nuevo todavía.

## 2. Durante la reunión (conductor)

1. Al inicio, manda el enlace en el chat de la reunión con el mensaje modelo de apertura.
2. Conduce como siempre. No muestra ni explica nada extra, ni insiste para que abran el enlace.
3. Anota mentalmente o en papel: quién dijo que lo estaba mirando, quién pidió editar, quién dictó un cambio para que otro lo escribiera, quién habló de una versión vieja.
4. Al cerrar, manda de nuevo el enlace con el mensaje modelo de cierre.

Lo que ve el participante: el enlace en el chat, dos veces. Al abrirlo, la versión vigente, en solo lectura.

## 3. Después de cada reunión

- **Equipo, ≤ 30 min, el mismo día:** si es export, generar la versión de después de la reunión y reemplazarla en la URL fija. Si es enlace de la herramienta, no hay nada que hacer.
- **Conductor, ≤ 10 min, el mismo día:** completar una fila por participante sin acceso presente en la reunión (ver planilla). Si en los días siguientes un participante le manda un cambio para que lo transcriba, agrega «sí» en esa fila.

## 4. Al final de cada semana (equipo, ≤ 15 min)

1. Mandarle a cada participante sin acceso las dos preguntas de [preguntas-participante.md](preguntas-participante.md), por mensaje, desde el conductor o desde el equipo con el conductor en copia.
2. Pasar las respuestas a la planilla, en las filas de las reuniones de esa semana.
3. Si alguien no contesta en 2 días hábiles, un recordatorio. Si sigue sin contestar, se anota «sin respuesta».

## 5. Cierre del test (equipo)

1. Revisar que haya una fila por participante-reunión y que estén completas. Anotar todo desvío del guion por conductor (otro mensaje, explicaciones, pedidos de opinión, recordatorios), para el cálculo con y sin ese conductor.
2. Calcular con [calculo.md](calculo.md).
3. Agradecerle al conductor y a los participantes. Avisarles que el enlace deja de actualizarse; quitar el export de la URL fija si así se acordó.

## Qué no se hace

- No se integra nada con Teams, no se habilitan comentarios ni edición, no se diseña ni se marca la vista.
- No se le explica al participante qué se está probando más allá del mensaje modelo: no se le pregunta si le gusta.
- No se reemplaza el artefacto por otro ni se cambia cómo trabaja la reunión.
