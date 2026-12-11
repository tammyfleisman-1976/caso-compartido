---
created: 2026-12-03 21:45
status: framed
segment: Team Leads y mandos medios de cuentas de más de 100 licencias que conducen reuniones de más de 5 personas y sacan el trabajo a herramientas externas
personas: valeria-sosa, martin-ibarra, gustavo-ferreyra, lucia-benitez
---

# Oportunidad: el trabajo de la reunión vive fuera de la reunión

Quienes conducen reuniones de más de 5 personas en cuentas de más de 100 licencias sacan el trabajo de la reunión a herramientas externas (Miro, Notion, Jira, FigJam…). Eso obliga a copiar a mano el trabajo antes y después de la reunión, deja afuera a quienes no tienen acceso (sobre todo externos), que después trabajan sobre una versión vieja, y, del lado de la cuenta, alimenta el "el equipo ya usa otras herramientas" que aparece entre los motivos de baja. Por qué ahora: es el motivo de baja que más directamente toca a reuniones (82% de los usuarios activos está en al menos una reunión semanal), y la creencia #1 del registro, la primera a atacar, apunta justo a esta conducta.

## Segmento y personas

- Valeria Sosa (primary): sufre el problema. Conduce, abre el enlace externo, pierde tiempo al inicio y depende de integraciones que IT puede bloquear.
- Martín Ibarra (secondary): sufre el problema como participante. Sin cuenta ni permisos, llega tarde al tema.
- Gustavo Ferreyra (tertiary): no sufre el problema. Responde la viabilidad: paga las herramientas externas y decide la renovación mirando métricas de uso.
- Lucía Benítez (negative): no sufre el problema como carencia de Teams. Tiene la conducta por decisión de operación y marca el límite del alcance.
- Falta: quien decide la licencia en cuentas de 100 a 1.000 licencias, probablemente sin un IT dedicado que consolide costos. Sin esa persona, la creencia de viabilidad se mira solo con los ojos de una cuenta grande.

## Señales

| Señal                                                                                                                                         | Procedencia | Fuente                       |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | ---------------------------- |
| 29% de las reuniones de más de 5 personas comparte un enlace externo (Docs, Notion, Miro, Mural, FigJam, Jira, dashboards)                    | unverified  | brief del caso AFPM §4       |
| "Colaboración durante la reunión" = 19% de los comentarios negativos post-reunión                                                             | unverified  | brief del caso AFPM §4       |
| Whiteboard se usa en el 5% de las reuniones y notas en el 8%: las nativas existen y casi no se usan                                           | unverified  | brief del caso AFPM §4       |
| 41% de las reuniones tiene más de 8 participantes; 11,4 h semanales en reuniones (segmento corporativo)                                       | unverified  | brief del caso AFPM §4       |
| "El equipo ya usa otras herramientas" entre los motivos de baja de plan o no renovación (sin especificar cuáles)                              | unverified  | brief del caso AFPM §4       |
| Quien conduce casi no pierde tiempo llevando a su equipo al enlace; el costo está en copiar a mano antes y después (40 min–2 h por reunión) y en quien queda afuera cuando hay externos | synthetic   | personas/valeria-sosa.md; evidence/insights/2026-12-09-2035-trabajo-fuera-de-la-reunion-entrevistas.md |
| Quien participa no tiene cuenta en la herramienta externa, pide permisos y llega tarde al tema                                                | synthetic   | personas/martin-ibarra.md    |
| IT descubre Miro y Notion en la tarjeta corporativa y quiere consolidarlos                                                                    | synthetic   | personas/gustavo-ferreyra.md |
| Contraseñal: "pagamos por funciones que no usamos" es el primer motivo de baja; sumar funciones que no se adoptan puede empeorar la retención | unverified  | brief del caso AFPM §4       |

## Resultado de negocio

Comercial, retención: reducir las bajas de plan y las no renovaciones (3,6% de las cuentas en los últimos 12 meses) cuyo motivo es "el equipo ya usa otras herramientas", en cuentas de más de 100 licencias. Efecto secundario posible: upgrade de Premium a Max (USD 8 por usuario por mes), sujeto a la creencia #4 del registro (consolidación de costos).

## Restricciones

- Cumplimiento regulatorio en industrias como banca y seguros: retención de datos, grabaciones y accesos auditables (synthetic: gustavo-ferreyra).
- IT aprueba o bloquea integraciones de terceros dentro de Teams (synthetic: gustavo-ferreyra, valeria-sosa).
- Los cambios de plan pasan por compras de 3–4 meses y se renuevan cada año: el efecto en retención se ve en ciclos de renovación, no en semanas (synthetic: gustavo-ferreyra).

## Creencias

Referencias al registro en `docs/product/overview.md`:

- [opportunity: trabajo-fuera-de-la-reunion] [viability] En las cuentas de más de 100 licencias que bajaron de plan o no renovaron citando "el equipo ya usa otras herramientas", esas herramientas son mayoritariamente de trabajo en reunión (Miro, Notion, FigJam, Mural, Jira), no de chat. (Registro #2)
- [opportunity: trabajo-fuera-de-la-reunion] [value] Quienes conducen reuniones de más de 5 personas en cuentas de más de 100 licencias y sacan el trabajo a una herramienta externa pierden al menos 3 min por reunión en llevar a todos al enlace correcto, y en la mayoría de esas reuniones al menos un participante no puede entrar o llega tarde al tema. (Registro #3)
- Relacionadas, del producto: #1 (por qué se van: insuficiencia de las nativas vs. desconocimiento o imposición), #4 (IT pagaría Max solo por consolidación), #5 (IT decide la baja mirando métricas de uso), #6 (la adopción depende de quien conduce), #7 (el origen del Slack).

## Agenda de investigación

| Creencia                              | Instrumento                                                                                                                                                                                                               | Decisión que desbloquea                                                                 | Para cuándo            |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ---------------------- |
| [viability] registro #2               | Datos propios: notas de cuenta y de Customer Success de las bajas de cuentas de más de 100 licencias, clasificando "otras herramientas" en reunión vs. chat                                                               | Seguir con esta rama o descartarla (si es chat, la retención la mueve otra oportunidad) | 2026-12-17 (propuesta) |
| [viability] registro #2               | `/research-market`: consolidación de SaaS de colaboración en cuentas medianas y grandes                                                                                                                                   | Contexto de qué compra IT y qué da de baja                                              | 2026-12-17 (propuesta) |
| [value] registro #3 + #1 del producto | `/design-survey` a quienes conducen en cuentas de más de 100 licencias: frecuencia del enlace externo, minutos perdidos, participantes afuera, por qué la externa (insuficiencia / ahí vive el trabajo / desconocimiento) | Si el costo es real y su causa es atacable desde Teams, pasar a `/explore-solutions`    | 2027-01-15 (propuesta) |
| [value] registro #3 + #1 del producto | `/design-interview` con opt-ins de la encuesta (priorizando a quienes contradicen la creencia) y a participantes tipo Martín                                                                                              | Por qué se van y qué hacen hoy; insumo para comparar alternativas                       | 2027-01-31 (propuesta) |

## Ideas candidatas (no evaluadas)

- Herramientas colaborativas integradas en la reunión (la formulación original de la oportunidad). → `discarded` en [solutions.md](solutions.md) (A1, 2026-12-09)
