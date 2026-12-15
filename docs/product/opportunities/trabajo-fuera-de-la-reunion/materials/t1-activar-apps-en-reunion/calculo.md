# T1 · Cómo se lee la planilla

El umbral y la regla de decisión son los del diseño en [solution-tests.md](../../solution-tests.md); acá solo se dice cómo se calculan desde [planilla-de-captura.csv](planilla-de-captura.csv).

## Encabezado de la corrida

Antes de las filas, anotar: quién ejecutó, fecha, tenant de prueba, tenant externo, versión o fecha de cada app, políticas de IT de partida. Procedencia: `real` (es una corrida técnica sobre el producto real; no hay participantes sintéticos).

## Columna `ve_sin_login` (una por fila)

`sí` cuando, en **pestaña o en escenario**, se cumplen las dos cosas:

1. aparece el contenido sin iniciar sesión en la herramienta, y
2. el participante lee los **3 de 3** elementos de control. Vale el zoom de la propia app (la vista de Miro, Jira o Mural); el zoom del sistema o de pantalla no vale. Si hizo falta zoom, `legible = no` y se anota en `notas`: no cambia `ve_sin_login`, pero se reporta aparte. En escenario vale que quien presenta mueva la vista para mostrar un elemento; no vale compartir pantalla ni dictarlo. Todo dentro del tope de 10 minutos de intento: si no los leyó en ese tiempo, `ve_sin_login = no`. La espera por una política no cuenta en el tope.

Si hizo falta una política o un permiso para llegar ahí, sigue siendo `sí`, y la política queda anotada: el diseño pide registrarla, no la descuenta. En cualquier otro caso, `no`.

## Señal

Por app: la app **cuenta** si `ve_sin_login = sí` en la fila (a) **y** en la fila (b).

Señal = cantidad de apps que cuentan (0 a 3).

La fila (c) no entra en la señal; se informa aparte como insumo para la factibilidad de A4.

## Umbral y decisión (copiados del diseño, no se tocan)

| Resultado de la planilla | Decisión |
|---|---|
| ≥ 2 de 3 apps cuentan (muestran a (a) y a (b)) | continue |
| Las apps muestran el contenido solo a internos (a), no a (b) | change: A2 se acota a reuniones internas, con test de valor propio |
| Ninguna app muestra el contenido sin cuenta en la herramienta | discard |

Cualquier combinación que no caiga en una fila de la tabla se reporta tal cual a `/analyze-solution-tests`, sin forzarla.

Si alguna fila (a) o (b) quedó «sin resultado» y eso puede cambiar la señal, el test es `inconclusive`.

## Lo que se reporta además

- La lista de políticas o permisos que hubo que habilitar, por app y tipo de participante.
- Qué pidió cada app cuando bloqueó (login, licencia, permiso), con la captura.
- Las 3 filas (c).
