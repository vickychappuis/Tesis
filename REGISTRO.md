# Registro de avance - Tesis

> Flujo de trabajo sprint por sprint. Los nombres de archivo corresponden a los del repositorio.
> Referencias: `sprint 12/REFERENCIAS.*` (corpus del mapeo) y `sprint 15/FUENTES_MARCO.*` (anclajes del marco);
> unificadas en `biblio.bib` del proyecto Overleaf al arrancar la redacción (sprint 18).

---

## Sprint 1 — 1 feb → 13 feb 2026

- Planteo de la idea de investigación

---

## Sprint 2 — 18 feb → 4 mar 2026

- Crear el repositorio
- Formular la pregunta de investigación y las subpreguntas
- Definir palabras clave (tabla de dimensiones con conceptos centrales y sinónimos)
- Búsqueda general exploratoria en Google Scholar con combinaciones iniciales de términos
- Archivo: `sprint 2/pregunta-y-busqueda.md`; primeros PDFs descargados

---

## Sprint 3 — 5 mar → 18 mar 2026

- Lectura a fondo de los artículos hallados en Google Scholar
- Papers analizados (con notas y citas por importancia en `sprint 3/sprint-3.md`):
  - *Empowering Agile-Based Generative Software Development through Human-AI Teamwork* (AgileGen)
  - *Communicative Agents for Software Development* (ChatDev)
  - *The Stakeholder Perspective in the Generative AI Scenario and the AI-Stakeholders* (Pirozzi)
  - *Integrating Generative AI for Advancing Agile Software Development* (Gharib et al.)
  - *Impact of Generative AI in the Software Development Life Cycle* (Mohamed)
- Idea conceptual: fuerte vínculo con BDD/Gherkin como puente negocio-técnica; explorar también MDD

---

## Sprint 4 — 19 mar → 25 mar 2026

- Refinar el string de búsqueda probando variantes (String 1, 1b "team dynamics", 2, 3, 4, 5)
- Buscar en buscadores académicos: Timbó (ANII / EBSCO), IEEE Xplore y Springer
- Limitaciones documentadas:
  - ACM Digital Library: requería cuenta premium para filtros avanzados → no se buscó en este sprint
  - IEEE Xplore: bug en el filtro de rango de fechas (no dejaba elegir años anteriores a 2025)
- Decisión: se elige **String 2** como string para continuar
- Archivo: `sprint 4/busqueda.md`

---

## Sprint 5 — 26 mar → 8 abr 2026

- Búsqueda con String 2 (`"generative AI" AND ("business users" OR clients OR stakeholders) AND "software development"`) en las bases priorizadas:
  - ACM: 0 resultados (luego se descubrió que había sido por buscar en la lupa/ámbito equivocado; se rehízo en sprint 6) · IEEE Xplore: 21 · ScienceDirect: 313 (192 cargados) · Springer: ya hecho en sprint 4 · Web of Science: sin acceso a búsqueda por documentos · Wiley: 136 (100 cargados)
- Filtro temporal: 2023 en adelante (lanzamiento de ChatGPT a fines de 2022)
- Definición de criterios de inclusión/exclusión (idioma, tipo de fuente, temáticos I1–I3) y de la escala de relevancia verde / amarillo / rojo
- Primera **clasificación por título** de los resultados → `sprint 5/01_clasificacion_por_titulo.xlsx` (IEEE, ScienceDirect, Springer, Wiley)
- Archivos de apoyo: `sprint 5/busqueda.md`, `sprint 5/resultados-*.md`

---

## Sprint 6 — 9 abr → 7 may 2026

### 1. Incorporación de ACM (1ª pasada — por título)

- Se relevó ACM correctamente y se sumaron sus resultados (~408 filas en la hoja `ACM_Filtrado`). El 0 del sprint 5 se debió a haber buscado en la lupa/ámbito equivocado de ACM, no al String 2
- Resultado: corpus completo con las 5 fuentes, clasificado por título (verde/amarillo/rojo) → `sprint 6/01_clasificacion_por_titulo_con_acm.xlsx`

### 2. Lectura de abstracts (2ª pasada)

- Sobre los que no quedaron en rojo se leyeron los **abstracts** y se reclasificó, incorporando comentarios del tutor (columna "Daniel") → `sprint 6/02_clasificacion_por_abstract.xlsx`
- `sprint 6/README.MD`: link a la planilla de Google Sheets con la clasificación

---

## Sprint 7 — 7 may → 14 may 2026

- Diseño y formalización del **protocolo de la revisión sistemática (SLR)**
- Guía del SLR: `sprint 7/SLR/Guia_SLR_GenAI_feedback_software.docx`
- Segunda versión de la guía, enviada por Daniel el 4/6 (criterios para literatura gris y sección de contexto): `sprint 7/SLR/Guia_SLR_GenAI_feedback_v2_4jun.docx`
- Material metodológico de base: PRISMA 2020 (checklist + flow diagram) y libro de Wohlin sobre experimentación / snowballing (`sprint 7/SLR/material/`)
- Nota: el backward/forward snowballing se **ejecutó en el sprint 8**, no aquí

---

## Sprint 8 — 20 may → 21 may 2026

### 1. Resolución de amarillos pendientes del sprint 6

- Se reabrió `01_clasificacion_final_y_corpus.xlsx` (mismo archivo que sprint 6, con columnas nuevas agregadas: "Nueva clasificación", "Definición final amarillos", "Justificación")
- Se releyeron los abstracts completos de los ~93 papers que habían quedado en amarillo (y se revisaron también algunos verdes que generaban dudas)
- Resultado: la gran mayoría pasaron a rojo (descartados); muy pocos confirmados verde
- Fuentes con mayor volumen de amarillos resueltos: ScienceDirect (~29), ACM (~25), Wiley (~13)

### 2. Definición del corpus SLR final

- Con los verdes confirmados de todas las fuentes (IEEE, ACM, ScienceDirect, Springer, Wiley) se armó la hoja `Finales_fuentes` en `01_clasificacion_final_y_corpus.xlsx`
- Corpus final: **10 papers**, cada uno con nombre, tipo, año, DOI y entrada BibTeX completa
- El BibTeX quedó guardado dentro de la propia planilla (columna `bibtex`), no en un `.bib` aparte

### 3. Backward snowballing

- Para cada paper del corpus se listaron todas sus referencias → `03_backward_snowballing.xlsx`
- Cubiertos: 8 de 10 papers (no incluidos: Fischer & Lang y Generative AI for RE / Cheng et al.)
- Total: ~497 referencias listadas entre las 8 hojas
- Listas **sin clasificar**; la clasificación se hizo en sprint 9

### 4. Forward snowballing

- Para cada paper se buscaron los trabajos que lo citaron → `02_forward_snowballing.xlsx`
- Cubiertos: 7 de 10 papers
- Total: ~158 papers citantes relevados
- Listas **sin clasificar**; la clasificación se hizo en sprint 9

### 5. Descarga de PDFs

- 9/10 papers descargados en `sprint 8/papers seleccionados/`
- Sin acceso abierto: *Business Process Discovery Through Agentic Generative AI* (Lindenberg et al., 2025) — ver `sprint 8/notas.md`
- *Generative Artificial Intelligence for Requirements Engineering in Software Development* (Fischer & Lang, 2026): inicialmente no disponible, obtenido antes del cierre del sprint

---

## Sprint 9 — 21 may → 28 may 2026

### 1. Lectura adicional

- Paper leído: *User-Centered Design with AI in the Loop: A Case Study of Rapid User Interface Prototyping with "Vibe Coding"*
- Se obtuvo el PDF de Fischer & Lang (2026) que faltaba del corpus

### 2. Clasificación del snowballing (lo iniciado en sprint 8)

- **Backward**: se clasificaron las ~497 referencias citadas (verde/rojo), con resumen del revisor por entrada → `sprint 9/01_backward_snowballing_clasificado.xlsx`
- **Forward**: se clasificaron los ~158 papers citantes → `sprint 9/02_forward_snowballing_clasificado.xlsx`
- Se agregaron comentarios para el tutor (Daniel)

---

## Sprint 10 — 29 may → 4 jun 2026

- Búsqueda de **literatura gris** desde 2023 en adelante, usando el string base adaptado lo mínimo por buscador
- Fuentes: Google Search, arXiv, SSRN y Zenodo (intentando relevar los primeros ~150 resultados de cada una)
- Planilla compilada con una hoja por fuente y clasificación por tipo (white paper, documentación técnica, blog profesional, reporte industrial, preprint, presentación, repositorio, estudio de caso, etc.), con una segunda pasada de relevancia → `sprint 10/01_resultados_compilados.xlsx`
- Archivos de apoyo: `sprint 10/README.md`, `sprint 10/*_resultados.md`

---

## Sprint 11 — 4 jun → 11 jun 2026

### 1. Búsquedas específicas por dimensión

- Búsquedas más finas ajustadas a las dimensiones del problema: B (feedback/iteración), C (roles), D (validación de negocio), E (efectos), F (usuarios no técnicos), más una tanda de búsquedas de SaaS → `sprint 11/01_busquedas_por_dimension.xlsx` y segunda pasada de Google → `sprint 11/02_segunda_pasada_google.xlsx`
- Detalle de strings y resultados en `sprint 11/busquedas-especificas.md`

### 2. Relevamiento de startups / productos

- Productos que cubren parte del loop, con funcionalidad, evidencia pública y relación con la pregunta de investigación → `sprint 11/startups_relacionadas.md`
  - YC: Tusk, Sweep, Emergent, Kraftful, Versive
  - No-YC: Devin (Cognition), PM Agent (Heizen), Codegen (ClickUp)

### 3. Reunión con el tutor (`sprint 11/resumen_call.md`)

- Delimitación del foco: implementación + validación con producto ya construido; quedan **fuera** prototipado, ingeniería de requisitos inicial, diseño UX temprano y mantenimiento
- Conceptos emergentes a incorporar: **impersonación / stakeholder IA** y **"firewall" de feedback** (validar el feedback del stakeholder contra requisitos ya definidos)
- Distinciones a documentar: feedback sobre prototipo vs producto; escenario con código (copilot) vs sin tocar código (tipo Figma/generadores)
- Se definieron tareas para el sprint 12

---

## Sprint 12 — 11 jun → 25 jun 2026

- A partir de la reunión con el tutor, se armó en `sprint 11/resumen_call.md` (sección "Próximos pasos — Sprint 12") la lista de tareas pendientes a encarar en este sprint, cada una con su estado (hecho / en curso / pendiente / con Daniel / no llegué)
- Resultado: se logró avanzar sobre las tareas definidas para el sprint y dejar consolidado el trabajo pendiente para el siguiente ciclo

---

## Sprint 13 — 25 jun → 2 jul 2026

- Sprint de 1 semana para repensar el valor del feedback del stakeholder y analizar si cambia entre la etapa de prototipo y la etapa iterativa del desarrollo en metodología ágil
- Se cumplió con lo planificado y se cerró con una reunión con el tutor (`sprint 13/resumen_call.md`): reencuadre como mapeo de literatura y definición de las tareas para el sprint 14

---

## Sprint 14 — 2 jul → 9 jul 2026

- Construcción de la primera versión del marco del proceso de desarrollo con zoom en la etapa de feedback (ver "Próximos pasos — Sprint 14" en `sprint 13/resumen_call.md`)
- Call con Daniel (9 jul): validación del marco y comentarios para profundizarlo (anclar en bibliografía de Scrum, uniformar notación, reforzar la capa IAG con los 4 artículos del tutor, rascar la Sprint Review). Resumen en `sprint 14/resumen_call.md`

---

## Sprint 15 — 10 jul → 29 jul 2026

- Profundizar el marco según los comentarios del sprint 14 (ver "Próximos pasos — Sprint 15" en `sprint 14/resumen_call.md`): anclaje en la Scrum Guide 2020, notación única (BPMN), refuerzo de la capa IAG con los 4 artículos del tutor, desdoblamiento de la Sprint Review y figura propia de los escenarios S1–S4
- Resultado: `sprint 15/MARCO_PROCESO_FEEDBACK_v2.md` (autocontenido, reemplaza al del sprint 14), con el núcleo recortado a **A2b + A2c** y la **propuesta de la PoC** bajada al marco como `[propuesta]` en sec. 5.1. Fuentes verificadas en `sprint 15/FUENTES_MARCO.md` / `.bib`; resumen para la reunión y decisiones abiertas en `sprint 15/CAMBIOS_DESDE_V1.md`

**Pendiente:** segunda pasada con Daniel sobre el marco v2 (`sprint 15/CAMBIOS_DESDE_V1.md` como guía de la reunión).

---

## Sprint 16 — 30 jul → 10 ago 2026

- Call con Daniel (30 jul, `sprint 15/resumen_call.md`): desacoplar el marco de Scrum y contarlo de lo general a lo particular; él dejó por escrito la narrativa de la v3
- Resultado: `sprint 16/MARCO_PROCESO_FEEDBACK_v3.md`, resumen ejecutivo con las 6 secciones de esa narrativa, figuras literales de Sommerville y el BPMN del v2. Asignaciones de la sec. 4 verificadas contra los PDF; en lo relevado no aparecen estudios de la validación del stakeholder sobre software construido, que es el hueco de la tesis
- Referencias nuevas verificadas (Virk, Fawzy, Sharma) sumadas a `REFERENCIAS.xlsx`; cautelas de citado para la memoria en `sprint 16/NOTAS_MEMORIA.md`

**Pendiente:** ~~enviar la v3 a Daniel~~ (discutida en la call del 11/8: marco cerrado).

---

## Sprint 17 — 11 ago → 24 ago 2026

- Call con Daniel (11 ago, `sprint 16/resumen_call.md`): marco v3 cerrado, la revisión se presenta como bibliográfica (no SLR), y quedan dos tareas sobre el corpus antes de definir la PoC
- Chequeo del corpus (`sprint 17/CHEQUEO_CORPUS.md`): las 18 referencias del marco tienen origen documentado; Geyer, Torun y Busany fueron descartadas por el screening y reentraron por gris, el argumento para el encuadre de revisión bibliográfica. Gráfico de origen en `sprint 17/assets/origen_papers_marco.svg`
- Recodificación de los descartados contra las categorías nuevas: 1066 filas únicas releídas, ~23 candidatos que caen en las categorías 4.1–4.7 (los azules del sprint 8 incluidos). 4.5 sigue vacía y 4.7 solo junta generación de artefactos: los dos huecos de la tesis resisten. Resumen visual y candidatos en `sprint 17/PARA_CALL_24-08.md`
- El marco v3 no se modificó: los candidatos se deciden con Daniel

- Call con Daniel (24 ago, `sprint 17/resumen_call.md`): trazabilidad del corpus validada, la documentación se cierra rápido sin marco formal de revisión, y el foco pasa al prototipo (definirlo es lo riesgoso; la validación puede ser liviana)

**Pendiente (sprint 18):** ~~índice del Overleaf y 3-4 ideas de prototipo para OK de Daniel~~ (hechos, ver sprint 18); leer la tabla de candidatos e incorporar lo que valga. Próxima reunión: lunes 31/8 o jueves 3/9, 15:00.

---

## Sprint 18 — 25 ago → 7 sep 2026

- Índice del Overleaf (`sprint 18/INDICE_OVERLEAF.md`) aprobado, con revisión y resultados en un solo capítulo
- Primera versión en el Overleaf de introducción, background, revisión y resultados
- Tres ideas de prototipo evaluadas con un criterio: el actor de negocio tiene que quedar afectado
- Call con Daniel (3 set, `sprint 18/resumen_call.md`): prototipo elegido, el asistente de sesiones de feedback que chequea contra las reglas y requisitos del proyecto

---

## Sprint 19 — 4 sep → semana del 14 sep 2026

- Capítulo único "El feedback mediado por IAG" en el Overleaf
- V2 de la revisión cerrada, con sus cifras verificadas contra la documentación de proceso
- Definición de la PoC y borrador del abstract escritos
- Con Daniel se acordó pasar a la implementación del prototipo

**Para decidir con Daniel:** candidatos para la categoría de suplantación; PM Agent en materialización; lugar de los lineamientos preliminares; validación de la PoC.

**Pendiente:** dedicatoria, agradecimientos, anexos y fechas de portada y declaración.

---

## Sprint 20 — 3 oct → jueves 8 oct 2026

- Documentación de prueba: una biblioteca universitaria, con 10 documentos de 7 tipos y 4 trampas plantadas
- App publicada en https://prototipo.vickychappuis.dev: clasifica cada enunciado en cuatro veredictos y verifica las citas contra los documentos
- El modelo consulta solo los documentos que necesita, a partir de un índice
- Escucha en vivo: el dictado se corta en enunciados completos antes de evaluarse
- Evaluación: veredictos 15/15 en tres de cuatro corridas, extractor 6/6, con `gpt-5-mini`
- Decisión: la prueba en vivo contra el sistema queda afuera

---

## Sprint 21 — semana del 20 oct 2026

- Identidad visual propia de ficha de biblioteca
- Layout partido: la sesión a la izquierda y los documentos a la derecha
- Visor de documentos con la cita subrayada
- Tutorial de primera visita

---

## Sprint 22 — 26 oct → jueves 29 oct 2026

- Integración con videollamadas (`sprint 22/INTEGRACION_VIDEOLLAMADAS.md`): el pipeline solo necesita texto, así que integrarse es cambiar la fuente; seis vías comparadas
- Cuatro variantes del bot como interfaz dentro de la reunión (`sprint 22/mockups_bot_como_interfaz.html`)
- Relevamiento de frameworks de documentación (`sprint 22/FRAMEWORKS_DOCUMENTACION.md`)
- Call con Daniel (29 oct, `sprint 22/resumen_call.md`): validar contra la base de conocimiento sin imponer una forma de documentar, separar la solución conceptual de la PoC, y bot liviano con servidor propio

---

## Sprint 23 — 30 oct → jueves 5 nov 2026

- Viabilidad del bot en Zoom, Meet y Teams, y diagrama del conector (`sprint 23/CONECTOR_MEET.md`)
- Decisión: bot propio, solo para Google Meet
- Prototipo movido a un repo propio (https://github.com/vickychappuis/prototipo-tesis)
- Bot implementado (`bot/` en ese repo): entra al Meet, transcribe con Deepgram y usa los endpoints existentes
- Probado en reuniones reales: salieron los cuatro veredictos y el veredicto vuelve al chat
- Decisiones por voz, probadas en una reunión real: se guardan en una sesión del core, marcan la web y se confirman en el chat
- Panel del veredicto en la cámara del bot, legible al fijarlo en Meet
- Call con Daniel (5 nov, `sprint 23/resumen_call.md`): viabilidad técnica resuelta; primero documentar requisitos y diseño de la herramienta ideal, después profundizar la PoC y por último evaluar con reuniones simuladas y una encuesta breve

**Pendiente:** backend adaptable a la documentación del cliente. La subsección de requisitos del Overleaf pasa al sprint 24.

---

## Sprint 24 — 6 nov → jueves 19 nov 2026

- Foco acordado (call del 5/11): armar en el Overleaf la sección de requisitos funcionales y no funcionales de la herramienta ideal y la sección de diseño (arquitecturas del bot y backend); después volver a la PoC
- Borrador del capítulo de la PoC: requisitos (23 funcionales y 12 no funcionales, con su alcance) y diseño (arquitectura general, integración con la videollamada, core y base de conocimiento)
- Revisión de vocabulario y fuentes: registro universitario, términos en español y datos de plataformas contrastados con su documentación oficial
- Enviado a Daniel para revisión (`sprint 24/borrador_requisitos_diseno.pdf`, `sprint 24/requisitos_diseno.html`)
- Relevamiento de búsqueda agéntica (`sprint 24/BUSQUEDA_BIBLIOTECARIO.md`): 57 fuentes y siete propuestas; recomienda mantener el agente que navega y cita de los originales, sin RAG, grafos ni wiki como fuente
- Daniel lo aprobó (9/11) y pidió integrarlo al Overleaf: subido
- Siguiente: profundizar el prototipo o la búsqueda de documentos del agente; el alcance de la PoC se valida en la próxima call
- Revisión rápida de búsqueda para la reunión (`sprint 24/PROTOCOLO_BUSQUEDA.md`, `sprint 24/REVISION_BUSQUEDA.md`): 1.007 fuentes incluidas; candidatas a implementar y comparar: RAG híbrido e índice navegado por un agente (vectorless RAG), con una capa ordenada al cargar. Presentación: https://claude.ai/artifact/WNwqWcQxHSnr5WBgw2LtDU
- Call con Daniel (19 nov, `sprint 25/resumen_call.md`): se implementa una sola candidata de búsqueda, sin compararlas; la PoC suma un acta al final de la reunión; la validación se define en la próxima call

---

## Sprint 25 — 20 nov → jueves 26 nov 2026

- Foco acordado (call del 19/11): cerrar la PoC con una candidata de búsqueda implementada y el acta al final de la reunión
- Fuente posible de documentación real para la validación: memoria organizacional del Proyecto de Ingeniería de Software (Udelar)
- Trabajo relacionado: agente de reuniones de Anthropic (beta)
- Búsqueda elegida: RAG híbrido (vectores densos y BM25 con fusión RRF, Qdrant local), por la demora en vivo; el bibliotecario queda como fallback. Mismos aciertos en los 15 casos y el veredicto pasa de 10,8 s a unos 6 s (p50)
- Demora medida de punta a punta (sin Deepgram): unos 20 s, repartidos entre interpretar (~4 s), extraer (~4 s), veredicto (~6,7 s) y el texto corto del chat (~5 s)
- Memoria organizacional del PIS relevada (`sprint 25/MEMORIA_PIS.md`): pública de 1999 a 2017, con requisitos, alcance, glosario y actas con el cliente por iteración; sirve para armar casos de validación, anonimizada
- Trabajo relacionado: Claude Meetings (Anthropic, beta desde el 12/11) agregado a `sprint 11/startups_relacionadas.md`
- Acta al final de la reunión implementada: resumen, hallazgos con su decisión y transcripción marcada; entra sola a la base de conocimiento y el asistente la usa desde la reunión siguiente
- Avance del prototipo para mostrar a Daniel (`sprint 25/AVANCE_PROTOTIPO.md`): búsqueda híbrida, acta al final de la reunión y demora de punta a punta
- Prototipo: el proyecto y el cliente se describen en un archivo aparte, así los prompts no dependen del dominio de prueba
- Call con Daniel (26 nov, `sprint 26/resumen_call.md`): plan de validación aprobado (simulación de uso controlado con invitados y encuesta corta); el material del Proyecto de Ingeniería de Software se puede usar sin pedir permiso

---

## Sprint 26 — 27 nov → jueves 3 dic 2026

- Foco acordado (call del 26/11): presentación del prototipo para el jueves 3/12 y elegir uno o dos proyectos de la memoria organizacional como caso de validación
- Plan de validación con los ajustes de Daniel (`sprint 26/PLAN_VALIDACION.md`): reunión simulada de unos 15 minutos por persona, 6 a 10 participantes, cuatro casos y encuesta de aceptación (TAM)
- Proyectos candidatos de la memoria organizacional (`sprint 26/CANDIDATOS_MEMORIA.md`): 124 grupos de 2004 a 2017 contados por cantidad de documentos y 23 leídos en detalle, con dos rondas de revisión. Criterio: el registro más completo y diverso.
- Caso real elegido (3/12): obras y mantenimiento edilicio (2005, grupo 2). Todos sus documentos quedaron bajados fuera del repo; muestra de cada tipo de documento: https://claude.ai/artifact/9mzfF3MKzYRRygjTYsxnk5
- Caso real cargado en el prototipo (3/12, `sprint 26/CASO_REAL.md`): 43 documentos al 19/9/2005 salidos de 16 originales, guion de demo con frases de las reuniones posteriores. Medido en dos corridas de 15 enunciados: 15 y 14 veredictos esperados, mediana de 10 a 11 s (6 s con la biblioteca). En la rama `caso-obras` del prototipo
- Overleaf (3/12): feedback de Daniel del 24/11 sobre los capítulos 2 y 3. Sección 2.2 con el tipo de información de una especificación y las formas de documentar requisitos; secciones 2.4 y 2.5 fusionadas; sección 3.2 presentada con los lineamientos de una revisión multivocal (Garousi et al., 2019), las cinco subpreguntas como preguntas de la revisión y tabla de criterios. Revisado por 2 chequeadores
- Overleaf (3/12): tabla de requisitos de la PoC ajustada. RF22 pasa a Futuro y toma la documentación de donde el equipo la guarda (SharePoint, Google Drive o GitHub); se quitan los no funcionales de adaptabilidad, escala y acceso, y cumplimiento; quedan 23 funcionales y 9 no funcionales, renumerados, y el alcance en tres valores (PoC, Parcial, Futuro)
- Pasa al sprint 27: ver `sprint 27/resumen_call.md`
- Overleaf (27/11): requisitos y diseño de la PoC al día con el prototipo (búsqueda híbrida, acta de la sesión, alcances de RF7, RF12, RF16, RF20, RF23 y RNF10 reformulado), revisado por 5 chequeadores
- Prototipo: toda decisión se puede deshacer durante la sesión, también en el uso directo de la web
- Prototipo (3/12): el caso de obras quedó en `main` y la biblioteca salió de la interfaz, los prompts, las pruebas y la documentación del repo. Guion de demo de 9 pasos probado de punta a punta (`demo/GUION.md` del prototipo): decisión por voz y acta al cerrar funcionan; decisiones 18 de 18 y extractor 6 de 6 con frases del caso real
- Call con Daniel (3 dic, `sprint 27/resumen_call.md`): prototipo y guion aprobados; próximo paso, un nivel más de automatismo en el que el bot aplica solo las acciones sobre cada hallazgo; validación en una sesión grupal grabada de unos 15 minutos con 5 o 6 personas y encuesta breve; desarrollo y validación cerrados en diciembre, enero y febrero para el cierre, entrega en marzo

---

## Sprint 27 — 4 dic → lunes 14 dic 2026

- Foco acordado (call del 3/12): nivel 3 de automatismo del prototipo (para el 10/12) y armar la sesión de validación; el Overleaf queda postergado
- Prototipo (13/12), nivel 3 de automatismo: las acciones se aplican desde lo que se dice aunque no se nombre la tarjeta (toma la última mostrada o pregunta a cuál, y la respuesta aplica la decisión); 28 frases de decisión de prueba, 28 acertadas en la última corrida
- Prototipo (13/12): acciones mantener, cambiar, agregar como nuevo y dejar pendiente (esta última en todos los veredictos), cada cambio con el documento y la sección a tocar; al cierre se listan para que una persona los confirme, sin editar la documentación
- Prototipo (13/12): la tarjeta y el acta muestran el recorrido de cada decisión (qué se dijo, qué se revirtió, quién); el acta suma los pendientes para la próxima reunión
- Prototipo (13/12): aviso de inconsistencia con lo dicho antes en la misma reunión; 12 casos de prueba, 12 acertados
- Prototipo (13/12): el documento se abre en la cita subrayada (antes no se desplazaba si la cita empezaba en un renglón de lista)
- Prototipo (13/12): OpenAI dio de baja el modelo que usaba; con `gpt-5.4-mini`, 14 y 15 de 15 veredictos esperados y mediana de 2,8 s (antes 10 a 11 s); el guion de 9 pasos pasa entero, 6 a 7 s por frase
- Prototipo (14/12): los veredictos se muestran como Conflicto, Conforme y No contemplado, en lugar de choca y coincide
- Estados de las tarjetas documentados (`sprint 27/ESTADOS_TARJETAS.md`): veredictos, acciones de cada uno, transiciones y roles de cada paso
- Prototipo (14/12): al cerrar, cada cambio decidido se muestra como un diff para confirmar: en rojo los renglones que salen, literales del documento, y en verde el texto que propone el asistente, en todos los documentos donde está escrito; no edita la documentación. 13 casos de prueba; en 8 corridas, 13 de 13 en cinco y 11 o 12 en tres
- Prototipo (14/12): el guion de la demo de lo nuevo pasa entero por el camino del bot (6 tarjetas, decisiones por voz, cierre con acta y cambios a confirmar); banco de decisiones ampliado a 34 frases
- Call con Daniel (14 dic, `sprint 28/resumen_call.md`): alcance del bot acordado: identifica lo que debería cambiarse y en qué documento, y nunca edita la documentación; el acta alcanza. No se amplía más el prototipo. Validación con compañeros de facultad si se consigue antes de Navidad; si no, fines de enero o principios de febrero
- Pasa al sprint 28: ver `sprint 28/resumen_call.md`

---

## Sprint 28 — 15 dic → jueves 17 dic 2026

- Foco acordado (call del 14/12): preparar la validación para el jueves 17/12: videos del prototipo por la web y por Meet, hoja de contexto para el participante y candidatos
- Decisión (15/12): al cierre de la sesión queda solo el acta; la pantalla de cambios propuestos (diff) sale del prototipo
- Prototipo (15/12): el acta queda como el accionable de la reunión: acuerdos agrupados por cómo terminó cada planteo, y por cada cambio o pedido nuevo el documento, la sección y los renglones donde está hoy la información; pendientes y descartado aparte
- Validación (16/12): la sesión se prepara para 3 participantes (Daniel habló de 5 o 6); se consulta en la call del 17/12
- Validación (16/12): material de la sesión en el prototipo (`demo/`): hoja de contexto para el participante, guion de los tres roles (cliente, analista y desarrollo) con un tramo libre, y guion del moderador; el guion pasó entero dos veces con tres hablantes
- Validación (16/12): la sesión pasa a dos participantes, cliente y jefe de proyecto, para que la reunión fluya mejor
- Prototipo (16/12): la respuesta a una pregunta del asistente vuelve a evaluar su tarjeta, y la reunión se cierra con un botón en la web

---
- Hoja de contexto (17/12): tutorial del prototipo para los participantes (`sprint 28/tutorial_prototipo.pdf`), enviado a Daniel
- Call con Daniel (17 dic, `sprint 29/resumen_call.md`): tres validaciones: testing unitario de cada funcionalidad, sesiones con usuarios con un guion igual para todos y un tramo libre al final, y sensibilidad ante situaciones caóticas. Sesión de prueba con Daniel el lunes 21/12
- Pasa al sprint 29: ver `sprint 29/resumen_call.md`

---

## Sprint 29 — 18 dic → lunes 21 dic 2026

- Foco acordado (call del 17/12): plan de pruebas, guion sencillo de la sesión con usuarios, videos y contactar participantes
- Decisión (20/12): no se graban videos del prototipo; quedan grabadas las sesiones de validación
- Guion de la sesión (20/12): seis pedidos simples con frase fija (vías, prioridades, avisos), tramo libre y encuesta; cada frase probada sola, falta la reunión entera (`sprint 29/guion/`: GUION_SESION.md y la hoja para participantes en pdf)
- Prototipo (20/12): una reunión de Meet se sigue por link: al entrar, el bot postea en el chat el link de la sesión en producción; quien lo tiene ve las tarjetas en vivo y, al cierre, el acta para descargar, sin clave y en solo lectura
- Prototipo (20/12): el bot oye desde que entra a la reunión (en dos entradas reales, el audio llegó al segundo 1) y cierra solo si queda sin nadie un minuto
- Prototipo (20/12): el acta de una sesión de validación no entra a la documentación, así todas las parejas parten de la misma
- Prototipo (20/12): primera prueba completa del bot en un Meet real con la versión actual: veredictos en el chat y en la cámara, decisión por voz y cierre con el link al acta
- Validación (20/12): paso a paso de la moderadora para una sesión por Meet (`demo/GUION_MODERADOR.md` del prototipo)
- Prototipo (21/12): las tarjetas quedan con lo mínimo para decidir (sello, frase, con qué choca y documentos citados); una tarjeta conforme no pide respuesta, y quien abre el link de la reunión decide con los botones de la tarjeta
- Prototipo (21/12): cada tarjeta ofrece respuestas distintas entre sí (en un conflicto, mantener lo escrito o cambiar por lo pedido; descartar queda para lo no contemplado), y el tutorial de los participantes está al día (`sprint 28/tutorial_prototipo.pdf`, con su fuente `.html` al lado)
- Pendiente (21/12): el plan de pruebas pasa al sprint 30
- Validación (21/12): primera sesión de prueba por Meet con personas, 10 minutos, 13 tarjetas y acta al cierre; el sello salió bien cada vez que el pedido se dijo entero, y las 5 decisiones se tomaron con botones porque la decisión por voz falló por el entorno (`sprint 29/ANALISIS_SESION_2112.md`)
- Call con Daniel (21 dic, `sprint 30/resumen_call.md`): no se cambia el modo de uso del bot, se retoca lo mínimo y los errores de cada sesión se registran como trabajo futuro; al menos 10 participantes
- Pasa al sprint 30: ver `sprint 30/resumen_call.md`

---

## Sprint 30 — 22 dic → sin call fija (Daniel de licencia del 30/12 al 17/1)

- Foco acordado (call del 21/12): mejoras mínimas al prototipo, guion ajustado, documento único para el participante, formulario de la encuesta, plan de pruebas y contactar participantes
- Guion ajustado con la devolución de la sesión del 21/12: el participante es el Cliente, quien modera conduce y cierra cada pedido por número; simulado sin audio
- Lista de fallas de la sesión y mejoras mínimas, en el repo del prototipo
