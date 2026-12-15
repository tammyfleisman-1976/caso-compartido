# Correcciones

Registro de lo que el equipo corrigió de lo que propuso la IA, y por qué. Cada entrada marca también el cierre de una revisión de evidencia (`/review-evidence`).

## 2026-12-09

- Primera revisión de evidencia (cubre todo desde el inicio del repo). Sin correcciones.

- **Artifact:** [opportunities/trabajo-fuera-de-la-reunion/solutions.md](opportunities/trabajo-fuera-de-la-reunion/solutions.md)
  - **AI proposed:** probar A3 (`resultado-que-viaja`) y A4 (`version-vigente-invitados`) en paralelo. Atacan las dos ramas con el dolor más documentado (trabajo de después 10/12; quien queda afuera 7/7) y caen por creencias distintas. A2 quedaba en espera porque ataca el costo de entrar, que es el más bajo, y no resuelve el acceso de quien no tiene cuenta.
  - **Human decided:** probar A2 (`activar-apps-en-reunion`) y A4 en paralelo.
  - **Why:** A2 es más barata: campaña y guía para IT, sin software nuevo.

## 2026-12-14

- **Artifact:** [opportunities/trabajo-fuera-de-la-reunion/solution-tests.md](opportunities/trabajo-fuera-de-la-reunion/solution-tests.md) (T1 y T2, antes de la corrida real)
  - **AI proposed:** después de un ensayo sintético de los dos tests, revisar cuatro cosas del diseño antes de correrlos con personas y tenants reales.
  - **Human decided:** aplicar las cuatro. (1) En T1 vale el zoom de la propia app para leer los elementos de control, y si hizo falta se anota `legible = no`. (2) En T2, un comentario que el participante quiso dejar en el artefacto cuenta como cambio, y cada cambio se clasifica en `tipo_aporte`. (3) En T2 se agrega un umbral para externos (≥ 70% cubiertos con ver, base mínima de 10 participante-reunión, con una semana más si no se llega), con su rama de change. (4) Se registra la creencia #10, la habilitación de IT para A2.
  - **Why:** en el ensayo, el total de T2 pasaba por una sola fila y escondía que los externos, el grupo que motiva la oportunidad, quedaban en 59%. Las otras reglas dejaban casos sin resolver. Los umbrales cambian **antes** de ver datos reales: el ensayo es `synthetic` y no movió ninguna creencia.

- **Artifact:** [opportunities/trabajo-fuera-de-la-reunion/solution-tests.md](opportunities/trabajo-fuera-de-la-reunion/solution-tests.md) (T1 y T2, antes de la corrida real)
  - **AI proposed:** después del segundo ensayo sintético (datos de `notas/ensayo/tests/`), cerrar tres reglas de conteo que dejaban el resultado en manos de la interpretación.
  - **Human decided:** aplicarlas.
    1. **T1:** en escenario vale que quien presenta mueva la vista; no vale compartir pantalla ni dictar. El tope de 10 min cuenta el intento del participante, sin la espera por políticas; si lo supera sin leer los 3 elementos, `ve = no`. «Sin resultado» queda solo para fallas de la corrida.
    2. **T2:** una necesidad de cambio que el participante contó, aunque no la haya pedido ni mandado, cuenta como no cubierta.
    3. **T2:** el conductor usa el mensaje modelo sin agregar nada; los desvíos se anotan, las señales se calculan con y sin ese conductor, y si la decisión cambia, el test es inconclusive.
  - **Why:** en el ensayo 2, T1 quedó inconclusive por una fila que estas reglas no resolvían, y T2 pasaba o fallaba según cómo se contaran R14 y C3. Se fijan **antes** de ver datos reales: los dos ensayos son `synthetic`.
