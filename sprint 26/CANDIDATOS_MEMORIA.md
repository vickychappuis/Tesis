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
- **Reserva:** Obras y mantenimiento edilicio (2005, grupo 2). Tiene el registro más completo (18 actas y ocho versiones de la especificación) y las actas más detalladas. Su especificación todavía no se leyó.
- **Un solo grupo por caso:** los pedidos nuevos de un grupo ya figuran en la documentación del otro, y dejarían de ser nuevos.
- **Sumar un segundo caso** lleva la sesión de 15 a unos 30 minutos, y el plan de validación habla de un caso ficticio: habría que ajustarlo.

## Comparación

Los cuatro casos son los del plan de validación: contradicción, regla ya acordada, pedido nuevo y enunciado ambiguo. La fecha de corte es el día hasta el que se carga la documentación; los cuatro enunciados tienen que ser posteriores.

| Proyecto | Año y grupo | Dominio accesible | Documentos | Los cuatro casos con una sola fecha de corte |
|---|---|---|---|---|
| **Librería del centro de estudiantes** | 2008, grupo 8 | Alto | Especificación, alcance, glosario, 5 actas | Sí |
| **Droguería, pedidos web** | 2013, grupo 10 | Alto | Especificación, glosario, 6 actas; sin alcance | Sí |
| Obras y mantenimiento edilicio | 2005, grupo 2 | Medio | Especificación, alcance, glosario, casos de uso, 18 actas | Tres de cuatro, con la especificación sin leer |
| Agenda y presupuestos para oficios | 2012, grupo 7 | Medio | Especificación, alcance, 3 actas | Con reparos |
| Atención y reservas al público | 2016, grupo 2 | Medio | Especificación, alcance, glosario, 9 actas | Con ejemplos débiles |
| Gestión de farmacias | 2014, grupo 4 | Medio | Especificación, alcance, 4 de 12 actas | Con reparos |
| Pasaje de lista escolar | 2015, grupo 3 | Alto | Especificación, alcance, 1 acta acumulativa | Contradicción débil |
| Gestión de horas | 2010, grupo 8 | Medio | Especificación, alcance, 4 reuniones | Sin comprobar la fecha de corte |
| Mascotas perdidas (Scrum) | 2016, grupo 1 | Alto | Historias por sprint, 7 actas; sin alcance | Contradicción débil |

## 1. Librería del centro de estudiantes (2008, grupo 8)

Compras, ventas, consignaciones y caja de una librería chica; reemplaza planillas de cálculo.

- **Material:** [grupo 8](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2008/material/mgrupo08.htm). Cinco actas, cinco validaciones con el cliente, alcance, glosario y una especificación de unas 3.200 palabras.
- **Fecha de corte:** 17/9/2008. Los cuatro enunciados salen de las actas del 7/10 y el 22/10.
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
- **Fecha de corte:** 30/8/2013. Los cuatro enunciados salen del acta del 4/9.
- **Vocabulario a explicar:** reparto, pedido pendiente (sin confirmar), *back-order* (orden que se genera cuando falta stock).

| Caso | Lo que plantea el cliente | Lo que estaba documentado |
|---|---|---|
| Contradicción | "Se desea mostrar en el listado de productos si hay o no disponibilidad de stock." | "Al momento de listar los productos no se debe mostrar el stock disponible en la empresa de cada producto." (acta del 28/8) |
| Regla ya acordada | Repartos: "mostrando como primera opción el que se encuentre más próximo al horario de ingreso del pedido" | "En el combo box, está por defecto el Próximo reparto." (acta del 28/8) |
| Pedido nuevo | "solicita que la aplicación contenga un espacio en la que se puedan agregar folletos, promociones o avisos." | No figura. |
| Enunciado ambiguo | "apreciaría tener es poder mostrar total del pedido" | Sin definir qué incluye el total. El 17/10 se confirmó que los precios van sin impuestos. |

- **A favor:** las actas dicen quién pidió cada cosa y registran solicitudes de cambio.
- **En contra:** no hay documento de alcance; lo que queda afuera solo consta en las actas.
- **En contra:** la especificación incluye referencias a la base de datos que hay que quitar.
- **Grupo 3:** mismo cliente, con alcance negociado y cinco validaciones, en PDF. El tope de cinco usuarios por farmacia es fijo en su especificación y configurable en la del grupo 10.

## Otras opciones

- **Obras y mantenimiento edilicio (2005, grupo 2):** pedidos de arreglo que se convierten en órdenes de trabajo. Las actas atribuyen al cliente cada cambio de opinión. Ejemplo: "El cliente nos recordó que los días feriados no deben ser tenidos en cuenta para las órdenes de trabajo planificadas", contra lo acordado antes: "sin ser necesario controlar si son días hábiles o no". Convendría usar seis de las 18 actas. La especificación está publicada y todavía no se leyó; el vocabulario es administrativo.
- **Agenda y presupuestos para oficios (2012, grupo 7):** actas que atribuyen bien y especificación en reglas cortas. Ejemplo: "El cliente solicita que se le quite la opción al usuario de que pueda cancelar el envió de la notificación." El cliente es una empresa de software que imagina el producto, no el negocio que lo usa.
- **Atención y reservas al público (2016, grupo 2):** números, llamado y puestos de una oficina pública. Buena parte de lo que plantea el cliente es de sistemas, y los ejemplos disponibles son respuestas a preguntas del equipo.
- **Gestión de farmacias (2014, grupo 4):** mismo cliente que la droguería. Se publicaron 4 de las 12 actas y hay que explicar precios, recetas y comprobantes.
- **Pasaje de lista escolar (2015, grupo 3):** dominio muy claro ("Sin pasar la de ayer no se puede pasar la de hoy"), pero una sola acta, sin atribución, y contradicciones solo técnicas o de vocabulario.

## Descartados

- **Mascotas perdidas (2016, Scrum):** las reglas están repartidas en seis listas de historias y las actas tienen mucho contenido técnico. Sirve si se quiere un caso con historias de usuario.
- **Gestión de horas (2010):** vocabulario propio (recurso, perfil, contenedor) y un dominio menos cotidiano.
- **Préstamos de un laboratorio (2017):** dos actas cortas; no hay regla ya acordada ni contradicción clara.
- **Bedelía web (2017, Scrum):** no se publicaron las historias ni sus criterios de aceptación.
- **Correo, direcciones en el mapa (2009):** el cliente era técnico y sus planteos son de cartografía y formatos de archivo.
- **Mesa de ayuda (2012):** las actas no registran lo que pidió el cliente.

## Preparación del caso elegido

- Cargar solo la documentación anterior a la fecha de corte.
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

- Leídos en detalle: 17 grupos de 2005 a 2017.
- Sin revisar: 1999 a 2003 y la mayor parte de 2004 a 2007.
