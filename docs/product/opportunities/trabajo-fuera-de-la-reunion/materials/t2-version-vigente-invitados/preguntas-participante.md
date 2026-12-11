# T2 · Preguntas para el participante sin acceso

Se mandan por mensaje al final de cada semana, a cada participante sin acceso que estuvo en al menos una reunión esa semana. Las dos preguntas son las del diseño, sin agregar otras.

> Hola {nombre}, dos preguntas cortas sobre la reunión de {serie} de esta semana:
>
> 1. ¿Abriste el enlace de {artefacto} después de la reunión?
> 2. ¿Necesitaste cambiar algo del documento? ¿Cómo lo hiciste?
>
> Con una línea alcanza. ¡Gracias!

## Cómo se pasa a la planilla

| Respuesta | Columna | Valor |
|---|---|---|
| Pregunta 1: sí / no / no contestó | `abrio_despues` | `sí` / `no` / `sin respuesta` |
| Pregunta 2: no necesitó cambiar nada | `participante_necesito_cambiar` | `no` |
| Pregunta 2: necesitó y se lo mandó o dictó a alguien | `participante_necesito_cambiar` + `dicto_o_mando_cambio` | `sí` + `sí` |
| Pregunta 2: necesitó y pidió poder editar | `participante_necesito_cambiar` + `pidio_edicion` | `sí` + `sí` |
| Pregunta 2: necesitó y no lo hizo | `participante_necesito_cambiar` | `sí`, y en `que_necesitaba_cambiar` lo que dijo |
| Pregunta 2: no contestó | `participante_necesito_cambiar` | `sin respuesta` |

En `que_necesitaba_cambiar` va lo que dijo, con sus palabras.
