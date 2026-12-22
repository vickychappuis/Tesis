# Análisis de la sesión de prueba del 21/12

**Qué es:** la primera sesión del prototipo por Google Meet con personas, comparada frase por frase con el guion de ese día (la versión del 20/12 de `sprint 29/guion/GUION_SESION.md`).

**Datos:** sesión fae3a30d, 21/12/2026, 8:30 a 8:40. Tres personas: Cliente, Jefe de proyecto (JP, la moderadora con el micrófono abierto) y un oyente. 133 renglones transcriptos, 13 tarjetas, 5 decisiones.

**Material crudo:** `sprint 29/sesion_2112_crudo/` (transcripción, sesión, registro del bot y acta). Queda local, no se sube.

## Resultado en una mirada

| | Esperado por el guion | Obtenido |
|---|---|---|
| Tarjetas de los 6 bloques | 6 | 9 (4 bloques con tarjeta, 2 sin tarjeta, 5 repetidas) |
| Sello correcto cuando el pedido se dijo entero | | 5 de 5 (#1, #4, #7, #10 y #11) |
| Decisiones por voz | 5 | 0 |
| Decisiones con botones | 0 | 5 |
| Tarjetas sin decidir al cierre | 0 | 8 |
| Demora de la tarjeta | unos 10 s | 6 a 18 s (mediana 9) |

## Falla de entorno

- La app local llevaba 14 horas prendida y tenía cargada una versión vieja de un módulo. Se arregló reiniciándola; el código subido estaba bien.
- Efecto: 19 errores internos al interpretar lo dicho. Ninguna decisión por voz se aplicó.
- Esta sesión no sirve para evaluar la decisión por voz.
- El intérprete sí contestó en 5 frases: 4 veces preguntó a cuál tarjeta se referían y 1 vez avisó que la tarjeta ya estaba decidida. Esas respuestas son comportamiento del asistente, no del error.

## Bloques del guion

| # | Guion | Cómo se dijo | Sello esperado | Sello obtenido | Decisión |
|---|---|---|---|---|---|
| 1 | Orden cerrada no se reabre | Como comentario: "quedó bien lo de que una orden cerrada no se vuelva a abrir" | Conforme | Sin tarjeta (charla) | No lleva |
| 2 | No recibir pedidos por la web | Casi textual | Conflicto | #1 Conflicto, cita el acta del 16/8 | "Cambiémoslo" por voz: perdida. Sin decidir |
| 3 | Dos prioridades | En tres pedazos | Conflicto | #2 No contemplado ("Dejar solo 2 prioridades") y #3 Conflicto, cita el glosario | #3: cambiar, con botón. #2: sin decidir |
| 4 | Pedir por WhatsApp | Casi textual, y el JP la repitió con otras palabras | No contemplado | #4 No contemplado. Repetidas: #5 y #6 | "Agregalo como nuevo" por voz: el asistente preguntó si era la 4 o la 5. Sin decidir |
| 5 | Aviso por correo a quien pidió por teléfono | En dos pedazos | No contemplado | Sin tarjeta (los dos pedazos salieron como charla) | "Dejala pendiente" por voz: perdida, y no había tarjeta |
| 6 | Adjuntar una foto | Casi textual, y siguieron hablando del tema | No contemplado | #7 No contemplado. Repetidas: #8 y #9 | "El número 7, lo agregamos" por voz: perdida. Sin decidir |

El guion pedía mantener en el bloque 3 y descartar en el 6; los participantes eligieron cambiar y agregar. No es un error: el arranque de la sesión fue hablar como en una reunión diaria, sin leer textual.

## Tramo libre y cierre

| Qué se intentó | Qué pasó |
|---|---|
| Reabrir el aviso por correo, que había quedado "pendiente" | No había tarjeta que reabrir. El asistente preguntó si era la 3 o la 5. Al repetir el pedido entero salió #10 No contemplado, agregada con botón |
| Pedido nuevo: pasar una orden sin validar a en proceso | #11 Conflicto, correcto: lo escrito solo permite pasar a abierta. Mantener, con botón |
| Corregirse a mitad de frase ("no, perdón, está mal lo que dije") | La corrección abrió #12 No contemplado, con "sin validar" transcripto como "es invalidar". Descartada con botón |
| Cerrar desde la web y abrir el acta | Funcionó. El acta quedó en producción y no entró a la documentación |
| Hablar del prototipo ("¿dónde está el botón de cerrar reunión?") | Abrió #13 No contemplado. Al cierre, dos frases más del mismo tipo fueron evaluadas y no llegaron a tarjeta |

## Decisiones dichas por voz

| Frase (corta) | Tarjeta buscada | Qué pasó | Causa |
|---|---|---|---|
| "Sí, cambiémoslo" | #1 | Error | Entorno |
| "Lo marco como que hay que cambiarlo" | #3 | Error; se hizo con botón | Entorno |
| "El ticket número 2 como nuevo" | #2 | Error | Entorno |
| "Sí, agregalo como nuevo" | #4 | Preguntó: ¿4 o 5? Nadie contestó | Asistente: tarjetas repetidas |
| "Este está mal, que llegue por WhatsApp, no" | #5 | Preguntó: ¿4 o 5?; se descartó con botón | Asistente: tarjetas repetidas |
| "Dejala pendiente" | Aviso por correo | Error, y no había tarjeta | Entorno y asistente |
| "El número 7, lo agregamos como nuevo" | #7 | Error | Entorno |
| "Vamos a reabrirlo, vamos a hacerlo ahora" | Aviso por correo | Preguntó: ¿3 o 5? | Asistente: no había tarjeta |
| "Te lo agrego como nuevo" | #10 | Avisó que ya estaba decidida | Correcto |
| "Lo marco como mantenerlo escrito" | #11 | Error; se hizo con botón | Entorno |
| "Lo escribí mal, así que lo descarto" | #12 | Error; se hizo con botón | Entorno |

- Perdidas solo por el entorno y sin botón que las cubriera: 3 (#1, #2 y #7).
- La relación entre cada error y su frase se tomó por cercanía en el registro del bot.

## Errores propios del asistente

1. **Tarjetas repetidas.** 13 tarjetas para 7 temas. Un pedido dicho de a pedazos, repetido por el JP o ampliado abre una tarjeta nueva cada vez (prioridades: #2 y #3; WhatsApp: #4, #5 y #6; adjuntos: #7, #8 y #9).
2. **Las repetidas rompen la decisión sin número.** Con dos tarjetas iguales a la vista, "agregalo como nuevo" deja de ser claro y el asistente pregunta.
3. **Un pedido partido puede no abrir tarjeta.** El aviso por correo, dicho en dos mitades, quedó como charla, y la decisión que siguió no tenía dónde caer.
4. **Decir lo ya acordado como comentario no da Conforme.** "Quedó bien lo de..." salió como charla.
5. **Corregirse no retira lo dicho.** La tarjeta #11 quedó abierta y la corrección abrió otra.
6. **Hablar de la herramienta abre tarjetas.** El asistente no distingue el sistema del caso del prototipo.
7. **Quién habla.** Dos veces la respuesta del Cliente quedó pegada a la pregunta del JP ("¿querés cambiarlo o Sí, cambiémoslo").
8. **Transcripción.** "Sin validar" pasó a "es invalidar"; "adjuntar" pasó a "juntar".
9. **Ritmo.** Entre 6 y 18 segundos por tarjeta. Los dos participantes lo sintieron lento para seguir la conversación.

## Efecto en el acta

- Acuerdos: 3 (cambiar a dos prioridades, mantener el paso de sin validar a abierta, agregar el aviso por correo).
- Pendientes "sin responder": 8. De esos, 5 son repetidas o charla sobre la herramienta.
- El mismo tema aparece dos veces con resultado distinto: las dos prioridades figuran como acordadas (#3) y como sin responder (#2).
- Observación del participante: "quedó sin responder" mezcla dos cosas distintas, lo que nadie contestó y lo que se pidió y falta evaluar.

## Lo que funcionó

- Audio desde el segundo 1, cámara del bot y link de la sesión en el chat.
- Tarjetas en el chat y en la web, con la cita correcta en los 3 conflictos.
- Decisiones con botones desde el link.
- Cierre desde la web y acta disponible en producción.

## Para las próximas sesiones

- Reiniciar la app local antes de cada sesión y probar una decisión por voz antes de que entren los participantes.
- Quien conduce la reunión cierra cada pedido nombrando la tarjeta por su número (sugerencia del tutor).
- El JP no repite el pedido con otras palabras: cada repetición abre una tarjeta.
- Decir cada pedido entero y esperar la tarjeta (ya está en el guion de la moderadora del prototipo).
- "Cerrar reunión" y "Exportar" solo los ve quien modera: avisarlo en el arranque.
- Repetir la sesión con el entorno sano para medir la decisión por voz.
