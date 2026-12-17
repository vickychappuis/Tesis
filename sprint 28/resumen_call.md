# Resumen call: Sprint 28 (alcance del bot y preparar la validación)

**Fecha:** 14/12/2026 · **Con:** Daniel (tutor) · **Próxima:** jueves 17/12

## Prototipo

- Presentado lo hecho en el sprint 27: decisiones sobre las tarjetas por voz o por número, rótulos conflicto, conforme y no contemplado, pendientes en el acta, inconsistencias dentro de la misma reunión y la propuesta de cambios a la documentación como diff.
- Duda planteada: si en la propuesta de cambios se rechaza algo que el acta da como acordado, la documentación y el acta dejan de coincidir.

## Alcance

- El bot detecta lo que debería cambiarse en una reunión de revisión; no lo cambia. Igual que no implementa lo que afecta al código.
- El acta es suficiente si deja bien identificado qué se convierte después en accionable y en qué documento estaba la información.
- Nunca tocar los documentos: un cambio puede implicar rehacer un diagrama de casos de uso o de clases, y eso es otra disciplina.
- Cómo se integra con el desarrollo depende de cada equipo y queda fuera.
- Acordado no seguir ampliando el prototipo, para llegar a la validación.

## Validación

- Daniel duda de que se pueda hacer antes de Navidad, por la disponibilidad de la gente; si no, fines de enero o principios de febrero, y mientras tanto avanzar con la documentación.
- Él está disponible hasta los primeros días de la última semana de diciembre.
- Primera opción: una sesión con compañeros o amigos de facultad, la semana que viene o la siguiente. Si hace falta más gente, se suma después con contactos de Daniel.

## Para el jueves 17/12

- Videos de las funcionalidades principales: el prototipo por la web y por Meet.
- Hoja de contexto para los participantes y cómo se va a llevar la sesión.
- Lista de candidatos para la validación.

## Próximos pasos (sprint 28)

- [x] Decidido (15/12): al cierre queda solo el acta, con el documento y la sección de cada cambio. La pantalla de cambios propuestos (diff) sale.
- [x] Sacar del prototipo la pantalla de cambios propuestos y lo que solo la usa.
- [x] Escribir la hoja de contexto para el participante (`sprint 28/tutorial_prototipo.pdf`, enviada a Daniel el 17/12).
- [x] Definir cómo se lleva la sesión de validación (call del 17/12, en `sprint 29/resumen_call.md`).
- Decidido (16/12): la sesión de validación pasa a tener dos participantes, cliente y jefe de proyecto, para que la reunión fluya mejor.
- Reemplazado (17/12): en vez de adaptar el material de `demo/` a dos roles, se arma el guion sencillo del sprint 29.
- [x] Hablar con Daniel el 17/12: de acuerdo con sesiones chicas, varias en vez de una grande.

## Pasa al sprint 29

- Lo pendiente sigue en `sprint 29/resumen_call.md`: los videos, los candidatos, los créditos de OpenAI, la consulta al compañero de trabajo y el aviso a Daniel.

## Overleaf, postergado

- [ ] Agregar el agente de reuniones de Anthropic al trabajo relacionado.
- [ ] Estructurar 3.3 a 3.5 según las cinco subpreguntas y responderlas explícitamente (feedback de Daniel del 24/11). Opciones de estructura: https://claude.ai/artifact/RsLUxtJapBNPaaoVBjZvum
- [ ] Actualizar el capítulo de la PoC al caso real de obras:
  - RF5 dice "Parcial (7 tipos, sin casos de uso)" y el caso real ya incluye casos de uso y validaciones.
  - La tabla de recorte dice "Diez iniciales, de siete tipos".
  - Un ejemplo usa los préstamos de material de referencia a docentes, que es de la biblioteca.
- [ ] Dejar escrito el alcance acordado el 14/12: el bot identifica los cambios y no edita la documentación.
