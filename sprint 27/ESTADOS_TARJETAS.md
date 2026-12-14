# Estados de las tarjetas: veredictos y acciones

Cada cosa que el cliente dice y se puede confrontar queda en una tarjeta numerada. La tarjeta tiene un veredicto, que lo pone el asistente, y una decisión, que la toma una persona.

## Veredictos

| Veredicto | Qué significa | Cómo arranca |
|---|---|---|
| Conflicto | Lo dicho contradice lo documentado. Trae la cita y una pregunta al cliente. | Abierta: espera respuesta |
| No contemplado | Lo dicho no está en la documentación: es un pedido nuevo. Trae una prioridad sugerida. | Abierta: espera respuesta |
| Conforme | Lo dicho es lo que ya está documentado. | Cerrada sola: se confirma al instante |
| No accionable | Charla, saludos, comentarios. | No genera tarjeta |

Además, una tarjeta puede llevar la anotación **inconsistente con #n**: lo dicho contradice algo dicho o decidido antes en la misma reunión. No es un veredicto: acompaña al que tenga.

En la tarjeta, el chat y el acta se leen como Conflicto, Conforme y No contemplado (antes: choca, coincide, no contemplado). Los nombres internos del código no cambiaron.

## Acciones por veredicto

| Acción | Conflicto | No contemplado | Conforme | Cómo queda la tarjeta |
|---|---|---|---|---|
| Mantener | Sí | | | Se mantiene lo escrito |
| Cambiar | Sí | | | Se cambia lo acordado: vale lo que dijo el cliente |
| Agregar como nuevo | | Sí | | Se agrega como pedido nuevo |
| Dejar pendiente | Sí | Sí | Sí | Queda pendiente para la próxima reunión |
| Descartar | Sí | Sí | Sí | Descartado: el veredicto no aplicaba |
| Deshacer | Sí | Sí | Sí | Vuelve a como arrancó |

Cambiar y agregar como nuevo piden tocar la documentación: la tarjeta suma el documento y la sección donde va el cambio. Al cierre, esos cambios se listan para que una persona los confirme. El prototipo no edita los documentos.

## Transiciones

```mermaid
stateDiagram-v2
    [*] --> Abierta: conflicto / no contemplado
    [*] --> Confirmada: conforme
    Abierta --> Decidida: mantener, cambiar, agregar
    Abierta --> Pendiente: dejar pendiente
    Abierta --> Descartada: descartar
    Confirmada --> Pendiente: dejar pendiente
    Confirmada --> Descartada: descartar
    Decidida --> Decidida: otra decisión
    Decidida --> Pendiente: dejar pendiente
    Decidida --> Descartada: descartar
    Pendiente --> Decidida: mantener, cambiar, agregar
    Decidida --> Abierta: deshacer
    Pendiente --> Abierta: deshacer
    Descartada --> Abierta: deshacer
```

- Vale la última decisión. Las anteriores no se borran: la tarjeta y el acta muestran el recorrido, con la hora, de dónde vino cada paso (voz, botón o comando) y quién lo dijo.
- Lo que queda abierto o pendiente al cerrar pasa al acta, en "Pendientes para la próxima reunión".

## Cómo se acciona

- **Por voz**, en la reunión: "dejá lo de los feriados como está", "el cuatro cambialo", "eso lo vemos después".
- **Con los botones** de la tarjeta, en la web.
- **Escribiendo** en la web: `3 cambiar`, `2 pendiente`, `deshacer 3`.

Si la frase no nombra la tarjeta ("dejala como está"), se aplica a la última que se mostró o se decidió, si fue hace menos de un minuto y medio. Si no, a la única sobre la que esa acción tiene sentido. Si hay varias, el asistente pregunta a cuál, y la respuesta ("el cuatro", "las dos") aplica la decisión.

## Quién hace qué

| Paso | Rol |
|---|---|
| Extractor | Separa lo dicho en enunciados y descarta la charla |
| Verificación | Confronta cada enunciado contra la documentación y da el veredicto con sus citas |
| Inconsistencias | Confronta cada enunciado contra lo dicho y decidido antes en la reunión |
| Intérprete | Decide si lo dicho responde a una tarjeta y aplica la acción |
| Destino | Dice en qué documento y sección va cada cambio decidido |
| Acta | Arma el acta al cierre, con hallazgos, recorrido y pendientes |
