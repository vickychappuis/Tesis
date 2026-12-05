# Resumen call: Sprint 27 (siguiente nivel de automatismo y sesión de validación)

**Fecha:** 3/12/2026 · **Con:** Daniel (tutor)

## Caso real

- Presentado el caso de obras y mantenimiento edilicio: dominio simple, fácil de entender para quien participe.
- Daniel está de acuerdo con dejar fuera los documentos de gestión del proyecto.

## Prototipo

- Demo por la web con el guion. Daniel: muy bien la estructura de la PoC y el guion.
- Valoró que el veredicto cite dónde está cada cosa (el histórico de locales aparece en casos de uso, requisitos y alcance): es el lugar a corregir cuando se vuelve ticket.
- Frase fuera del guion (caja chica hasta 90.000 en vez de 70.000): detectó el choque, pero el resaltado de la cita no quedó claro.

## Acciones sobre cada hallazgo

- Cada hallazgo termina en una acción concreta, con el documento y la sección a cambiar.
- Acciones simples: mantener, cambiar o agregar como nuevo; dejar pendiente en todos los casos.
- Documentar los estados de las tarjetas: qué veredictos hay y qué acciones admite cada uno.
- Veredicto con lenguaje más formal, por ejemplo validado y no validado en vez de "choca". Detalle menor.

## Conversación y acta

- Nada de lo dicho se borra: el registro muestra si algo se dijo, se revirtió o quedó pendiente.
- Detectar inconsistencias también dentro de la misma conversación, no solo contra los documentos.
- El acta lleva lo pendiente a reuniones posteriores; no todo se resuelve en una.

## Niveles de automatismo

| Nivel | Qué hace | Estado |
|---|---|---|
| 1 | Escucha y verifica cada enunciado contra la documentación | Logrado |
| 2 | Una persona guía mira los veredictos y decide sobre cada tarjeta | Logrado |
| 3 | El bot aplica solo las acciones a partir de lo que se dice | Próximo paso |

- Para el nivel 3, Daniel sugiere separar en agentes con un rol cada uno: acta, verificación, e inconsistencias con sus acciones.
- Práctica en la industria: el agente propone los cambios al terminar la reunión y la persona solo los confirma.

## Validación

- Una sesión chica de unos 15 minutos, con 5 o 6 personas que siguen un guion y pueden salirse de él.
- Se graba, para tener fragmentos de demo en la defensa.
- Después, la encuesta breve: utilidad, facilidad, intención de uso y preguntas abiertas. La responden todos los que participan.
- Difiere de `sprint 26/PLAN_VALIDACION.md`, que prevé reuniones individuales con 6 a 10 personas.

## Calendario

- Entrega en marzo. Enero y febrero quedan para el cierre: documento y repo.
- Desarrollo y validación cerrados en unos 20 días; una semana para el nivel 3.
- Overleaf sin apuro: el foco es una primera versión que cumpla los requisitos básicos en una sesión real.

## Próximos pasos (sprint 27)

- [ ] Nivel 3 de automatismo: que las acciones sobre las tarjetas se apliquen desde lo que se dice, con agentes separados si conviene (para el 10/12).
- [ ] Acciones de las tarjetas: mantener, cambiar, agregar como nuevo y dejar pendiente, cada una con el documento y la sección a cambiar.
- [ ] Registrar los cambios de opinión dentro de la conversación y detectar inconsistencias entre lo dicho.
- [ ] Documentar los estados de las tarjetas: veredictos y acciones posibles de cada uno.
- [ ] Veredicto con lenguaje más formal.
- [ ] Preguntarle a un compañero de trabajo cómo resuelven la confirmación de los cambios que propone un agente.
- [ ] Sesión de validación: a quién convocar, si hace falta un guion por persona y la hoja de contexto para el participante.
- [ ] Hacer la sesión grabada y la encuesta antes de fin de diciembre.
- [ ] Avisarle a Daniel que el alcance quedó marcado en el Overleaf.

## Overleaf, postergado

- [ ] Agregar el agente de reuniones de Anthropic al trabajo relacionado.
- [ ] Estructurar 3.3 a 3.5 según las cinco subpreguntas y responderlas explícitamente (feedback de Daniel del 24/11). Opciones de estructura: https://claude.ai/artifact/RsLUxtJapBNPaaoVBjZvum
- [ ] Actualizar el capítulo de la PoC al caso real de obras:
  - RF5 dice "Parcial (7 tipos, sin casos de uso)" y el caso real ya incluye casos de uso y validaciones.
  - La tabla de recorte dice "Diez iniciales, de siete tipos".
  - Un ejemplo usa los préstamos de material de referencia a docentes, que es de la biblioteca.
