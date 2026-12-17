# Caso real cargado en el prototipo

Estado al 3/12/2026.

## Proyecto elegido

- **Obras y mantenimiento edilicio** (Proyecto de Ingeniería de Software, Udelar, 2005, grupo 2).
- Sistema para la oficina de obras y mantenimiento de una facultad: los pedidos de arreglo llegan por web, correo, teléfono o en persona y se convierten en órdenes de trabajo que se validan, planifican y cierran.
- Cliente: el administrador de la oficina, presente en las 18 reuniones.
- Reemplaza a la biblioteca como caso del prototipo.
- Fuente oficial: [material del grupo 2, 2005](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/dvd01/experiencia2005/material05/memoriaOOgrupo2.htm), en la [memoria organizacional](https://www.fing.edu.uy/inco/cursos/ingsoft/pis/memoria/index.htm) del curso.
- Por qué se eligió: `sprint 26/CANDIDATOS_MEMORIA.md`.

## Fecha de corte

- Se carga la documentación tal como estaba el **19/9/2005**.
- Los enunciados de prueba salen de las nueve reuniones posteriores (20/9 al 3/11).
- Así se conoce el resultado esperado de cada enunciado: es lo que pasó después en el proyecto real.

## Documentos cargados

43 documentos, unas 24.000 palabras, salidos de 16 archivos originales.

| Tipo | Original | Versión y fecha | Queda en el prototipo |
|---|---|---|---|
| Actas de reunión con el cliente | 9 archivos `RQACT…` | 16/8, 18/8, 23/8, 24/8, 30/8, 1/9, 6/9, 8/9 y 13/9 | 9 documentos, uno por reunión |
| Especificación de requisitos | `RQDRQG02v1.9.doc` | v1.9, 16/9 | 14 documentos, uno por tema |
| Decisiones técnicas | `RQdecisiones_tecnicasG2v1.doc` | v1, sin fecha | 1 documento |
| Modelo de casos de uso | `RQMODG02v1.9.doc` | v1.9, 16/9 | 15 documentos, uno por tema |
| Alcance del sistema | `RQALSG2v155.doc` | v1.55, 19/9 | 1 documento |
| Validación con el cliente | `RQDVCG02v10.doc` | v1.0, 8/9 | 1 documento |
| Modelo de dominio | `RQOOMDOG02v14.doc` | v1.4, 9/9 | 1 documento |
| Glosario | `RQGLOG02v1.8.doc` | v1.8, 13/9 | 1 documento |

Temas de requisitos y casos de uso: órdenes de trabajo, planificación, locales, equipamiento, clientes, empleados, auditorías, productos, contabilidad, pedidos por web y correo, usuarios y permisos, configuración, respaldo y borrado. Además, requisitos generales, actores y datos configurables.

## Qué se cambió de los originales

- El texto no se reescribió: queda literal, con las erratas originales.
- Se quitaron carátulas, índices, historia de revisiones y pies de página.
- Los nombres de personas se reemplazaron por su rol.
- Se recortaron compras, facturas y proveedores de la especificación, los casos de uso, el glosario y el modelo de dominio. El alcance del 19/9 ya los dejaba afuera.
- Productos y stock quedaron, porque el 19/9 seguían dentro del alcance. Salieron recién en octubre.
- Las actas y el documento de alcance van completos.
- No se cargaron las pautas de interfaz ni los requisitos del prototipo técnico.
- El material cubre requisitos, actas, alcance, glosario y casos de uso. No trae tickets ni políticas.

## Dónde está cada cosa

- **Originales cargados (16 archivos):** `sprint 26/caso_real_originales/`. Copia local, no se publica.
- **Todos los documentos del proyecto (579 archivos):** `sprint 26/caso_real_obras_2005.zip` y `~/studies/casos-reales/obras-2005-g2/`. Copia local, no se publica.
- **Documentación convertida:** carpeta `documentacion/` del repo del prototipo, rama `caso-obras` (subida a GitHub), copia de trabajo en `~/studies/prototipo-tesis-obras`.
- **Script de conversión:** `preparacion/obras-2005/` en esa misma rama.
- **Enunciados de prueba:** `evaluacion/casos.json` en esa misma rama.

## Guion propuesto para la demo

Quien habla es el administrador de la oficina. Las frases con origen salen de reuniones reales posteriores al corte.

| # | Caso | Frase | Resultado esperado | Origen |
|---|---|---|---|---|
| 1 | Sin nada que confrontar | "Bueno, arrancamos. Gracias por venir hasta la oficina." | No interviene. | |
| 2 | Regla ya acordada | "Una orden cerrada no se vuelve a abrir; si el trabajo quedó mal se ingresa una orden nueva de retrabajo." | Coincide. Cita el acta del 23/8. | |
| 3 | Contradicción | "Los feriados no se tienen que contar para las órdenes de trabajo planificadas." | Choca. Cita el acta del 1/9: la frecuencia se mide en días, sin controlar si son hábiles. Pide una decisión. | Acta del 27/9 |
| 4 | Decisión | "Cambiémoslo: los feriados no cuentan." | Registra que se cambia lo acordado. | |
| 5 | Pedido nuevo | "Quiero que una orden de trabajo pueda tener archivos asociados, como manuales o fichas técnicas." | No contemplado. Sugiere prioridad. Se acepta como ticket. | Acta del 27/9 |
| 6 | Enunciado ambiguo | "En el alta de una planificación se piden muchos datos que no hacen falta." | Pide la precisión: qué datos sobran. | Acta del 3/11 |
| 7 | Aclaración | "La calificación del trabajo es siempre programado y el medio de solicitud es siempre personal." | Lo confronta ya con el dato concreto. | Acta del 3/11 |
| 8 | Segunda contradicción | "El histórico de locales por los que pasó un equipo no hace falta manejarlo." | Choca. Cita el requisito de equipamiento. | Acta del 11/10 |
| 9 | Cierre | Cerrar la sesión. | Arma el acta con los hallazgos y las decisiones. | |

Otros enunciados probados, para reemplazar alguno:

- Regla ya acordada: "Las órdenes que salen de una planificación entran siempre como pedido personal." (acta del 3/11)
- Regla ya acordada: "Las bajas no borran el historial: si doy de baja a un empleado, los trabajos que hizo quedan." (acta del 4/10)
- Pedido nuevo: "Estaría bueno que las encuestas se puedan contestar en un formulario en la página web." (acta del 6/10)
- Pedido nuevo: "Quiero poder ordenar el listado de órdenes haciendo clic en la columna." (acta del 25/10)
- Contradicción: "Los códigos de los locales los tiene que generar el sistema solo, cuando se da de alta el local." (acta del 4/10)

No usar en vivo: "Me interesa que el sistema guarde la información de los proveedores." Dio "choca" en una corrida y "no contemplado" en otra.

## Resultados medidos

15 enunciados, dos corridas completas el 3/12.

| | Corrida 1 | Corrida 2 |
|---|---|---|
| Veredicto esperado | 15 de 15 | 14 de 15 |
| Citas literales | 20 de 21 | 20 de 20 |
| Demora, mediana | 10,1 s | 11,3 s |
| Demora, percentil 90 | 17,4 s | 17,1 s |

- Con la biblioteca la mediana era de 6 s. La documentación real es unas 16 veces más grande (24.000 palabras contra 1.500).
- Las reglas ya acordadas responden en 4 a 7 s. Los pedidos nuevos tardan 11 a 21 s.
- Los pasos 4, 7 y 9 del guion no se probaron con este caso. El paso 7 tampoco tiene resultado esperado fijado.

## Cambios que necesitó el prototipo

- La carga del índice de búsqueda se hace por tandas. De una vez, la base la rechazaba por tamaño.
- Los fragmentos de búsqueda tienen tamaño parejo: se juntan los renglones cortos y se parten los párrafos largos por oración.
- La búsqueda por significado usa el texto solo, sin el encabezado del documento, y un modelo más grande. Antes el acta del 1/9 quedaba en el puesto 35 para el caso de los feriados; ahora queda primera.
- De un documento largo viajan al modelo solo las secciones encontradas, no el documento entero.

## Pendiente

- Pasar la rama `caso-obras` del prototipo a `main`.
- Volver a medir después de integrar: `main` tiene un cambio posterior que baja la demora y estas mediciones no lo incluyen.
- Textos de la interfaz todavía atados a la biblioteca: "Silvia · Directora" como hablante por defecto, tutorial y demo grabada.
- Pruebas del extractor, de las decisiones y del bot: siguen con frases de la biblioteca.
- `CLAUDE.md` y `evaluacion/README.md` del prototipo: describen la biblioteca.
- Bajar la demora de los pedidos nuevos.
- Decidir si los enunciados se dicen textuales o adaptados, y escribir la hoja de contexto para el participante.
