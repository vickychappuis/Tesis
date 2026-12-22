# Guion de la sesión de validación

**Qué es:** el mismo recorrido para todas las sesiones, así todos pasan por la misma experiencia y responden la misma encuesta. El participante recibe antes el tutorial (`sprint 28/tutorial_prototipo.pdf`) y la hoja del guion (`guion_participantes.pdf`).

**Versión:** 21/12, ajustada con la sesión de prueba del 21/12 (`sprint 29/ANALISIS_SESION_2112.md`) y la devolución de Daniel (`sprint 30/resumen_call.md`).

**Quiénes:** el participante hace de Cliente. Yo conduzco la reunión como Jefe de proyecto (JP). Si vienen dos personas, las dos son Cliente: se alternan los pedidos y decide quien pidió.

**Dónde:** Meet, con la web del prototipo compartida en mi pantalla. Las tarjetas también salen en el chat.

| Tramo | Min | Qué pasa |
|---|---|---|
| 0. Arranque | 2 | Antes de que entre el asistente: muestro las tarjetas y las reglas |
| 1 a 6. Pedidos | 6 | Seis pedidos del Cliente, uno por vez |
| 7. Tramo libre | 1 | Un pedido propio |
| 8. Cierre y acta | 3 | Tarjetas abiertas, cierre y acta en pantalla |
| Encuesta | 5 | |

Regla de corte: en el minuto 7 de la reunión paso al cierre aunque falte.

## Antes de cada sesión

- Reiniciar la app local.
- Probar una decisión por voz en una sesión de prueba. El participante entra a una sesión nueva.
- El paso a paso completo está en `demo/GUION_MODERADOR.md` del prototipo.

## 0. Arranque

Se hace antes de que entre el asistente, para que no abra tarjetas.

- Muestro la página 3 del tutorial: una tarjeta de cada tipo y dónde aparecen.
- Reglas para el Cliente:
  1. Cada pedido se dice con palabras propias, entero y en una sola frase. Si no sale, se lee el ejemplo: vale igual.
  2. Después del pedido, silencio hasta que salga la tarjeta: unos 10 segundos.
  3. Si te equivocás, no te corrijas: esperá la tarjeta y la resolvemos.
  4. Todo lo que se dice en voz alta entra a la reunión. Las dudas sobre la pantalla, escritas en el chat.
  5. Se decide en voz alta. Los botones los manejo yo.

## 1 a 6. Pedidos

Cada bloque: el Cliente dice el pedido, sale la tarjeta, pregunto por su número y el Cliente decide.

| # | Qué quiere el Cliente | Por ejemplo | Tarjeta esperada | Postura del Cliente | Decisión esperada |
|---|---|---|---|---|---|
| 1 | Confirmar que una orden cerrada no se reabre | "Una orden cerrada no se vuelve a abrir." | #1 Conforme | | No lleva |
| 2 | Dejar de recibir pedidos por la web | "Ya no queremos recibir pedidos por la web." | #2 Conflicto (acta 16/8) | Lo quiere igual | Cambiar |
| 3 | Bajar a dos prioridades | "Que haya dos prioridades nomás: urgente y normal." | #3 Conflicto (glosario) | Al ver que lo escrito dice tres, prefiere no tocarlo | Mantener |
| 4 | Sumar WhatsApp como vía de pedido | "Quiero que se pueda pedir también por WhatsApp." | #4 No contemplado | Lo quiere | Agregar |
| 5 | Aviso por correo a quien pidió por teléfono | "Que el aviso por correo también le llegue a quien pidió por teléfono." | #5 No contemplado | No es urgente | Pendiente |
| 6 | Adjuntar una foto al pedido | "Me gustaría que al hacer el pedido se pueda adjuntar una foto del problema." | #6 No contemplado | Lo piensa mejor: no vale la pena | Descartar |

Mis preguntas, siempre las mismas, con el número de la tarjeta:

| Tarjeta | Pregunta del JP |
|---|---|
| Conflicto | "¿Qué hacemos con la dos: dejamos lo escrito, lo cambiamos por lo pedido o lo dejamos para la próxima?" |
| No contemplado | "¿Qué hacemos con la cuatro: la agregamos, la descartamos o la dejamos para la próxima?" |
| Conforme | No pregunto |

Respuestas del Cliente, con sus palabras. Por ejemplo:

| Decisión | Por ejemplo |
|---|---|
| Cambiar | "Cambiémoslo por lo pedido." |
| Mantener | "Dejemos lo escrito." |
| Agregar | "Agreguémosla." |
| Pendiente | "Dejémosla para la próxima." |
| Descartar | "Descartémosla." |

Mientras conduzco:

- Mis líneas son solo preguntas. No repito el pedido con otras palabras ni afirmo nada: cada repetición abre una tarjeta.
- Espero un segundo después de preguntar, y a que aparezca el ✔ con el número. Si no sale en 15 segundos, marco la decisión con el botón y lo anoto.
- Si el Cliente decide otra cosa que la esperada, sigo: es un dato para la validación.
- Si la tarjeta sale con otro número, pregunto por el número que se ve.
- Si salen dos tarjetas por el mismo pedido, pregunto por la primera y la otra la resuelvo yo al cierre.
- Si un pedido no abre tarjeta en 20 segundos: "¿Me lo repetís entero?".

## 7. Tramo libre

- Consigna: "Ahora pedí algo tuyo, lo que quieras. También podés cambiar de opinión sobre algo que ya decidimos."
- Si no arranca, ideas:
  - simplificar los estados o los avisos por correo;
  - cambiar una decisión: "Reabrí la tres.";
  - arrepentirse de un pedido: esperar la tarjeta y, si es No contemplado, descartarla; si es Conflicto, dejar lo escrito.

## 8. Cierre

- Pregunto solo por los pedidos del Cliente que quedaron sin decidir, por número.
- Las tarjetas repetidas las resuelvo yo con los botones, sin preguntar: descartar si es No contemplado, pendiente si es Conflicto.
- Cierro la reunión desde la web.
- Miramos juntos el acta en pantalla: acuerdos, pendientes y descartado. Aclaro qué pendientes son repetidas.
- Paso el enlace a la encuesta (`sprint 30/encuesta/ENCUESTA.md`).

## Después de cada sesión

- Guardar la transcripción, la sesión, el registro del bot y el acta.
- Evaluación propia, desde la grabación y el registro: qué falló, por qué y cuánto demoró cada tarjeta.

## Estado

- 21/12: simulada la reunión entera en la app, sin audio. Con las frases de ejemplo y con una variante dicha con otras palabras: tarjeta y decisión esperadas en los seis bloques, y ninguna pregunta del JP abrió tarjeta ni decidió.
- 21/12: en una corrida, el ejemplo anterior del bloque 6 ("Quiero que en el pedido se pueda adjuntar una foto del problema") se tomó como decisión sobre la tarjeta 5, recién dejada pendiente. Se cambió el ejemplo; el error queda anotado como falla del asistente.
- Sin medir: pedidos dichos de a pedazos, dos pedidos en una frase y todo lo que depende del audio (transcripción y cortes de frase).
