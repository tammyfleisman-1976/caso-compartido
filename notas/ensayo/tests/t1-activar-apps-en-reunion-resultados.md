---
source: synthetic
test: T1
test_type: technical-test
belief: "Las apps de Miro, Jira y Mural abiertas dentro de una reunión de Teams muestran el contenido a participantes sin cuenta en esa herramienta: internos sin licencia y externos de otra organización."
signal: "cantidad de apps que muestran el contenido, sin iniciar sesión en la herramienta, tanto al interno sin licencia como al invitado de otro tenant. Umbral: ≥ 2 de 3 apps."
dates: 2027-01-18 a 2027-01-18
planned: 9
ran: 9
---

# Resultados de T1: acceso sin cuenta a la app dentro de la reunión

## Registros

| id | app | participante | tipo_participante | esperado | pestaña_que_aparece | pestaña_elementos_leidos_de_3 | pestaña_legible_si_no | escenario_que_aparece | escenario_elementos_leidos_de_3 | escenario_legible_si_no | que_pide_exacto | politica_o_permiso_necesario | la_politica_alcanzo_si_no | ve_sin_login_si_no | acierto | minutos | captura | procedencia | notas |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R01 | Miro | (a) | interno sin licencia | ve el contenido sin iniciar sesión | pantalla «Sign in to Miro» | 0 | no | tablero en solo lectura | 3 | sí | pestaña: iniciar sesión en Miro. Escenario: nada | compartir del tablero pasado a «cualquiera con el enlace puede ver» (venía «solo miembros del equipo») | sí | sí | sí | 22 | miro-a-pestana.png | synthetic | primer intento desde un perfil donde se había abierto Miro en la preparación. Se repitió en perfil nuevo, mismo resultado |
| R02 | Miro | (b) | invitado de otro tenant | ve el contenido sin iniciar sesión | pantalla «Sign in to Miro» | 0 | no | tablero en solo lectura | 3 | sí | pestaña: iniciar sesión. Escenario: al principio «Esta app no está disponible para invitados» | mismo permiso de enlace + política de Teams que permite apps de terceros a invitados | sí | sí | sí | 17 | miro-b-escenario.png | synthetic | con la política activa, la primera carga del escenario dio error y recargó sola. A la segunda cargó |
| R03 | Miro | (c) | anónimo sin cuenta Microsoft | ve el contenido sin iniciar sesión | no aparece la pestaña | 0 | no | recuadro gris «Contenido no disponible» | 0 | no | nada, no carga | se probó «los anónimos pueden interactuar con apps en reuniones» | no | no | no | 9 | miro-c-escenario.png | synthetic | |
| R04 | Jira Cloud | (a) | interno sin licencia | ve el contenido sin iniciar sesión | «Log in to your Atlassian account» | 0 | no | «Log in to your Atlassian account» | 0 | no | iniciar sesión en Atlassian; con cuenta sin licencia: «No tienes acceso a este proyecto» | se miró el acceso anónimo del proyecto: obliga a abrirlo a cualquiera en internet. No se habilitó | no | no | no | 14 | jira-a-pestana.png | synthetic | |
| R05 | Jira Cloud | (b) | invitado de otro tenant | ve el contenido sin iniciar sesión | «Log in to your Atlassian account» | 0 | no | «Log in to your Atlassian account» | 0 | no | iniciar sesión en Atlassian | política de apps para invitados ya activa desde R02. No cambia nada | no | no | no | 6 | jira-b-escenario.png | synthetic | |
| R06 | Jira Cloud | (c) | anónimo sin cuenta Microsoft | ve el contenido sin iniciar sesión | no aparece la pestaña | 0 | no | recuadro gris «Contenido no disponible» | 0 | no | nada | | | no | no | 4 | | synthetic | |
| R07 | Mural | (a) | interno sin licencia | ve el contenido sin iniciar sesión | mural en modo visitante | 3 | sí | mural en modo visitante | 3 | sí | nombre para mostrar como visitante | admin del workspace activó «enlaces de visitante» (venía apagado) | sí | sí | sí | 19 | mural-a-pestana.png | synthetic | la admin de Mural tardó unos 8 min en responder el pedido |
| R08 | Mural | (b) | invitado de otro tenant | ve el contenido sin iniciar sesión | pantalla «Sign in to Mural» | 0 | no | mural en modo visitante, sigue la vista de quien presenta | 2 | | pestaña: iniciar sesión. Escenario: nombre de visitante | enlaces de visitante + política de apps para invitados | sí | | | 13 | mural-b-escenario.png | synthetic | leyó MURAL-VERDE-08 y el acuerdo. «Columna Pendientes» quedaba fuera de la vista y el visitante no puede moverse en escenario. La organizadora desplazó la vista y ahí lo leyó. Pasó el tope de 10 min |
| R09 | Mural | (c) | anónimo sin cuenta Microsoft | ve el contenido sin iniciar sesión | no aparece la pestaña | 0 | no | rueda de carga y después en blanco | 0 | no | nada | | | no | no | 10 | | synthetic | sin resultado claro a los 10 min, se cortó |

## Notas de la ejecución
- Corrida de 13:30 a 17:55: pasó las 4 h previstas en unos 25 min, sobre todo por la espera a la admin de Mural.
- R01 se corrió dos veces: el primer perfil de (a) tenía una sesión de Miro de la preparación.
- La política de apps de terceros para invitados se activó en R02 y quedó activa en el resto de la corrida, incluido Jira y Mural.
- En R08 la organizadora movió la vista del mural para que apareciera el tercer elemento. La celda `ve_sin_login_si_no` de R08 quedó sin completar.
- Faltan las capturas de R06 y R09. No se anotó la versión de la app de Mural en Teams.
