---
created: 2026-12-09 20:31
source: survey
provenance: synthetic
opportunity: trabajo-fuera-de-la-reunion
beliefs: "#3 [value], #1 [product] [value]"
survey: docs/product/evidence/surveys/2026-12-09-0842-trabajo-fuera-de-la-reunion.md
results: docs/product/evidence/surveys/2026-12-09-0842-trabajo-fuera-de-la-reunion-respuestas-sinteticas.csv
n: 35 completas calificadas (18 Teams, 17 panel); 29 usaron herramienta externa
---

# Análisis: encuesta "trabajo fuera de la reunión"

> **Respuestas sintéticas.** No hay personas reales detrás (el archivo se llama `respuestas-sinteticas` y las fechas van del 2026-12-10 al 2027-01-07, posteriores a la creación de este análisis). Sirve para ensayar la lectura y las decisiones; **no es evidencia** y no confirma, contradice ni debilita ninguna creencia del overview.

## Base de respuestas

| | Teams | Panel |
|---|---|---|
| Registros | 19 | 21 |
| Descalificados | 0 | 4 (2 con menos de 100 empleados, 1 sin reuniones, 1 sin Teams) |
| Parciales excluidos | 1 (R036) | 0 |
| **Completas calificadas** | **18** | **17** |
| Usaron herramienta externa (Q1 ≠ «En ninguna») | 12 | 17 |
| Organizaciones de 100–999 (objetivo 30) | 9* | 5 |
| Organizaciones de 1.000 o más (objetivo 30) | 9 | 11 |

\* En Teams, los 2 «No sé» de S1 se reclasificaron con el campo oculto de licencias (890 y 140). En los 16 casos comparables, S1 coincide con las licencias.

- **Tasa de respuesta:** no calculable; el alcance de ambos canales es `unknown`.
- **Ninguna celda llega a 30: todo es direccional.** Los porcentajes son proporciones de muestras de 12 a 29.
- **Calidad:** R010 (panel) completó en 88 s con «No sé»/«No lo recuerdo» en todo: posible respuesta apurada. R018 y R037 trabajan para empresas de herramientas de colaboración (R1 = Sí): quedan en el análisis, fuera del pool de entrevistas.

## Los canales dan resultados opuestos

Hallazgo sobre la muestra antes que sobre el segmento.

| Entre quienes usaron herramienta externa | Teams (12) | Panel (17) | Total (29) |
|---|---|---|---|
| 3 min o más hasta tener a todos en el enlace (Q5) | 3 (25%) | 11 (65%) | 14 (48%) |
| Al menos un participante con problemas (Q6) | 4 (33%) | 14 (82%) | 18 (62%) |
| Personas de otra organización (Q4) | 1 | 8 | 9 (31%) |
| Reuniones de 16 o más personas (Q3) | 2 | 7 | 9 |

El canal Teams sobrerrepresenta a clientes que siguen y están conformes; el panel llega a empresas mixtas (13 de 17 usan Teams y otra plataforma) y con más externos. Buena parte de la diferencia la explican las reuniones con externos (ver O3).

## O1 — Frecuencia y costo (creencia #3)

- **Qué creíamos:** la #3 se sostiene si ≥50% tarda 3 min o más **y** ≥50% tiene al menos un participante con problemas.
- **Qué muestran los datos:**
  - Total en el límite: **48%** tarda 3 min o más; **62%** tiene participantes con problemas. La regla no se cumple por un caso.
  - Teams falla en las dos condiciones; el panel cumple las dos.
  - Frecuencia: 6 de 18 conductores de Teams no abrieron ninguna herramienta externa; en el panel, todos. En Teams el campo oculto acompaña: 10 de 12 usuarios tenían un enlace externo en el chat, pero también 2 de los 6 que dijeron «En ninguna» (lo compartió otra persona, o hay subreporte).
  - Por tamaño (confundido con canal): 1.000 o más → 61% tarda 3 min o más y 78% tiene problemas; 100–999 → 30% y 40%.
  - Sin externos el costo es bajo: 6 de 19 tardan 3 min o más y 9 de 19 tienen problemas. **Con externos: 8 de 9 y 9 de 9.**
- **Decisión:** la #3 no se sostiene tal como está escrita porque mezcla dos poblaciones. Reformularla en torno a las reuniones con externos antes de pasar a `/explore-solutions`.

## O2 — Causa (creencia #1)

| Causa principal (Q8, n = 29) | n |
|---|---|
| El trabajo ya estaba ahí | **12 (41%)**, la primera en ambos canales |
| Había participantes de otra organización | 5 |
| No se puede hacer bien dentro de Teams | 4 (todos panel) |
| Es la herramienta de mi equipo; no la elegí | 3 (todos Teams) |
| Queda guardado para después | 2 |
| Costumbre / No sabía / Otro (seguridad, herramienta auditada) | 1 c/u |

- **Qué creíamos:** las nativas no alcanzan. Regla previa: la #1 es falsa si la causa principal más frecuente es «ya estaba ahí» o «no sabía».
- **Qué muestran los datos:**
  - **Se cumple la condición de falsedad.** La insuficiencia de las nativas («no se puede hacer bien» + «probé y no funcionó») es la principal en 4 de 29.
  - En Q7 (múltiple), «ya estaba ahí» aparece en 21 de 29.
  - «Otro» = 2 de 29 menciones (7%), bajo el 15%: la lista de causas estaba bastante completa.
- **Conocimiento de las nativas (Q9, n = 35):**
  - Whiteboard: 4 no sabían que existe; **10 lo usaron y lo dejaron**.
  - Notas (Loop): 13 las usaron en el último mes (12 del canal Teams).
  - **Apps de otras empresas dentro de la reunión: 27 de 35 (77%) no sabían que existían.** La regla pedía que la mayoría no conociera Whiteboard *ni* las apps (solo 4 desconocen ambas), así que esa parte no se cumple; pero el desconocimiento de las apps es el dato más accionable.
- **Por qué dejaron Whiteboard o Loop (Q11, 8 respuestas):** después no se encontraba o no quedaba guardado (4); los externos no lo veían o quedaban en solo lectura (2); no escala con más de 30 personas o es lento (2); muy básico, sin plantillas (1). El abandono tiene que ver con **dónde queda el trabajo y quién puede entrar**, más que con funciones faltantes.
  - «La pizarra estaba buena para la retro pero despues no la encontraba nadie» (R006)
  - «los invitados no lo veían o les aparecía solo lectura, no volví a arriesgarme» (R003)
- **Decisión:** pierde fuerza «mejorar Whiteboard». Ganan **integrar donde ya vive el trabajo** (y dar a conocer las apps en reunión) y **resolver el acceso de externos**.

## O3 — Participantes de otras organizaciones

- 9 de 29 reuniones con externos, casi todas del panel (8).
- En ellas el costo es casi total: 8 de 9 tardan 3 min o más; 9 de 9 con problemas.
- «Había participantes de otra organización» es la segunda causa principal (5).
- Mecanismos en las abiertas: la empresa del cliente bloquea la herramienta, la invitación llega a spam, los externos no ven el chat de Teams, el cliente usa Google.
- **Decisión:** el acceso de externos entra en el alcance de la oportunidad; probablemente es su núcleo.

## Lo más difícil (Q10, 18 respuestas)

| Tema | Menciones | Cita |
|---|---|---|
| Externos no pueden entrar (bloqueo, otra cuenta, invitaciones) | 8 | «Los del cliente no podian entrar al Miro porque su empresa lo bloquea» (R003) |
| Faltan licencias de la herramienta externa → miran la pantalla | 4 | «no tienen usuario en monday porque las licencias son pocas, entonces ven mi pantalla y me dictan» (R027) |
| Permiso de edición / solo lectura | 3 | «Siempre hay uno que tiene solo lectura y tengo que salir a cambiarlo» (R009) |
| Cada uno ve otra cosa (filtros, pestañas) | 3 | «si mando el link cada uno ve otra cosa, filtros distintos» (R023) |
| Nada difícil | 3 | «Nada grave, es pegar el link del sprint en el chat y listo» (R001) |
| Grupos grandes: gente que se queda mirando | 1 | «hay siempre gente que se queda mirando» (R033) |

Patrón transversal: **quien conduce termina operando la herramienta por los demás** (R003, R021, R027).

## Insights (por impacto)

1. **El costo se concentra en las reuniones con externos.** Reformular la #3 y acotar el segmento. *Base: 8/9 y 9/9 con externos vs. 6/19 y 9/19 sin externos.*
2. **El trabajo ya vivía en la herramienta externa antes de la reunión.** El problema es traer a la reunión un trabajo que existe en otra parte, no la falta de una pizarra. Orienta la exploración hacia la integración. *Base: 12/29 causa principal, 21/29 menciones.*
3. **77% no conoce las apps dentro de la reunión.** La integración existe y no se conoce: lo más barato de probar. *Base: 27/35.*
4. **Whiteboard se abandona por persistencia, externos y escala, no por funciones.** *Base: 10/35 lo dejaron; en Q11, 8 de las 9 menciones apuntan a eso y 1 a falta de plantillas.*
5. **Licencias parciales de la herramienta externa.** Señal indirecta para la #4 (consolidación): IT podría estar pagando Miro, Monday o Power BI Pro para una parte del equipo. *Base: 4 menciones en Q10.*

## Preguntas abiertas para entrevistas

- ¿Por qué casi no hay externos en el canal Teams? ¿Las reuniones con clientes se hacen en otra plataforma?
- ¿Por qué nadie conoce las apps dentro de la reunión? ¿IT las bloquea?
- «Ya estaba ahí»: ¿hábito del equipo o decisión de la organización?
- Al abandonar Whiteboard, ¿pesa el miedo a quedar mal frente al cliente?

## Pool de entrevistas

Criterio: R1 = No, R2 = Sí y Q1 ≠ «En ninguna» → 9 personas. Contactos en el CSV de resultados. Contradictores primero.

| ID | Canal | Qué aporta |
|---|---|---|
| R011 | Teams | Contradice la #1 («herramienta de mi equipo») y la #3 (menos de 1 min, sin problemas) |
| R006 | Teams | Contradice la #1 («ya estaba ahí»); dejó Whiteboard porque no se encontraba |
| R024 | Teams | Contradice la #1 («ya estaba ahí») |
| R029 | Panel | Contradice la #1 («ya estaba ahí»); externos, Miro bloqueado en el cliente |
| R003 | Panel | Externos (O3); dejó Whiteboard en un taller con cliente |
| R007 | Panel | Externos (O3); más de 10 min, PI planning de más de 30 personas |
| R021 | Panel | Externos (O3); termina haciendo todo con pantalla compartida |
| R016 | Panel | Confirma la #1 («Whiteboard es muy básico») |
| R033 | Panel | Confirma la #1 (Whiteboard inusable con más de 30 personas) |

Hueco: solo 3 de 18 conductores del canal Teams aceptaron conversar.

## Creencias del overview

Con datos reales, la #1 quedaría `weakened` (la causa principal más frecuente es «ya estaba ahí») y la #3 `weakened` como está escrita (solo se sostiene con externos). Por ser respuestas sintéticas, **no se anota nada** en `overview.md`.
