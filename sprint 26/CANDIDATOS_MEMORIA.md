# Caso real para la validación: proyectos candidatos

Fuente: [memoria organizacional](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/index.htm) del Proyecto de Ingeniería de Software (Udelar).

## Decisión

- **Elegido el 3/12/2026:** Obras y mantenimiento edilicio (2005, grupo 2).
- **Reemplaza a la biblioteca** como caso del prototipo.
- Documentos cargados, guion de la demo y resultados: `sprint 26/CASO_REAL.md`.

## A decidir

1. Si se suma un proyecto con documentación de otro tipo (historias de usuario).
2. Si los enunciados de las actas se usan textuales o adaptados a frases dichas por el cliente.

## Propuesta

- **Caso principal:** Obras y mantenimiento edilicio (2005, grupo 2). Es el registro más completo de la memoria, el cliente es el usuario del negocio y hay al menos dos ejemplos por caso.
- **Para mostrar que la herramienta se adapta**, sumar uno de estos dos:
  - Mascotas perdidas (2016, grupo 1): documentación con historias de usuario por sprint. Su contradicción es débil.
  - Droguería, pedidos web de farmacias (2013, grupo 10): otro dominio, con los cuatro casos claros. Su documentación es del mismo tipo que la del caso principal.
- **Alternativa más simple:** Librería del centro de estudiantes (2008, grupo 8). Completa y fácil de entender, pero muy parecida a la biblioteca.

## Criterios

- **Completo:** cantidad y tipos de documentos publicados, contados sobre los 124 grupos de 2004 a 2017.
- **Diverso:** dominio distinto al de la biblioteca y tipo de documentación.
- **Cliente:** si quien habla en las actas es usuario del negocio o personal técnico.
- **Los cuatro casos** del plan de validación (contradicción, regla ya acordada, pedido nuevo, enunciado ambiguo), todos posteriores a una misma fecha de corte. La fecha de corte es el día hasta el que se carga la documentación.

## Comparación

| Proyecto | Año y grupo | Registro publicado | Cliente | Los cuatro casos | Frente a la biblioteca |
|---|---|---|---|---|---|
| **Obras y mantenimiento edilicio** | 2005, grupo 2 | 18 actas, 8 versiones de la especificación, 9 de casos de uso, 6 de alcance, glosario | Usuario del negocio | Sí, dos o más por caso | Otro dominio |
| **Mascotas perdidas** | 2016, grupo 1 | 7 actas, 6 listas de historias por sprint, especificación breve | Usuario y técnico a la vez | Tres; contradicción débil | Otro dominio y otro tipo de documentación |
| **Droguería, pedidos web** | 2013, grupo 10 | 6 actas, 4 versiones de la especificación, glosario; sin alcance | Usuario del negocio | Sí | Otro dominio |
| Librería del centro de estudiantes | 2008, grupo 8 | 5 actas, 5 validaciones, 4 versiones de la especificación, alcance, glosario | Usuario del negocio | Sí | Casi el mismo dominio |
| Optimización de publicidad | 2008, grupo 10 | 10 actas, 4 versiones de la especificación, alcance, glosario | Usuario del negocio | Contradicción y ambiguo con reparos | Otro dominio, muy especializado |
| Documentos clínicos | 2008, grupo 5 | 13 actas, 7 validaciones, 3 versiones de la especificación, alcance | Técnico | Sin ambiguo | Otro dominio, técnico |
| Registro de hemodiálisis | 2007, grupo 4 | 9 reuniones, 6 validaciones, 5 versiones de la especificación | Técnico, con dos reuniones clínicas | Sin ambiguo | Otro dominio, clínico |
| Gestión de incidentes | 2008, grupo 1 | 9 actas, 4 versiones de la especificación, 4 de alcance | Técnico | Sí, pero técnicos | Otro dominio, técnico |
| Atención y reservas al público | 2016, grupo 2 | 9 actas, especificación, alcance, glosario, casos de uso | Analista y técnicos | Con ejemplos débiles | Otro dominio |

## 1. Obras y mantenimiento edilicio (2005, grupo 2)

Pedidos de arreglo de una facultad, que llegan por web, correo, teléfono o en persona y se convierten en órdenes de trabajo que se validan, planifican y cierran.

- **Material:** [grupo 2](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd01/experiencia2005/material05/memoriaOOgrupo2.htm).
- **Cliente:** el administrador de la oficina, presente en las 18 reuniones.
- **Fecha de corte:** 19/9/2005. Quedan nueve reuniones posteriores.
- **Vocabulario a explicar:** orden de trabajo, validar una orden, estados, local, planificación, nivel de cumplimiento.

| Caso | Lo que plantea el cliente | Lo que estaba documentado |
|---|---|---|
| Contradicción | "los días feriados no deben ser tenidos en cuenta para las órdenes de trabajo planificadas" (acta del 27/9) | "la frecuencia se midiera en días sin ser necesario controlar si son días hábiles o no" (acta del 1/9) |
| Regla ya acordada | "las bajas de datos no son físicas, algo que ya sabíamos y habíamos tenido en cuenta" (acta del 4/10) | "Se permite dar de Baja a un empleado en el sistema sin perder el historial de trabajos que realizo." (especificación del 16/9) |
| Pedido nuevo | "una orden de trabajo pueda tener asociados archivos correspondientes a manuales, fichas técnicas u otros documentos" (acta del 27/9) | No figura. |
| Enunciado ambiguo | "las funcionalidades relacionadas con equipamiento le importan mucho como para dejarlas fuera del alcance" (acta del 6/10) | Sin decir cuáles. Se aclaró el 11/10: "no es indispensable manejar el histórico de locales por los que paso un Equipo". |

- **A favor:** las actas distinguen lo que dijo el cliente de lo que respondió el equipo, y registran sus cambios de opinión.
- **A favor:** la especificación se actualiza después de cada reunión, así que se puede comprobar cómo se resolvió cada punto.
- **En contra:** el sistema perdió stock, compras y facturas en octubre; hay que recortar esas partes a mano. La base queda en unas 21.000 palabras.
- **En contra:** la especificación es sobre todo altas, bajas y consultas; las reglas más ricas están en las actas.
- **En contra:** formatos de 2005 y documentos con datos internos de la oficina que hay que quitar.

## 2. Mascotas perdidas (2016, grupo 1)

Aplicación para reportar mascotas perdidas, encontradas y en adopción. El equipo trabajó con Scrum.

- **Material:** [grupo 1](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2016/material/mgrupo1.htm).
- **Fecha de corte:** 7/9/2016. Quedan cuatro reuniones con acta.
- **Qué aporta:** las reglas están en las historias y en sus criterios de demostración, en lenguaje coloquial, y las historias marcan lo que falta definir.

| Caso | Lo que plantea el cliente | Lo que estaba documentado |
|---|---|---|
| Contradicción | "Actualmente los borrados son físicos, y el cliente pidió que sean lógicos." (historias del 16/10) | La especificación permite borrar reportes. Veredicto discutible. |
| Regla ya acordada | "Dijo que era realmente importante que hiciéramos el mapa" (acta del 3/10) | "indicando la ubicación (mediante un mapa) y la fecha del incidente." (especificación) |
| Pedido nuevo | "Todos los clicks que hicieron no tienen feedback" (acta del 19/9) | No figura. |
| Enunciado ambiguo | "Worklist para los admins" (acta del 3/10) | El equipo anotó que faltaba una definición más específica. |

- **En contra:** no hay una contradicción clara, y los dos últimos sprints no tienen acta.
- **En contra:** el cliente es también técnico; cerca de la mitad de las actas es revisión de código.

## 3. Droguería, pedidos web de farmacias (2013, grupo 10)

Las farmacias clientes de una droguería hacen sus pedidos por internet en vez de llamar.

- **Material:** [grupo 10](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2013/material/mgrupo10.htm).
- **Fecha de corte:** 30/8/2013. Los cuatro enunciados salen del acta del 4/9.

| Caso | Lo que plantea el cliente | Lo que estaba documentado |
|---|---|---|
| Contradicción | "Se desea mostrar en el listado de productos si hay o no disponibilidad de stock." | "Al momento de listar los productos no se debe mostrar el stock disponible en la empresa de cada producto." (acta del 28/8) |
| Regla ya acordada | Repartos: "mostrando como primera opción el que se encuentre más próximo al horario de ingreso del pedido" | "En el combo box, está por defecto el Próximo reparto." (acta del 28/8) |
| Pedido nuevo | "solicita que la aplicación contenga un espacio en la que se puedan agregar folletos, promociones o avisos." | No figura. |
| Enunciado ambiguo | "apreciaría tener es poder mostrar total del pedido" | Sin definir qué incluye el total. El 17/10 se confirmó que los precios van sin impuestos. |

- **A favor:** las actas dicen quién pidió cada cosa.
- **En contra:** no hay documento de alcance, y la especificación incluye referencias a la base de datos que hay que quitar.

## 4. Librería del centro de estudiantes (2008, grupo 8)

Compras, ventas, consignaciones y caja de una librería chica.

- **Material:** [grupo 8](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2008/material/mgrupo08.htm).
- **Fecha de corte:** 17/9/2008. Los cuatro enunciados salen de las actas del 7/10 y el 22/10.

| Caso | Lo que surge en la reunión | Lo que estaba documentado |
|---|---|---|
| Contradicción | "se limita al perfil “Auditor” la realización de reportes exclusivamente" (acta del 22/10) | "reportes a ser utilizados por los usuarios con perfil encargado o auditor" (especificación) |
| Regla ya acordada | Historial de un libro: "los campos que están planteados en el documento de requerimientos son aceptables." (acta del 22/10) | La especificación describe el "Histórico de un Libro". |
| Pedido nuevo | "notificaciones a clientes vía e-mail así como obtener el historial de adquisiciones de un cliente." (acta del 22/10) | No figura. |
| Enunciado ambiguo | "Agregar campo de descuento" (acta del 7/10) | Sin definir. El acta del 22/10 pide "ingresar un porcentaje en vez de un valor". |

- **En contra:** la especificación final y el alcance no coinciden en dos temas, y las actas mezclan lo que dijo el cliente con conclusiones de la reunión.

## Otros leídos

- **Optimización de publicidad (2008):** reglas numéricas claras, pero hay que aprender unos veinte términos de planificación de medios.
- **Documentos clínicos (2008) y registro de hemodiálisis (2007):** muchas actas, pero el cliente es personal de informática y los planteos son de estándares y plataformas.
- **Gestión de incidentes (2008):** las mejores actas en preguntas y respuestas; todo gira sobre decisiones de implementación.
- **Generador de datos de prueba (2006) y ventanilla del correo (2004):** dominio técnico el primero; del segundo se pudo bajar un tercio de los archivos.
- **Atención y reservas al público (2016):** buena parte de los planteos es de sistemas y los ejemplos son respuestas a preguntas del equipo.
- **Gestión de farmacias (2014):** se publicaron 4 de las 12 actas.
- **Pasaje de lista escolar (2015):** una sola acta, sin decir quién pidió qué.
- **Agenda y presupuestos para oficios (2012):** el cliente es una empresa de software que imagina el producto.
- **Gestión de horas (2010), préstamos de un laboratorio (2017), bedelía web (2017), direcciones en el mapa (2009) y mesa de ayuda (2012):** pocas actas, o actas que no registran lo que pidió el cliente.

## Preparación del caso elegido

- Cargar solo la documentación anterior a la fecha de corte, y la de un solo grupo: los pedidos nuevos de un grupo suelen figurar en los documentos del otro.
- Convertir los documentos a texto y partirlos por tema; son más largos que toda la documentación actual de la biblioteca.
- Poner fecha a cada acta y escribir el índice y la descripción del proyecto que usa el prototipo.
- Quitar los nombres de personas y los datos internos de las organizaciones.
- Escribir el guion, la hoja de contexto para el participante y el resultado esperado de cada caso.
- Rehacer los casos de prueba del prototipo, hoy atados a la biblioteca, y volver a medir la demora.
- El material real cubre requisitos, actas, alcance, glosario y casos de uso. No trae tickets ni políticas.

## Limitaciones a declarar

- Las actas están en tercera persona; adaptarlas a frases del cliente introduce un sesgo.
- El cliente trabajaba con estudiantes y los documentos fueron escritos por estudiantes evaluados.
- Las organizaciones quedan identificables por los enlaces. En la tesis hay que decidir si se nombran.
- Los documentos pasan por servicios externos (modelo de lenguaje y transcripción) y los participantes los ven en pantalla.

## Cobertura

- Contados por cantidad de documentos: los 124 grupos de 2004 a 2017 con requisitos publicados.
- Leídos en detalle: 23 grupos, incluidos los ocho más completos de esa cuenta.
- Sin leer: un proyecto de programas de empleo (2007), cuyos archivos no se pudieron bajar, y los años 1999 a 2003.
