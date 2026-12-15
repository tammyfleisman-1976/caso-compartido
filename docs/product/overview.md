# Microsoft Teams

mode: existing · commercial

Herramienta de comunicación y colaboración de Microsoft 365: chat, reuniones, llamadas y archivos, integrada con Word, Excel, PowerPoint y Outlook. En el mercado desde 2017, en producción, con cientos de millones de usuarios activos mensuales. Se vende por licencia de usuario dentro de los planes de Microsoft 365 (Business Basic → Standard → Premium → Max).

## Para quién

- **Quien compra:** el área de IT de organizaciones que usan Microsoft 365. Contrata y despliega la herramienta; los empleados la reciben instalada.
- **Quien conduce:** Team Leads y mandos medios — la mayoría de quienes convocan y conducen reuniones.
- **Quien participa:** el resto de los empleados.
- **Dónde está el negocio:** las cuentas de más de 1.000 licencias son el 5% de las cuentas pero concentran el 58% de las licencias.

## Lo que sabemos

Fuente de todos los datos: brief del caso AFPM (entregado en clase), secciones de cuentas, venta y uso.

- Cuentas por tamaño: 71% con menos de 100 licencias; 24% entre 100 y 1.000; 5% con más de 1.000, que concentran el 58% de las licencias — brief, cuentas
- El salto de Business Premium a Business Max (capacidades avanzadas de reuniones) cuesta USD 8 por usuario por mes — brief §3
- Últimos 12 meses: 94% de las cuentas renovó; 2,4% subió de plan; 3,6% bajó de plan o no renovó — brief §3
- Uso por módulo: 82% de los usuarios activos participa en al menos una reunión semanal; chat diario 64%; archivos 31%; llamadas 1:1 22% — brief §4
- Usuario promedio del segmento corporativo: 11,4 h semanales en reuniones de Teams; 41% de las reuniones con más de 8 participantes; 23% superan la hora — brief §4
- Funciones de reunión (% de reuniones en que se usan): compartir pantalla 67%, chat de reunión 44%, reacciones 38%, grabación 21%, salas para grupos pequeños 9%, notas 8%, Whiteboard 5% — brief §4
- En el 29% de las reuniones de más de cinco participantes se comparte en el chat un enlace externo (Google Docs, Notion, Miro, Mural, FigJam, Jira, dashboards, presentaciones) — brief §4
- 37% de las organizaciones tiene además Slack o Google Chat activo en al menos un equipo — brief §4
- 46% de los tickets de soporte del módulo Archivos es "no encuentro el archivo" (los archivos viven en SharePoint) — brief §4
- Comentarios negativos post-reunión: audio/video 34%; demasiadas reuniones o muy largas 26%; colaboración durante la reunión 19%; notificaciones y ruido 12%; otros 9% — brief §4
- Cuentas que bajaron de plan o no renovaron citan, en orden: "pagamos por funciones que no usamos", "costo", "el equipo ya usa otras herramientas" (sin especificar) — brief §4

## Creencias no verificadas

Ordenadas por impacto × incertidumbre — la primera es la próxima a atacar. No hay apuesta definida: el trabajo es poner a prueba estas creencias.

1. [product] [value] Los Team Leads que llevan reuniones de más de 5 personas a Miro, Notion o Jira lo hacen porque las herramientas nativas (Whiteboard, notas) no resuelven su trabajo, no por desconocimiento ni por imposición del equipo. *Falsa si la mayoría no sabe que existen, o usa la externa porque "ahí ya vive el trabajo".*
   — weakened by [2026-12-09-2035-trabajo-fuera-de-la-reunion-entrevistas](evidence/insights/2026-12-09-2035-trabajo-fuera-de-la-reunion-entrevistas.md) (2026-12-09)
2. [opportunity: trabajo-fuera-de-la-reunion] [viability] En las cuentas de más de 100 licencias que bajaron de plan o no renovaron citando "el equipo ya usa otras herramientas", esas herramientas son mayoritariamente de trabajo en reunión (Miro, Notion, FigJam, Mural, Jira), no de chat (Slack, Google Chat). *Falsa si la mayoría se refiere a chat: entonces esta oportunidad no mueve la retención.*
3. [opportunity: trabajo-fuera-de-la-reunion] [value] Quienes conducen reuniones de más de 5 personas en cuentas de más de 100 licencias y sacan el trabajo a una herramienta externa pierden al menos 3 minutos por reunión en llevar a todos al enlace correcto, y en la mayoría de esas reuniones al menos un participante no puede entrar o llega tarde al tema. *Falsa si la mayoría dice que el cambio de herramienta no le cuesta nada, o que todos los participantes ya tienen acceso.*
   — weakened by [2026-12-09-2035-trabajo-fuera-de-la-reunion-entrevistas](evidence/insights/2026-12-09-2035-trabajo-fuera-de-la-reunion-entrevistas.md) (2026-12-09)
4. [product] [viability] IT de cuentas de más de 1.000 licencias pagaría USD 8 por usuario por mes por pasar de Premium a Max solo si eso le permite dar de baja herramientas externas (consolidación de costos), no por funciones de reunión nuevas. *Falsa si IT valora Max por las funciones sin mirar qué reemplaza.*
5. [product] [value] "Pagamos por funciones que no usamos" lo decide IT mirando métricas de uso, no lo que piden los empleados; por eso una función que los conductores no adoptan pone en riesgo la renovación aunque la valore la minoría que sí la usa. *Falsa si las bajas de plan las impulsan los managers de negocio y no IT.*
6. [product] [value] La adopción de una función de reunión entre los participantes depende de que el conductor la use; los participantes no adoptan funciones por su cuenta. *Falsa si encontramos funciones que crecen de abajo hacia arriba, desde participantes que no convocan.*
7. [product] [value] En el 37% de las organizaciones con Slack o Google Chat activo, los equipos lo eligieron porque Teams les resulta pesado para la conversación diaria, no por herencia de una herramienta previa o una adquisición. *Falsa si el Slack viene mayoritariamente de herencia o de clientes externos.*
8. [feature: activar-apps-en-reunion] [feasibility] Las apps de Miro, Jira y Mural abiertas dentro de una reunión de Teams muestran el contenido a participantes sin cuenta en esa herramienta: internos sin licencia y externos de otra organización. *Falsa si la app pide iniciar sesión o licencia en la herramienta externa para ver el contenido.*
9. [feature: version-vigente-invitados] [value] Quienes participan sin acceso a la herramienta externa (externos, sin licencia) necesitan ver y leer la versión vigente durante la reunión y después, y en la mayoría de los casos no necesitan editarla. *Falsa si la mayoría necesita cambiar el artefacto por su cuenta: pide edición, dicta cambios o los manda para que otro los transcriba.*
10. [feature: activar-apps-en-reunion] [viability] IT de las cuentas de más de 100 licencias habilita lo que la app necesita para que quienes no tienen cuenta vean el contenido dentro de la reunión: apps de terceros para invitados en Teams y enlaces abiertos en la herramienta («cualquiera con el enlace puede ver» en Miro, enlaces de visitante en Mural). *Falsa si la mayoría de IT bloquea esas políticas por seguridad o cumplimiento, sobre todo en sectores regulados.* (Registrada el 2026-12-14 a partir del ensayo sintético de T1; ninguna evidencia real todavía.)
11. [feature: version-vigente-invitados] [feasibility] Miro, Mural, Figma y Jira Cloud permiten que Teams genere, con el permiso del organizador, una copia de solo lectura legible del artefacto y la actualice al cierre de cada reunión. *Falsa si las APIs o los términos de los proveedores no permiten exportar o actualizar esa copia.*
12. [feature: version-vigente-invitados] [viability] Los proveedores que cobran por usuario no bloquean ni cobran aparte que una copia de solo lectura llegue a participantes sin licencia en su herramienta. *Falsa si los proveedores principales la bloquean o la condicionan a licencias de visualización.*
13. [feature: version-vigente-invitados] [viability] IT de las cuentas de más de 100 licencias permite que la copia de solo lectura llegue a invitados de otra organización si puede habilitarla por proveedor y por grupo (externos desactivado por defecto), la copia queda bajo sus políticas de Microsoft 365 (retención, etiquetas, DLP), cada apertura queda en el registro de auditoría unificado y el acceso se corta al salir de la serie. *Falsa si la mayoría de IT lo bloquea igual, sobre todo en sectores regulados.* — responsable: PM, con IT de las cuentas como quien decide. (Condición ampliada el 2026-12-14 tras la [crítica sintética de Gustavo](features/version-vigente-invitados/reviews/2026-12-14-2044-critique.md); sin test.)
14. [feature: version-vigente-invitados] [usability] Quienes participan sin acceso encuentran la versión vigente desde la reunión o la serie, sin pedir el enlace, la primera vez que la necesitan. *Falsa si la mayoría sigue pidiendo el enlace o una captura.*
15. [feature: version-vigente-invitados] [value] A los invitados de otra organización también les alcanza con ver: no piden edición ni mandan cambios en la mayoría de sus participaciones. *Falsa si el 30% o más de sus participaciones necesita cambiar el artefacto.* (Es la parte de la #9 que los dos ensayos de T2 dejaron en duda.)

**Primera a atacar: la #1.**
