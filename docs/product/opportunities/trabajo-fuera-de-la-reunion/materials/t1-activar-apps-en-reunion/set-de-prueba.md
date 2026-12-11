# T1 · Set de prueba y clave de respuesta

Test: [T1 en solution-tests.md](../../solution-tests.md#t1-activar-apps-en-reunion-acceso-sin-cuenta-a-la-app-dentro-de-la-reunión). Todo el contenido es **de ejemplo, no sensible**.

## Entorno

| Pieza | Qué tiene que ser | Anotar en la planilla |
|---|---|---|
| Tenant de prueba | Un tenant de Microsoft 365 con Teams, separado de producción. Las apps de Miro, Jira Cloud y Mural instaladas y permitidas para la organización. | Nombre del tenant, fecha |
| Tenant externo | Un segundo tenant de Microsoft 365, de otra organización, con acceso de invitados o federación habilitado hacia el tenant de prueba. | Nombre del tenant externo |
| Cuenta organizadora | Cuenta del tenant de prueba **con** cuenta y licencia en Miro, Jira Cloud y Mural. Es la dueña del contenido. | — |

## Las tres cuentas de participante

| Id | Tipo | Cómo se arma | Condición que hay que verificar antes |
|---|---|---|---|
| (a) | Interno sin licencia | Cuenta del tenant de prueba. | No tiene cuenta en Miro, Jira ni Mural con ese correo, y no inició sesión antes en ninguna desde ese navegador o cliente. |
| (b) | Invitado de otro tenant | Cuenta del tenant externo, invitada a la reunión por correo. | Ídem (a). |
| (c) | Anónimo | Entra por el enlace de la reunión sin iniciar sesión en Microsoft, con un nombre cualquiera. | Navegador en ventana privada, sin sesiones abiertas. |

Cada cuenta entra desde un navegador o perfil limpio, para que ninguna sesión guardada abra el contenido por su cuenta.

## Contenido de ejemplo y clave de respuesta

En cada herramienta, la cuenta organizadora crea un tablero o proyecto con **tres elementos de control**. Son la clave: si el participante los puede leer tal cual, «ve el contenido».

| Herramienta | Artefacto | Elemento de control 1 | Elemento de control 2 | Elemento de control 3 |
|---|---|---|---|---|
| Miro | Tablero «T1 prueba Miro» | Nota adhesiva: `MIRO-ROJO-17` | Nota adhesiva: `Acuerdo: revisar el martes` | Título de un marco: `Columna Pendientes` |
| Jira Cloud | Proyecto «T1 prueba Jira», con un tablero | Ticket con resumen: `JIRA-AZUL-42` | Ticket con resumen: `Acuerdo: revisar el martes` | Nombre de una columna: `Columna Pendientes` |
| Mural | Mural «T1 prueba Mural» | Nota adhesiva: `MURAL-VERDE-08` | Nota adhesiva: `Acuerdo: revisar el martes` | Título de un área: `Columna Pendientes` |

Reglas:

- El texto de control se escribe en tamaño por defecto de la herramienta, sin agrandar.
- El permiso de compartir del artefacto se deja **como viene por defecto** en la herramienta. Si para que alguien lo vea hubo que cambiarlo (por ejemplo, «cualquiera con el enlace»), eso se anota como política o permiso necesario.
- El código de cada herramienta (`MIRO-ROJO-17`, `JIRA-AZUL-42`, `MURAL-VERDE-08`) solo existe en ese artefacto: si el participante lo dice, lo está viendo ahí y no en la pantalla compartida de otro. Por eso **nadie comparte pantalla durante el test**.
