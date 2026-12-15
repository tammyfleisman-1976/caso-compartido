# T2 · Cómo se completa y se lee la planilla

El umbral y la regla de decisión son los del diseño en [solution-tests.md](../../solution-tests.md); acá solo se dice cómo se calculan desde [planilla-de-captura.csv](planilla-de-captura.csv).

## Filas

Una fila por **participante-reunión**: cada participante sin acceso, en cada reunión a la que asistió. Quien no asistió a una reunión no tiene fila para esa reunión. La fila de ejemplo (`C1`, `C1-P1`) se reemplaza al empezar.

| Columna | Quién la completa | Valores |
|---|---|---|
| `conductor_id`, `conductor_con_externos_si_no`, `herramienta`, `forma_enlace` | equipo, en el arranque | `C1`…`C5`; sí / no; nombre; enlace / export PDF / export imagen |
| `reunion_n`, `fecha` | conductor | 1, 2, 3, 4; fecha |
| `participante_id`, `tipo_participante` | equipo, en el arranque | `C1-P1`…; externo / interno sin licencia |
| `procedencia` | equipo | `real` si es persona del segmento en su reunión de trabajo; `synthetic` si es un ensayo con colegas |
| `abrio_durante_si_no_no_se` | conductor | sí / no / no sé |
| `pidio_edicion_si_no` | conductor, y el equipo con la respuesta a la pregunta 2 | sí / no |
| `dicto_o_mando_cambio_si_no` | conductor (incluye cambios que le llegaron después), y el equipo con la pregunta 2 | sí / no |
| `trabajo_sobre_version_vieja_si_no` | conductor | sí / no |
| `que_necesitaba_cambiar` | conductor y equipo | texto libre, con las palabras del participante |
| `tipo_aporte` | equipo, al cerrar | corrección / dato o estado / comentario; vacío si no hubo cambio |
| `abrio_despues` | equipo, con la pregunta 1 | sí / no / sin respuesta |
| `participante_necesito_cambiar`, `como_lo_hizo` | equipo, con la pregunta 2 | sí / no / sin respuesta; texto |
| `cubierta_con_ver` | equipo, al cerrar | se calcula, ver abajo |

## `cubierta_con_ver` (una por fila)

`sí` si `pidio_edicion = no`, `dicto_o_mando_cambio = no` **y** `participante_necesito_cambiar` no es `sí`. En cualquier otro caso, `no`. Una necesidad de cambio que el participante no pidió ni mandó (por ejemplo, «tenía comentarios pero no sabía dónde dejarlos») también cuenta como no cubierta: ver no le alcanzó.

Las dos columnas juntan lo que vio el conductor y lo que respondió el participante: si cualquiera de las dos fuentes dice «sí», la columna es «sí».

**Qué cuenta como cambio:** cualquier cosa que el participante quiso dejar en el artefacto (una corrección, un dato, un estado o un comentario anclado a un elemento), la haya dictado, mandado por mail o por chat. Una pregunta u opinión que no pide tocar el artefacto no cuenta.

## Señal y umbral (copiados del diseño, no se tocan)

- **Base:** cantidad de filas `real`. Si es < 15 → `inconclusive`. Filas de externos: mínimo 10; si al cerrar las 2 semanas hay menos, se extiende una semana con los conductores que tienen externos; si aun así no llega → `inconclusive`.
- **Cobertura con ver** = filas con `cubierta_con_ver = sí` / total de filas.
- **Cobertura de externos** = filas de externos con `cubierta_con_ver = sí` / filas de externos.
- **Apertura después** = participantes distintos con al menos una fila `abrio_despues = sí` / participantes distintos sin acceso.

| Resultado | Decisión |
|---|---|
| Cobertura ≥ 70 %, cobertura de externos ≥ 70 % **y** apertura ≥ 50 % | continue |
| Cobertura ≥ 70 % **y** cobertura de externos < 70 % | change: A4 se acota a internos sin licencia, o una versión para externos según `tipo_aporte` (con comentarios si la mayoría son comentarios), con test propio |
| Cobertura ≥ 70 %, externos ≥ 70 % **y** apertura < 50 % | change: el problema es hacerlo llegar, no la vista |
| Cobertura entre 40 % y 69 % | change: mirar si la necesidad de editar se concentra en un tipo de participante o de aporte |
| Cobertura < 40 % | discard |

Las filas `synthetic` no entran en el cálculo.

**Desvíos del conductor:** si un conductor se apartó del guion (por ejemplo, presentó el enlace como parte de un estudio o pidió opiniones), sus filas se marcan en `notas` y las tres señales se calculan con y sin ese conductor. Si la decisión cambia al sacarlo, el test es `inconclusive`.

## Lo que se reporta además

- Cobertura y apertura por tipo de participante (externo / interno sin licencia), para la rama de change.
- La lista de `que_necesitaba_cambiar`, con el conteo por `tipo_aporte` y por tipo de participante.
- Cuántas filas con `trabajo_sobre_version_vieja = sí`.
- Cuántos participantes con `abrio_despues = sin respuesta`.
