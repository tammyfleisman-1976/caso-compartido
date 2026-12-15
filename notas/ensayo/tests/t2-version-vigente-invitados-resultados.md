---
source: synthetic
test: T2
test_type: concierge
belief: "Quienes participan sin acceso a la herramienta externa (externos, sin licencia) necesitan ver y leer la versión vigente durante la reunión y después, y en la mayoría de los casos no necesitan editarla."
signal: "participante-reunión «cubierta con ver» = no pidió edición ni dictó ni mandó un cambio para que otro lo transcribiera. Umbral: ≥ 70% de los participante-reunión cubiertos con ver, **y** ≥ 50% de los participantes sin acceso abrió el enlace después de la reunión al menos una vez. Además, entre externos: ≥ 70% de sus participante-reunión cubiertos con ver. Base mínima: 15 participante-reunión en total y 10 de externos; si al cerrar las 2 semanas hay menos de 10 de externos, se extiende una semana con los conductores que tienen externos; si aun así no llega, inconclusive."
dates: 2027-01-25 a 2027-02-12
planned: 5
ran: 5
---

# Resultados de T2: concierge con enlace de solo lectura

## Registros

| id | participante | rol y empresa | procedencia | conductor_id | conductor_con_externos_si_no | herramienta | forma_enlace | reunion_n | fecha | tipo_participante | abrio_durante_si_no_no_se | pidio_edicion_si_no | dicto_o_mando_cambio_si_no | trabajo_sobre_version_vieja_si_no | que_necesitaba_cambiar | tipo_aporte | abrio_despues | participante_necesito_cambiar | como_lo_hizo | cubierta_con_ver | cita | notas del observador |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R01 | C1-P1 | gerente de proyecto senior, Vértice Consultores (consultoría) | synthetic | C1 | sí | Miro | enlace | 1 | 2027-01-26 | externo | sí | no | no | no | | | sí | no | | | «Lo tenía abierto en la otra pantalla, lo iba siguiendo.» | dijo en voz alta que lo estaba mirando |
| R02 | C1-P1 | gerente de proyecto senior, Vértice Consultores (consultoría) | synthetic | C1 | sí | Miro | enlace | 2 | 2027-02-02 | externo | sí | no | sí | no | «sumar dos prioridades nuevas del cliente» | dato o estado | no | sí | se las dictó al conductor al final | | «Anota esto: lo de facturación y lo del portal van arriba.» | las dictó con el tablero abierto |
| R03 | C1-P1 | gerente de proyecto senior, Vértice Consultores (consultoría) | synthetic | C1 | sí | Miro | enlace | 3 | 2027-02-09 | externo | no sé | no | no | no | | | sí | no | | | «Sí, lo vi el jueves para preparar lo del cliente.» | |
| R04 | C1-P2 | analista funcional semi-senior, Vértice Consultores (consultoría) | synthetic | C1 | sí | Miro | enlace | 1 | 2027-01-26 | externo | sí | no | no | no | | | no | no | | | «Dale, lo miro a la tarde con calma.» | dijo que lo miraba después |
| R05 | C1-P2 | analista funcional semi-senior, Vértice Consultores (consultoría) | synthetic | C1 | sí | Miro | enlace | 3 | 2027-02-09 | externo | no | no | no | sí | | | no | no | | | «Yo tengo la captura del otro día, uso esa.» | faltó a la reunión 2. Habló de la captura de la reunión 1 |
| R06 | C2-P1 | líder técnico senior, DevNorte (desarrollo de software) | synthetic | C2 | sí | Jira Cloud | export PDF | 1 | 2027-01-25 | externo | sí | sí | sí | no | «cambiar la estimación de cuatro tickets» | dato o estado | no | sí | pidió acceso; como no se lo dieron, mandó las estimaciones por chat | | «Con el PDF no puedo hacer nada, necesito tocar los tickets.» | pidió edición en el chat a los 5 min |
| R07 | C2-P2 | QA senior, DevNorte (desarrollo de software) | synthetic | C2 | sí | Jira Cloud | export PDF | 1 | 2027-01-25 | externo | sí | no | no | no | | | sin respuesta | sin respuesta | | | | cámara apagada, casi no habló |
| R08 | C2-P3 | analista de negocio semi-senior, Seguros Litoral (seguros) | synthetic | C2 | sí | Jira Cloud | export PDF | 1 | 2027-01-25 | interno sin licencia | no | no | no | no | | | sí | no | | | «Lo abrí después para ver en qué sprint caía lo mío.» | |
| R09 | C2-P1 | líder técnico senior, DevNorte (desarrollo de software) | synthetic | C2 | sí | Jira Cloud | export PDF | 2 | 2027-02-01 | externo | sí | no | no | sí | | | no | no | | | | el PDF nuevo se subió 20 min después de empezar. Hasta entonces el enlace mostraba el de la semana anterior |
| R10 | C2-P3 | analista de negocio semi-senior, Seguros Litoral (seguros) | synthetic | C2 | sí | Jira Cloud | export PDF | 2 | 2027-02-01 | interno sin licencia | sí | no | sí | sí | «pasar a Hecho la historia de la cotización» | dato o estado | sí | sí | se lo dijo al conductor en la reunión | | «Eso ya salió, pásalo a hecho.» | miraba el PDF viejo |
| R11 | C2-P1 | líder técnico senior, DevNorte (desarrollo de software) | synthetic | C2 | sí | Jira Cloud | export PDF | 3 | 2027-02-08 | externo | sí | no | sí | no | «mover tres tickets a En revisión y cambiar una estimación» | dato o estado | no | sí | mandó un mail al conductor con los cambios | | «Te mando por mail los estados, así es más rápido.» | semana de extensión |
| R12 | C2-P2 | QA senior, DevNorte (desarrollo de software) | synthetic | C2 | sí | Jira Cloud | export PDF | 3 | 2027-02-08 | externo | sí | no | no | no | preguntó si el ticket 214 seguía bloqueado | | no | no | | | «¿El 214 sigue bloqueado? Porque nosotros ya lo destrabamos.» | faltó a la reunión 2. Después de la respuesta el conductor pasó el 214 a En curso |
| R13 | C2-P3 | analista de negocio semi-senior, Seguros Litoral (seguros) | synthetic | C2 | sí | Jira Cloud | export PDF | 3 | 2027-02-08 | interno sin licencia | no | no | no | no | | | no | no | | | | semana de extensión |
| R14 | C3-P1 | directora de cuentas senior, Agencia Brote (marketing) | synthetic | C3 | sí | Figma | enlace | 1 | 2027-01-27 | externo | sí | no | no | no | «dos comentarios sobre los textos del inicio» | | sí | sí | los anotó para la próxima y no los mandó | | «Tenía un par de cosas de los textos pero no sabía dónde dejarlas.» | el conductor abrió diciendo que era para un estudio y que le contaran si les servía |
| R15 | C3-P2 | abogado semi-senior, área legal, Financiera Cumbre (servicios financieros) | synthetic | C3 | sí | Figma | enlace | 1 | 2027-01-27 | interno sin licencia | sí | no | no | no | | | sí | no | | | «Para revisar los textos legales me alcanza con verlo.» | |
| R16 | C3-P1 | directora de cuentas senior, Agencia Brote (marketing) | synthetic | C3 | sí | Figma | enlace | 2 | 2027-02-03 | externo | sí | no | no | no | | | sí | no | | | | |
| R17 | C3-P2 | abogado semi-senior, área legal, Financiera Cumbre (servicios financieros) | synthetic | C3 | sí | Figma | enlace | 2 | 2027-02-03 | interno sin licencia | no | no | no | no | | | sí | no | | | | |
| R18 | C3-P1 | directora de cuentas senior, Agencia Brote (marketing) | synthetic | C3 | sí | Figma | enlace | 3 | 2027-02-10 | externo | no sé | no | no | no | | | no | no | | | | semana de extensión. C3-P2 no vino |
| R19 | C4-P1 | controller senior, finanzas, Transportes Ribera (logística) | synthetic | C4 | no | Mural | export imagen | 1 | 2027-01-28 | interno sin licencia | sí | no | no | no | | | sí | no | | | «Yo solo necesito ver los números que quedaron.» | |
| R20 | C4-P2 | ejecutivo de cuentas junior, ventas, Transportes Ribera (logística) | synthetic | C4 | no | Mural | export imagen | 1 | 2027-01-28 | interno sin licencia | no | no | no | no | | | no | no | | | | conectado desde el auto |
| R21 | C4-P3 | analista de planeamiento semi-senior, Ribera Cargo (filial de Transportes Ribera) | synthetic | C4 | no | Mural | export imagen | 1 | 2027-01-28 | interno sin licencia | no sé | no | no | no | | | sí | no | | | «Lo abrí en el celular pero la imagen no cargaba, se quedaba en blanco.» | trabaja en la filial, entra con otro dominio de correo |
| R22 | C4-P1 | controller senior, finanzas, Transportes Ribera (logística) | synthetic | C4 | no | Mural | export imagen | 2 | 2027-02-04 | interno sin licencia | no | no | no | no | | | sí | no | | | | |
| R23 | C4-P2 | ejecutivo de cuentas junior, ventas, Transportes Ribera (logística) | synthetic | C4 | no | Mural | export imagen | 2 | 2027-02-04 | interno sin licencia | sí | sí | no | no | «mover dos tarjetas de clientes a En riesgo» | dato o estado | no | sí | lo pidió en la reunión; lo movió el conductor | | «¿Me das permiso? Lo muevo yo, es un segundo.» | |
| R24 | C4-P3 | analista de planeamiento semi-senior, Ribera Cargo (filial de Transportes Ribera) | synthetic | C4 | no | Mural | export imagen | 2 | 2027-02-04 | interno sin licencia | no | no | no | no | | | no | no | | | | |
| R25 | C5-P1 | gerente de implementación senior, Integra Partners (socio de implementación) | synthetic | C5 | sí | Miro | enlace | 1 | 2027-01-26 | externo | sí | no | no | no | «corregir la fecha de salida del piloto» | corrección | no | sí | se la mandó por WhatsApp al conductor | | «La fecha del piloto estaba mal, se la pasé por WhatsApp.» | el conductor no anotó ningún cambio en su fila |
| R26 | C5-P2 | compradora senior, compras, Laboratorios Sur (farmacéutica) | synthetic | C5 | sí | Miro | enlace | 1 | 2027-01-26 | interno sin licencia | sí | no | no | no | | | no | no | | | «Está bien así, lo miré en la reunión y listo.» | |

## Notas de la ejecución
- C5 tuvo una sola reunión: la del 2027-02-09 se canceló y la serie es quincenal, así que no hubo segunda dentro del período.
- Al cerrar las 2 semanas había 9 participante-reunión de externos. Se extendió una semana con C1, C2 y C3; C5 no tenía reunión en esa semana.
- C1-P2 faltó a la reunión 2 de C1 y C2-P2 a la reunión 2 de C2. C3-P2 no fue a la reunión de la semana de extensión.
- En la reunión 2 de C2 el PDF actualizado se subió 20 minutos tarde.
- El conductor de C3 presentó el enlace diciendo que era para un estudio y pidió opinión, fuera del mensaje modelo.
- La columna `cubierta_con_ver` no se completó: queda para el cierre. C2-P2 no contestó las preguntas de la primera semana.
