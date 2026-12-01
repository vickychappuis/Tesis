# Proyectos candidatos de la memoria organizacional

Proyectos reales del Proyecto de Ingeniería de Software (Udelar) que pueden servir como caso para la validación. Fuente: [memoria organizacional](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/index.htm), relevada el 1/12/2026. El detalle del sitio está en `sprint 25/MEMORIA_PIS.md`.

## Recomendación

1. **Librería del CEI (2008):** el dominio más fácil de entender y el más parecido a la biblioteca del prototipo.
2. **Droguería, pedidos web de farmacias (2013):** las actas que mejor registran lo que pidió el cliente.

Los dos tienen dos grupos que trabajaron para el mismo cliente, cada uno con su documentación.

## Cómo se eligieron

- Se revisaron los 52 grupos de 2008 a 2013, los años con más actas de reunión con el cliente.
- Se leyó la documentación de requisitos de seis grupos (cuatro proyectos) con dominios cotidianos.
- Criterios, tomados del plan de validación (`sprint 26/PLAN_VALIDACION.md`):
  - El dominio se entiende sin estudio previo.
  - Hay especificación de requisitos, alcance y actas con el cliente.
  - Las actas dan ejemplos reales para los cuatro casos: contradicción, regla ya acordada, pedido nuevo y enunciado ambiguo.

| Proyecto | Año y grupos | Se entiende sin estudio | Actas con el cliente | Ejemplos para los cuatro casos |
|---|---|---|---|---|
| **Librería del CEI** | 2008, grupos 8 y 11 | Alto | 5 y 7 reuniones | Sí |
| **Droguería (pedidos web)** | 2013, grupos 3 y 10 | Alto | 3 y 6 reuniones | Sí |
| Gestión de horas | 2010, grupo 8 | Medio | 4 reuniones | Sí |
| Mesa de ayuda | 2012, grupo 4 | Medio | 3, sin detalle | No: falta la contradicción |

## 1. Librería del CEI (2008)

Sistema para la librería del Centro de Estudiantes de Ingeniería: compras, ventas y consignaciones de libros, y control de la caja. Reemplaza planillas de cálculo. Lo usan becarios y un encargado.

- **Material:** [grupo 8](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2008/material/mgrupo08.htm) (174 archivos) y [grupo 11](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2008/material/mgrupo11.htm) (185 archivos).
- **Grupo 8:** documentación corta y llana, que cubre todo el proyecto. Cinco actas, cinco validaciones con el cliente, alcance y glosario. La especificación tiene unas 3.200 palabras.
- **Grupo 11:** solo el inicio del proyecto, con más detalle del negocio. Un acta incluye comentarios escritos por el propio cliente, en primera persona.
- **Vocabulario a explicar:** consignación, remito, comprobante de tarjeta, crédito de la casa.

Ejemplos reales del grupo 8 (citas textuales):

| Caso | Lo que plantea el cliente | Lo que estaba documentado |
|---|---|---|
| Contradicción | "cuando se realiza pago de cuotas con crédito de la casa, el consultar total caja del sistema no estaría reflejando lo que en realidad hay en la caja de la librería." (acta del 7/10) | El alcance lista "Pago de Cuota" entre lo que queda afuera. |
| Regla ya acordada | "Resulta importante el poder exportar el contenido de los informes a planillas excel." (acta del 21/8) | "Estos reportes deberán poder ser exportados a planillas de tipo Excel." (especificación) |
| Pedido nuevo | "notificaciones a clientes vía e-mail así como obtener el historial de adquisiciones de un cliente." (acta del 22/10) | No figura. |
| Enunciado ambiguo | "Cuando hay un pago con tarjeta, que campo llenar, recibo o Numero Documento?" (acta del 7/10) | Sin definir. |

- **Desenlace conocido:** el pago de cuotas se agregó después ("A pedido del cliente se decidió agregar la funcionalidad de registrar los pagos de cuotas"), así que el veredicto esperado se puede comprobar.
- **Dos grupos, respuestas distintas:** abrir y cerrar la caja queda afuera para el grupo 8 y adentro para el grupo 11. El mismo enunciado da veredictos distintos según la documentación cargada.
- **En contra:** las actas están en tercera persona, salvo los comentarios del cliente del grupo 11. La especificación final del grupo 8 tiene contradicciones internas con su alcance.

## 2. Droguería: pedidos web de farmacias (2013)

Aplicación web para que las farmacias clientes de una droguería hagan sus pedidos por internet en vez de llamar por teléfono: buscar productos, armar el pedido, elegir forma de pago y reparto, y confirmar.

- **Material:** [grupo 3](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2013/material/mgrupo3.htm) (149 archivos) y [grupo 10](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2013/material/mgrupo10.htm) (152 archivos).
- **Grupo 10:** seis actas de todo el proyecto, con lo que pidió el cliente atribuido explícitamente y secciones fijas de solicitudes de cambio. No tiene documento de alcance ni validaciones.
- **Grupo 3:** tres actas, alcance negociado y cinco validaciones con pedidos marcados como obligatorios o deseables.
- **Vocabulario a explicar:** reparto, pedido abierto, pedido pendiente por falta de stock.

Ejemplos reales del grupo 10 (citas textuales):

| Caso | Lo que plantea el cliente | Lo que estaba documentado |
|---|---|---|
| Contradicción | "Se desea mostrar en el listado de productos si hay o no disponibilidad de stock." (acta del 4/9) | "Al momento de listar los productos no se debe mostrar el stock disponible en la empresa de cada producto." (acta del 28/8) |
| Regla ya acordada | "Se verifica existencia de stock para los productos solicitados y si hay faltantes se genera el backorder." (acta del 16/9) | "Al confirmar el pedido se verifica el stock notificando si hay algún producto faltante. En caso de haberlo se genera un back-order." (especificación) |
| Pedido nuevo | "solicita que la aplicación contenga un espacio en la que se puedan agregar folletos, promociones o avisos." (acta del 4/9) | No figura. |
| Enunciado ambiguo | "También debería ser compatible con Mozilla Firefox y Google Chrome pero aún no se han definido las versiones." (acta del 28/8) | Sin definir. |

- **Dos grupos, respuestas distintas:** el tope de cinco usuarios por farmacia es fijo para el grupo 3 y configurable para el grupo 10; el stock y la contraseña también difieren.
- **En contra:** la especificación del grupo 10 mezcla nombres de tablas y campos de la base de datos dentro de las reglas, que habría que quitar. Los documentos del grupo 3 están en PDF y el texto sale con cortes de línea.

## 3. Gestión de horas (2010, grupo 8)

Sistema interno para que los empleados de una empresa de software registren las horas trabajadas por proyecto y tarea, con alertas y reportes para los líderes.

- **Material:** [grupo 8](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2010/material/mgrupo8.htm) (161 archivos). Actas en formato de pregunta del equipo y respuesta del cliente, y cinco validaciones.
- **Ejemplo de contradicción:** el cliente pide "que un usuario tenga mas de un perfil asociado", cuando una semana antes había dicho "en el sistema un usuario va a tener un único perfil".
- **En contra:** vocabulario propio que exige glosario (recurso, perfil, contenedor) y un dominio menos cotidiano para alguien que no trabaja en software. No hay un segundo grupo con el mismo cliente.

## 4. Mesa de ayuda (2012, grupo 4)

Sistema para registrar y atender incidentes de los clientes de una empresa de servicios informáticos.

- **Material:** [grupo 4](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd02/experiencia2012/material/mgrupo4.htm) (96 archivos).
- **Descartado:** las reglas de negocio son buenas ("Dicho pedido de conformidad tiene un plazo de espera de 48 horas en el sistema sin contabilizar los sábados y domingos."), pero las tres actas solo listan temas tratados y no hay validaciones. No hay ninguna contradicción real del cliente para usar.

## Qué habría que hacer con el elegido

- Pasar los documentos a markdown: están en `.doc` dentro de `.zip` (2008) y en `.doc`, `.docx` y `.pdf` (2013).
- Quitar los nombres de personas: los documentos traen nombres completos de estudiantes y de representantes del cliente.
- Elegir qué versión de cada documento es la vigente, porque hay varias por iteración.
- Reescribir los enunciados de las actas como frases dichas por el cliente, porque están en tercera persona.
- Guardar los documentos fuera del repo público de la tesis.

## Para decidir con Daniel

- ¿El proyecto real reemplaza a la biblioteca en las sesiones, o se suma como segundo caso para mostrar que la herramienta se adapta?
- ¿Se usa la documentación de un solo grupo o la de los dos grupos del mismo cliente?
