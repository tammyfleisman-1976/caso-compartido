# T1 · Guion de ejecución

Test técnico, sin usuarios. Lo ejecuta una persona de tech. Tiempo total: una tarde, ≤ 4 h. Lo que se registra va a [planilla-de-captura.csv](planilla-de-captura.csv); el entorno y la clave están en [set-de-prueba.md](set-de-prueba.md).

## 0. Preparación (≤ 60 min)

1. Armar el entorno y las tres cuentas según el set de prueba. Verificar la condición de cada cuenta (sin cuenta en las herramientas, navegador limpio).
2. Crear los tres artefactos de ejemplo con sus elementos de control, desde la cuenta organizadora.
3. Anotar en la planilla, por cada app: la versión o fecha de la app en Teams y las políticas de IT con que arranca el tenant (punto de partida).
4. Programar una reunión de Teams desde la cuenta organizadora e invitar a (a) y (b). Guardar el enlace para (c).

## 1. Corrida por app (≈ 40 min por app; repetir para Miro, Jira Cloud y Mural)

Una app por vez. La cuenta organizadora abre la reunión y conecta las tres cuentas de participante.

**Modo pestaña**

1. La organizadora agrega la app como pestaña de la reunión y elige el artefacto de ejemplo.
2. Cada participante, (a), (b) y (c), abre la pestaña. Nadie comparte pantalla.
3. Por cada participante, anotar en la planilla, en las columnas de *pestaña*:
   - qué aparece al abrir: el contenido, un pedido de inicio de sesión, un pedido de licencia o permiso, un error, o la pestaña no está disponible;
   - si aparece el contenido, cuántos de los 3 elementos de control lee tal cual el participante (los dicta en voz alta o los escribe en el chat);
   - si es legible: se leen los textos de control sin hacer zoom de pantalla.
4. Si algo bloquea, **no** iniciar sesión en la herramienta con la cuenta del participante: eso cuenta como «pide login». Se anota qué pidió, exacto, y se pasa al siguiente.

**Modo escenario**

5. La organizadora comparte la app en el escenario de la reunión (no compartir pantalla: la opción de la app).
6. Repetir los pasos 2 a 4 y anotar en las columnas de *escenario*.

**Si hay una política que destraba**

7. Si un participante quedó bloqueado y existe una política de IT o un permiso del artefacto que podría destrabarlo (por ejemplo, permitir apps de terceros a invitados, acceso anónimo a apps, compartir «cualquiera con el enlace»), habilitarla, repetir solo ese caso y anotar en *política necesaria* cuál fue y si alcanzó. Una política habilitada se deja habilitada para el resto de la corrida y se anota.
8. Tope: 10 minutos por combinación, contados desde que el participante entra a la reunión. No cuenta el tiempo de espera para habilitar una política o un permiso, que se anota aparte. Si en 10 minutos no leyó los 3 elementos, `ve_sin_login = no` y se anota lo que se probó. «Sin resultado» queda solo para cuando la combinación no se pudo correr (falla de la cuenta, del tenant o de la conexión) y se repite.
9. En escenario, quien presenta puede navegar el artefacto como lo haría en una reunión: desplazar la vista, ir a un marco o área. No vale que comparta pantalla, cambie permisos ni le dicte al participante. Si hizo falta mover la vista, se anota en `notas`.

## 2. Cierre (≤ 15 min)

1. Revisar que las 9 filas de la planilla estén completas en los dos modos.
2. Calcular el resultado con [calculo.md](calculo.md).
3. Guardar capturas de pantalla de cada pedido de login, licencia o permiso, con el nombre `{app}-{participante}-{modo}.png`, junto a la planilla.

## Qué no se hace

- No se invita a usuarios reales ni se usa contenido real.
- No se prueba otra herramienta, otra forma de entrar ni otra función de la app.
- No se escribe la guía para IT ni la campaña: la lista de políticas que salga de acá es insumo, no la guía.
