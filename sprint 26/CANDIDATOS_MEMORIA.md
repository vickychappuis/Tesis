# Caso real para la validación: proyectos candidatos

Fuente: [memoria organizacional](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/index.htm) del Proyecto de Ingeniería de Software (Udelar).

## A decidir

1. Qué proyecto se usa como caso.
2. Si reemplaza a la biblioteca o se suma como segundo caso.
3. Si se carga la documentación de un solo grupo o la de los dos grupos del mismo cliente.
4. Si los enunciados de las actas se usan textuales o adaptados a frases dichas por el cliente.

## Propuesta

- **Si reemplaza a la biblioteca:** Librería del Centro de Estudiantes de Ingeniería (2008, grupo 8). Es el dominio más parecido y tiene todos los tipos de documento.
- **Si se suma como segundo caso:** Droguería, pedidos web de farmacias (2013, grupo 10). Es un dominio distinto y sus actas atribuyen cada pedido al cliente.
- **Tercera opción:** Atención y reservas al público (2016, grupo 2). Es el dominio que menos explicación necesita.
- **Un solo grupo por caso:** los pedidos nuevos de un grupo ya figuran en la documentación del otro, y dejarían de ser nuevos.
- **Sumar un segundo caso** lleva la sesión de 15 a unos 30 minutos, y el plan de validación habla de un caso ficticio: habría que ajustarlo.

## Comparación

Los cuatro casos son los del plan de validación: contradicción, regla ya acordada, pedido nuevo y enunciado ambiguo.

| Proyecto | Año y grupo | Dominio accesible | Especificación, alcance y actas | Los cuatro casos | Otro grupo, mismo cliente |
|---|---|---|---|---|---|
| **Librería del centro de estudiantes** | 2008, grupo 8 | Alto | Sí; 5 actas | Sí | Grupo 11 |
| **Droguería, pedidos web** | 2013, grupo 10 | Alto | Sin documento de alcance; 6 actas | Sí | Grupo 3 |
| **Atención y reservas al público** | 2016, grupo 2 | Alto | Sí; 9 actas | Sí | No |
| Gestión de horas | 2010, grupo 8 | Medio | Sí; 4 reuniones | Sí | Grupo 5 |
| Mascotas perdidas (Scrum) | 2016, grupo 1 | Alto | Historias por sprint, sin alcance; 7 actas | Contradicción débil | No |

## 1. Librería del centro de estudiantes (2008, grupo 8)

Compras, ventas, consignaciones y caja de una librería chica; reemplaza planillas de cálculo.

- **Material:** [grupo 8](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2008/material/mgrupo08.htm). Cinco actas, cinco validaciones con el cliente, alcance, glosario y una especificación de unas 3.200 palabras.
- **Vocabulario a explicar:** consignación, remito, crédito de la casa.

| Caso | Lo que surge en la reunión | Lo que estaba documentado |
|---|---|---|
| Contradicción | "se limita al perfil “Auditor” la realización de reportes exclusivamente" (acta del 22/10) | "reportes a ser utilizados por los usuarios con perfil encargado o auditor" (especificación) |
| Regla ya acordada | Historial de un libro: "los campos que están planteados en el documento de requerimientos son aceptables." (acta del 22/10) | La especificación describe el "Histórico de un Libro". |
| Pedido nuevo | "notificaciones a clientes vía e-mail así como obtener el historial de adquisiciones de un cliente." (acta del 22/10) | No figura. |
| Enunciado ambiguo | "Agregar campo de descuento" (acta del 7/10) | Sin definir. El acta del 22/10 pide "ingresar un porcentaje en vez de un valor". |

- **A favor:** cubre todo el proyecto y se conoce cómo se resolvió cada punto.
- **En contra:** la especificación final y el alcance no coinciden en algunos puntos (pago de cuotas, apertura y cierre de caja); hay que fijar cuál se carga.
- **En contra:** las actas mezclan lo que dijo el cliente con conclusiones de la reunión.
- **Grupo 11:** misma librería, solo el inicio del proyecto. Abrir y cerrar la caja queda afuera para el grupo 8 y adentro para el grupo 11.

## 2. Droguería, pedidos web de farmacias (2013, grupo 10)

Las farmacias clientes de una droguería hacen sus pedidos por internet en vez de llamar: buscar productos, armar el pedido, elegir pago y reparto, confirmar.

- **Material:** [grupo 10](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2013/material/mgrupo10.htm). Seis actas de todo el proyecto, cuatro versiones de la especificación y glosario.
- **Vocabulario a explicar:** reparto, pedido pendiente (sin confirmar), *back-order* (orden que se genera cuando falta stock).

| Caso | Lo que plantea el cliente | Lo que estaba documentado |
|---|---|---|
| Contradicción | "Se desea mostrar en el listado de productos si hay o no disponibilidad de stock." (acta del 4/9) | "Al momento de listar los productos no se debe mostrar el stock disponible en la empresa de cada producto." (acta del 28/8) |
| Regla ya acordada | "Se verifica existencia de stock para los productos solicitados y si hay faltantes se genera el backorder." (acta del 16/9) | "Al confirmar el pedido se verifica el stock notificando si hay algún producto faltante. En caso de haberlo se genera un back-order." (especificación v3.2, previa a la reunión) |
| Pedido nuevo | "solicita que la aplicación contenga un espacio en la que se puedan agregar folletos, promociones o avisos." (acta del 4/9) | No figuraba hasta esa reunión. |
| Enunciado ambiguo | "El usuario debe tener la posibilidad de seleccionar el tipo de reparto que desea para el pedido." (acta del 28/8) | Sin definir. Se aclaró el 4/9: repartos dentro de las próximas 24 horas, sin elegir fecha. |

- **A favor:** las actas dicen quién pidió cada cosa y registran solicitudes de cambio.
- **En contra:** no hay documento de alcance; lo que queda afuera solo consta en las actas.
- **En contra:** la especificación incluye referencias a la base de datos que hay que quitar.
- **Grupo 3:** mismo cliente, con alcance negociado y cinco validaciones, en PDF. El tope de cinco usuarios por farmacia es fijo en su especificación y configurable en la del grupo 10.

## 3. Atención y reservas al público (2016, grupo 2)

Gestión de la atención en oficinas de un organismo público: entrega de números, llamado en pantalla y atención en puestos.

- **Material:** [grupo 2](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2016/material/mgrupo2.htm). Nueve actas, tres versiones del alcance, especificación de unas 5.800 palabras y glosario.
- **Vocabulario a explicar:** sector, puesto, número atrasado.

| Caso | Lo que plantea el cliente | Lo que estaba documentado |
|---|---|---|
| Contradicción | "la parte de mostrar en pantalla los números queda fuera del alcance dado que ellos ya lo tienen resuelto" (acta del 22/8) | "Dicha pantalla podrá mostrar hasta una cantidad definida (configurable) de números/persona" (especificación del 21/8) |
| Regla ya acordada | "Tiempo de números atrasados: ¿se define por sector o por trámites?" "Por sector." (acta del 29/8) | "Para volver a llamar a un número atrasado se define por sector un tiempo." (especificación del 28/8) |
| Pedido nuevo | "que se puedan listar todas las máquinas para ese sector" (acta del 22/9) | No figura. |
| Enunciado ambiguo | "el usuario transferido a otro puesto debería tener cierta prioridad sobre la cola existente para dicho puesto." (acta del 18/8) | Sin definir cuánta prioridad. |

- **A favor:** tres actas en formato de pregunta del equipo y respuesta del cliente.
- **En contra:** un solo grupo, y las validaciones repiten un texto de molde.

## Descartados

- **Gestión de horas (2010):** vocabulario propio (recurso, perfil, contenedor) y un dominio menos cotidiano.
- **Mascotas perdidas (2016, Scrum):** las reglas están repartidas en seis listas de historias y las actas tienen mucho contenido técnico. Sirve si se quiere un caso con historias de usuario.
- **Bedelía web (2017, Scrum):** no se publicaron las historias ni sus criterios de aceptación.
- **Correo, direcciones en el mapa (2009):** el cliente era técnico y sus planteos son de cartografía y formatos de archivo.
- **Mesa de ayuda (2012):** las actas no registran lo que pidió el cliente.

## Sin leer completos

Tienen actas con reglas de negocio concretas; faltó buscar los cuatro casos.

- **Gestión de farmacias (2014, grupos 4 y 8):** mismo cliente que la droguería, con un dominio más cotidiano (ventas de mostrador, stock, vencimientos). Ejemplo: "cuando un producto no se ha vendido por un período de seis meses, se emita la alerta".
- **Pasaje de lista escolar (2015, grupo 3):** reglas muy claras ("Sin pasar la de ayer no se puede pasar la de hoy"). Un solo grupo y dos actas.
- **Agenda y presupuestos para oficios (2012, grupos 6 y 7):** actas largas con cambios de requisitos explícitos. El cliente es una empresa de software.
- **Obras y mantenimiento edilicio (2005, grupo 2):** 18 actas. Vocabulario administrativo.

## Preparación del caso elegido

- Fijar una fecha de corte: se carga solo lo anterior a las actas de donde salen los enunciados.
- Convertir los documentos a texto y partirlos por tema; las especificaciones son más largas que toda la documentación actual de la biblioteca.
- Poner fecha a cada acta y escribir el índice y la descripción del proyecto que usa el prototipo.
- Quitar los nombres de personas.
- Escribir el guion, la hoja de contexto para el participante y el resultado esperado de cada caso.
- Rehacer los casos de prueba del prototipo, hoy atados a la biblioteca, y volver a medir la demora.
- El material real cubre requisitos, actas, alcance y glosario. No trae tickets ni políticas, y las reglas están dentro de la especificación.

## Limitaciones a declarar

- Las actas están en tercera persona; adaptarlas a frases del cliente introduce un sesgo.
- El cliente trabajaba con estudiantes y los documentos fueron escritos por estudiantes evaluados.
- Las organizaciones quedan identificables por los enlaces. En la tesis hay que decidir si se nombran.
- Los documentos pasan por servicios externos (modelo de lenguaje y transcripción) y los participantes los ven en pantalla.

## Cobertura

- Leídos en detalle: diez grupos de 2008 a 2017.
- Leídos en parte: los cuatro de la sección anterior.
- Sin revisar: 1999 a 2003 y el resto de 2004 a 2007.
