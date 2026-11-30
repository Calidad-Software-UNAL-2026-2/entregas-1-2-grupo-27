# Rúbrica de Evaluación Entrega 1 — Calidad de Software

> Transcripción a Markdown de `RubricaEntrega1.pdf` (9 páginas). El contenido es fiel al
> original; solo se ajustó el formato.

## 0. Filosofía de evaluación

Este entregable se evalúa con dos componentes independientes:

| Componente | Qué mide | Naturaleza | Peso |
|---|---|---|---|
| A. Completitud (checklist ponderado) | Si los artefactos y secciones exigidos existen y cumplen lo mínimo normativo | Objetiva, verificable, poco discutible | 40 % |
| B. Calidad situada en el dominio (matriz de niveles) | Qué tan bien resuelve el problema de ese dominio específico (IoT, web, infraestructura, etc.) | Holística, requiere juicio experto, pero acotada por descriptores de nivel | 60 % |

## 1. Entrega 1 — PMP inicial + Contrato

### 1.1 Objetivo

Que el estudiante traduzca un modelo verbal en un plan de gestión de proyecto estructurado y
defendible, aplicando por primera vez de forma integrada los procesos de gestión y la normativa
vista en clase.

### 1.2 Pasos de trabajo

> **Nota sobre el marco de trabajo:** este flujo se formaliza sobre la estructura de procesos de la
> ISO/IEC/IEEE 12207:2017 y la implementación de prácticas del CMMI, de manera que cada paso quede
> asociado explícitamente al proceso del ciclo de vida que cubre, mediante un ejercicio de
> tailoring y la definición de cómo se implementará a partir de prácticas estandarizadas.

#### Paso 1 — Extensión del modelo verbal

Leer y clarificar el modelo verbal. Identificar ambigüedades y, cuando el dominio no sea claro,
extenderlo por cuenta propia: dado que el modelo verbal es intencionalmente incompleto, se espera que
el equipo deduzca funcionalidades o riesgos adicionales no planteados explícitamente.

1. Redactar, en lenguaje natural y con el mismo nivel de formalidad que el modelo verbal (sin
   necesidad de un formato riguroso), como mínimo **una (1) funcionalidad adicional** no contemplada
   explícitamente en el enunciado, junto con **un (1) requisito de calidad** asociado a esa
   funcionalidad.
2. Señalar esta extensión explícitamente como una **decisión del equipo** — no como parte del
   enunciado original —, de modo que sea identificable durante la sustentación.

**Entregable:** párrafo(s) en lenguaje natural con la funcionalidad y el requisito de calidad añadidos.

#### Paso 2 — Recopilación de requerimientos

Siguiendo la estructura de necesidades y requisitos del **BABOK v3**:

1. **Actores:** identificar los actores/roles mencionados o inferibles del modelo verbal y de la
   extensión del Paso 1.
2. **Necesidades del negocio:** el porqué de alto nivel del proyecto (qué problema de negocio resuelve).
3. **Necesidades de los interesados:** derivadas de (1) y (2) — qué necesita cada actor para que se
   cumpla la necesidad de negocio.
4. **Requisitos de solución**, desglosados a partir de (3):
   - **Funcionales**, agrupados por módulo/funcionalidad del sistema. Se exige una cantidad cercana a
     (deseablemente superior a) **30**, o los que el dominio razonablemente permita, sustentando por
     qué son menos.
   - **No funcionales:** sin mínimo fijo — dependen de lo que razonablemente permita inferir el
     modelo verbal y la extensión del Paso 1.
5. **Requisitos de interfaz:** interacciones con otros sistemas o servicios mencionados o inferidos
   (APIs, pasarelas de pago, servicios de notificación, etc.). Sin mínimo fijo.

**Entregable:** documento de especificación de requisitos organizado en las categorías anteriores
(negocio, interesados, solución funcional/no funcional, interfaz).

#### Paso 3 — Mapa de procesos y ciclo de vida (se recomienda desarrollarlo en paralelo con el Paso 4)

1. De los procesos de ciclo de vida de la ISO/IEC/IEEE 12207:2017, seleccionar los pertinentes al
   alcance del proyecto y justificar brevemente cuáles se incluyen y por qué (tailoring).
2. Para cada proceso seleccionado, desglosarlo en **Entradas, Actividades, Salidas y Recursos**,
   siguiendo la guía de la norma (no es necesario citar textualmente cada cláusula).
3. Elaborar un **diagrama** del mapa de procesos resultante (gráfico, no solo texto).

**Entregable:** mapa de procesos (gráfico) + descripción de Entradas/Actividades/Salidas/Recursos y
justificación de elección por cada proceso seleccionado.

> La definición formal del modelo de ciclo de vida (orden y relación entre los procesos
> seleccionados) y su diagrama no se documentan en este paso: se traslada al Paso 4, donde se
> consolida junto con el alcance y el EDT.

#### Paso 4 — Declaración de alcance, EDT y modelo de ciclo de vida (en paralelo con el Paso 3)

1. Redactar brevemente (no requiere un formato extenso) **objetivos, restricciones** (pueden ser por
   ejemplo de gestión o tecnológicas) y **qué entra y qué no entra** en el alcance del proyecto. Los
   criterios de aceptación y las exclusiones quedan cubiertos implícitamente por los requisitos no
   funcionales y necesidades de negocio, y por lo declarado fuera de alcance respectivamente.
2. Elaborar la **Estructura de Desglose del Trabajo (EDT/WBS)** con base en los entregables definidos y
   el ciclo de vida que se seleccionará en el punto siguiente, incluyendo el diagrama correspondiente.
3. Definir formalmente el **modelo de ciclo de vida** del proyecto (p. ej. cascada, paralelo,
   iterativo, incremental, etc.) a partir del mapa de procesos del Paso 3, explicando y justificando en
   detalle el orden y la relación entre los procesos seleccionados; además, es necesario crear su
   representación gráfica.

**Entregable:** declaración de alcance + EDT/WBS (con diagrama) + definición justificada y diagrama del
modelo de ciclo de vida del proyecto.

#### Paso 5 — Gestión de riesgos

1. Realizar el ejercicio de **tailoring** correspondiente a la gestión de riesgos: seleccionar y
   justificar el(los) proceso(s) de la ISO/IEC/IEEE 12207:2017 pertinentes, así como las áreas de
   proceso, prácticas y objetivos del CMMI que los complementan, **citando textualmente** las cláusulas
   seleccionadas de ambas normas — con el mismo nivel de rigor exigido en el Paso 7. A partir de este
   análisis, redactar una breve introducción de cómo el equipo abordará la gestión de riesgos.
2. Identificar los riesgos relevantes al dominio y al alcance ya definidos.
3. Por cada riesgo, documentar: **causa, efecto, responsable, análisis cualitativo (probabilidad ×
   impacto), estrategia de respuesta (evitar/transferir/mitigar/aceptar)** y un **plan de acción** (de
   contingencia o alternativo).
4. Consolidar todo en un **Registro de Riesgos (Risk Register)** que establezca la línea base de
   riesgos del proyecto.

> **Nota:** no se exige análisis cuantitativo (simulación Monte Carlo, árboles de decisión) — el
> análisis cualitativo es suficiente para esta entrega.

**Entregable:** Registro de Riesgos con los campos anteriores.

#### Paso 6 — Estimación de esfuerzos, cronograma y presupuesto

1. Realizar el ejercicio de **tailoring** correspondiente a la estimación de esfuerzos, el cronograma
   y el presupuesto: seleccionar y justificar el(los) proceso(s) de la ISO/IEC/IEEE 12207:2017
   pertinentes, así como las áreas de proceso, prácticas y objetivos del CMMI que los complementan,
   **citando textualmente** las cláusulas seleccionadas de ambas normas — con el mismo nivel de rigor
   exigido en el Paso 7. A partir de este análisis, redactar una breve introducción de cómo el equipo
   abordará la estimación de esfuerzos, el cronograma y el presupuesto.
2. Realizar la estimación de esfuerzos aplicando dos técnicas: **Análisis de Puntos de Función (FPA)** y
   **Planning Poker**.
3. Construir el cronograma: agrupar los elementos del EDT (Paso 4) en hitos/entregables, dando lugar a
   las actividades asociadas a cada hito. Con las actividades y sus estimaciones de esfuerzo, aplicar
   **PERT** (estimación optimista, más probable y pesimista, en días) para cada actividad, realizar un
   **análisis de ruta crítica**, organizar el resultado en **semanas** y construir un **diagrama de Gantt**.
4. Definir el presupuesto: establecer **reservas de contingencia y de gestión**, e integrar lo anterior
   en una tabla o gráfico de **curva S**.

**Entregable:** estimación de esfuerzos (FPA + Planning Poker) + cronograma (PERT + ruta crítica +
Gantt) + presupuesto con reservas y curva S.

#### Paso 7 — Aplicación normativa

1. Identificar qué procesos del ciclo de vida del proyecto están involucrados en la gestión de:
   (1) requisitos de calidad (no funcionales), (2) riesgos y (3) la ruta crítica del cronograma. De
   estos, seleccionar — siguiendo el **principio de Pareto** y como mínimo **tres (3)** — los procesos
   que podrían representar la causa raíz de un posible fallo o defecto de calidad, cronograma o riesgo.
2. Para cada proceso seleccionado, caracterizar sus actividades y tareas (tailoring) siguiendo la
   norma ISO/IEC/IEEE 12207:2017. **Es obligatorio citar textualmente cada cláusula seleccionada.**
3. A partir de los procesos seleccionados en el ítem anterior, identificar las áreas de proceso y
   procesos del CMMI que los incluyen o representan. De estos, extraer las actividades específicas y
   genéricas a realizar, así como los objetivos específicos y genéricos pertinentes al alcance del
   proyecto, justificando brevemente cuáles se incluyen y por qué (tailoring). **Es obligatorio citar
   textualmente cada cláusula seleccionada.**
4. Con toda la información recopilada, explicar de forma **narrativa** (en párrafo(s)) cómo se llevarán
   a cabo los procesos previamente detallados en el proyecto. Debe incluirse explícitamente cada
   elemento de su definición y las prácticas seleccionadas.

**Entregable:** selección justificada de procesos críticos + caracterización con citas textuales
(12207 y CMMI) + narrativa de implementación.

> **Nota:** junto con los ejercicios de tailoring de los Pasos 5 y 6, cada uno de los **5 integrantes**
> del equipo debe liderar y poder defender mínimamente un ejercicio completo de tailoring.

#### Paso 8 — Consolidación: PMP y contrato

1. Realizar una **revisión cruzada** entre integrantes antes de entregar (ningún artefacto debe ser
   propiedad de una sola persona).
2. Estructurar todo lo producido en los Pasos 1 a 7 dentro de un **PMP** que siga la estructura de la
   **ISO 16326:2009**.
3. Redactar el **contrato**, siguiendo la forma y estructura explicada en clase.

**Entregable final de la Entrega 1:** PMP consolidado + Contrato.

### 1.3 Componente A — Checklist de completitud (40 %)

> **Nota sobre los pesos:** la siguiente distribución es una propuesta a validar con el docente. La
> única restricción es que la suma de pesos sea 100 %.

| # | Elemento exigido (paso correspondiente) | Peso |
|---|---|---|
| 1 | Extensión del modelo verbal (Paso 1) | 3 % |
| 2 | Especificación de requisitos (Paso 2) | 12 % |
| 3 | Mapa de procesos y ciclo de vida (Paso 3) | 8 % |
| 4 | Declaración de alcance y EDT (Paso 4) | 8 % |
| 5 | Registro de riesgos (Paso 5) | 12 % |
| 6 | Estimación de esfuerzos, cronograma y presupuesto (Paso 6) | 15 % |
| 7 | Aplicación normativa — tailoring ISO/IEC/IEEE 12207 y CMMI (Paso 7) | 12 % |
| 8 | PMP (Paso 8) | 15 % |
| 9 | Contrato (Paso 8) | 15 % |

**Calificación por elemento:** 100 % si está completo y correcto (sigue los pasos especificados); entre
1 % y 99 % si está presente pero incompleto o con errores (valor exacto a criterio del calificador,
según la gravedad); 0 % si está ausente o es conceptualmente incorrecto.

### 1.4 Componente B — Matriz de niveles de desempeño (60 %)

> **Contexto para leer esta matriz:** el escenario que enmarca la Entrega 1 es que el equipo es una
> **consultora de software respondiendo a una licitación** (el modelo verbal funciona como un RFP) y se
> ha ganado una entrevista — la sustentación — para profundizar su propuesta y ser seleccionada. Los
> descriptores de "Sobresaliente" y "Excelente" están calibrados sobre ese nivel de exigencia.

| Criterio de calidad | Insuficiente | Básico | Sobresaliente | Excelente |
|---|---|---|---|---|
| **Coherencia** | El contenido es genérico, podría aplicar a cualquier proyecto | Menciona el dominio pero no lo usa para tomar decisiones | Las decisiones (riesgos, cronograma, calidad) están claramente justificadas por las características del dominio (IoT, web, infraestructura, etc.) | Además, anticipa riesgos o requisitos no obvios, propios de conocer/estudiar bien el dominio |
| **Consistencia** | Los artefactos son independientes entre sí, sin conexión visible; la información se contradice de una sección a otra | Hay consistencia parcial: algunas secciones coinciden, otras no | La información se comparte de forma consistente entre secciones; no se exige integración compleja, solo ausencia de contradicciones | Además, el equipo usa esa consistencia para reforzar su propuesta en la sustentación, como lo haría un proponente defendiendo una oferta real ante un comité de selección |
| **Rigor normativo** | Se ignora o se aplica incorrectamente la estructura | Se sigue la estructura de forma mecánica/superficial | Se aplica correctamente y se entiende el propósito de cada sección | Se identifican y comentan limitaciones o adaptaciones razonadas de la norma al contexto académico |
| **Aprendizaje en clase** | No sigue la estructura de contrato vista en clase, o tiene cláusulas incoherentes con el resto del PMP | Sigue la estructura vista en clase de forma correcta pero mínima, sin adaptar cláusulas a los riesgos o al dominio del proyecto | Sigue la estructura vista en clase y adapta las cláusulas relevantes (alcance, penalizaciones, entregables) a los riesgos y al dominio identificados | Anticipa escenarios de incumplimiento o cambio de alcance, como en un contrato real de licitación |
| **Evidencias en repositorio** | No hay evidencia de haber seguido el flujo sugerido en §1.2 (commits en wikis, issues, vistas en projects); el reparto parece haberse coordinado por fuera de la herramienta | Hay evidencia parcial de uso de la herramienta, pero es incompleta o no tiene una relación clara con los pasos para la construcción del PMP y el contrato | El historial del repositorio permite reconstruir el proceso: qué se hizo, quién y en qué orden, siguiendo razonablemente el flujo de §1.2 | Además, extienden la estructura mínima planteada para la documentación de la entrega y/o hay evidencia de revisión real (comentarios en issues o commits de verificación en las wikis) antes de consolidar el PMP final y el contrato |

### 1.5 Sustentación de Entrega 1

- El escenario de la sustentación se plantea como la **entrevista de la licitación**: el equipo viene a
  defender por qué debería ser seleccionado para ejecutar el proyecto. Sobre esa base se hacen
  preguntas situadas en el dominio, además de preguntas académicas/teóricas sobre el proyecto.
- **Cualquier integrante debe poder explicar cualquier sección del PMP**, no solo la que escribió —
  esto se verifica con preguntas cruzadas.
- Se evalúa: defensa argumentada de decisiones, manejo de preguntas imprevistas, claridad de
  comunicación.

### 1.6 Guía técnica de implementación en GitHub por paso

Esta sección indica, para cada paso de §1.2, dónde se documenta cada artefacto dentro de GitHub y con
qué mecanismo (wiki, issues, GitHub Project o GitHub Actions). Es el mapa que permite ubicar
rápidamente cada punto de la rúbrica en su implementación práctica.

**Cómo está organizado el entorno de trabajo.** Cada equipo recibe un repositorio público propio,
creado a partir de un repositorio plantilla, que ya trae configurados la wiki con su estructura de
páginas, los formularios de issues, la taxonomía de labels y los workflows de GitHub Actions. Cada
artefacto vive en uno de cuatro lugares:

- **La wiki** guarda la documentación narrativa y estática: textos, tablas resumen, diagramas y
  adjuntos. Es un repositorio git propio (`https://github.com/<org>/<repo>.wiki.git`), de modo que su
  historial permite verificar quién escribió qué y cuándo, ya sea desde la pestaña de historial de cada
  página o clonándola y usando `git log -p` o `git blame`.
- **Los Issues** guardan los registros vivos y estructurados: módulos, requisitos, riesgos y
  actividades del cronograma. Cada tipo de issue se crea con su formulario y su label.
- **El GitHub Project** del equipo ofrece las vistas sobre esos issues: Registro de Requisitos,
  Registro de Riesgos y Roadmap.
- **GitHub Actions** genera el documento del mapa de procesos (Paso 3).

#### Paso 1 — Extensión del modelo verbal

Se documenta en la wiki, en una única página (`01-Extension-Modelo-Verbal`). Es texto libre en
Markdown. El equipo debe señalar explícitamente, dentro del mismo texto, qué parte corresponde a su
extensión y no al enunciado original, de modo que sea identificable durante la sustentación.

#### Paso 2 — Recopilación de requerimientos

La página `02a-Tailoring-Normativo-Requisitos` de la wiki es **material de referencia, no un
entregable** del equipo: es un ejercicio de tailoring ya resuelto, con un caso ilustrativo, que muestra
cómo se espera aplicar y adaptar la ISO/IEC/IEEE 12207:2017 y el CMMI al proceso de requisitos. Sirve de
modelo para los ejercicios de tailoring propios de los Pasos 5, 6 y 7.

Los ítems 1, 2, 3 y 5 (actores, necesidades de negocio, necesidades de los interesados y requisitos de
interfaz) se documentan estructuralmente en la wiki, dedicando una página por subsección:
`02b-Actores`, `02c-Necesidades-Negocio`, `02d-Necesidades-Interesados` y `02e-Requisitos-Interfaz`.

El ítem 4 (requisitos de solución) se gestiona íntegramente a través de **Issues** en GitHub,
estructurados jerárquicamente mediante la relación Padre-Hijo (sub-issues: Módulo → Requisitos). Un
issue solo puede tener un padre.

- **Módulos (issues padre):** cada módulo del sistema se define con un issue creado con el formulario
  *Módulo del sistema*, con el prefijo `[MOD-XX]` y el label `tipo:modulo`. Describe el alcance general
  del módulo; el progreso de sus requisitos lo muestra GitHub automáticamente a partir de sus
  sub-issues. Para los requisitos globales del sistema se utiliza un módulo padre denominado
  `[MOD-00] Transversal`, que ya viene creado en el repositorio de cada equipo.
- **Requisitos funcionales (RF):** se crean con el formulario *Requisito funcional* (prefijo `[RF-XX]` y
  label `tipo:funcional`) y se asocian como sub-issues de su respectivo módulo. Se redactan bajo la
  estructura estándar de **historia de usuario** ("Como `<rol>`, quiero `<funcionalidad>`, para
  `<beneficio>`"), seguida de una lista de **criterios de aceptación** en lenguaje natural. Esta
  estructura, alineada con el marco BABOK v3, sirve como base para la estimación por puntos de función
  y Planning Poker del Paso 6.
- **Requisitos no funcionales (RNF):** se crean con el formulario *Requisito no funcional* (prefijo
  `[RNF-XX]` y label `tipo:no-funcional`) y se asocian como sub-issues del módulo correspondiente o del
  módulo transversal si afectan a todo el sistema. Su estructura es más acotada: declaran la
  **característica de calidad** abordada, el **enunciado** del requisito y la **métrica con su umbral**
  de aceptación.
- Un requisito que atraviesa varios módulos se asocia a su módulo principal y menciona los demás en su
  descripción, dado que un issue no puede tener más de un padre.
- Para asociar un requisito a su módulo, se abre el issue del módulo y, en su sección de sub-issues, se
  usa la opción de agregar un issue existente.

Para gestionar el volumen esperado (30 o más requisitos), el Project del equipo cuenta con una vista
específica llamada **"Registro de Requisitos"**. Es una tabla configurada con la opción *Group by:
Parent issue* y el filtro `label:"tipo:funcional","tipo:no-funcional"` (la coma equivale a "o", y las
comillas son necesarias porque los nombres de los labels contienen dos puntos). Así se visualizan todos
los requisitos funcionales y no funcionales agrupados bajo su módulo correspondiente; un requisito que
aparece en el grupo de elementos sin issue padre aún no ha sido asociado a ningún módulo.

#### Paso 3 — Mapa de procesos y ciclo de vida

La caracterización de los procesos estratégicos, clave o misionales y de apoyo (su desglose en
Entradas, Actividades, Salidas y Recursos) se documenta en la wiki, en una única página:
`03a-Mapa-Procesos-Caracterizacion`.

Además, el repositorio trae dos workflows de GitHub Actions independientes: uno para modelos de ciclo
de vida con procesos en paralelo (`mapa-procesos-paralelo.yml`) y otro para cualquier modelo de flujo
único (`mapa-procesos-flujo-unico.yml`: secuencial, iterativo, incremental, cascada simple, etc.). Cada
equipo usa únicamente el que corresponda a su modelo; cuál es el modelo elegido y por qué se documenta
formalmente en el Paso 4, no aquí. Ambos workflows se disparan solo manualmente (`workflow_dispatch`):
tras modificar el archivo `.yml`, el equipo debe ejecutar el workflow desde la pestaña Actions.

**Workflow de flujo único.**

1. Un primer job, que representa el proceso inicial, crea el archivo `docs/mapa-procesos.md` con el
   encabezado del documento, añade la definición de su proceso y sube el archivo como artifact
   (`actions/upload-artifact`).
2. Un job por cada proceso clave o misional seleccionado, encadenado al anterior mediante `needs:`,
   descarga el artifact más reciente (`actions/download-artifact`), le agrega el bloque de su proceso y
   vuelve a subirlo para el siguiente job. En estos bloques se documentan de nuevo las Entradas,
   Actividades, Salidas y Recursos (también deben estar en la wiki).
3. El job final añade la definición del proceso que representa, toma el artifact consolidado y le hace
   commit y push al repositorio. Al terminar, el equipo revisa que el flujo del workflow represente el
   modelo seleccionado para su dominio.

Cada proceso se agrega siempre con el mismo bloque de texto, que basta copiar y completar, conservando
la línea en blanco final que separa un proceso del siguiente al concatenarlos.

**Workflow paralelo.** Para evitar que dos ramas escriban a la vez sobre un mismo archivo (condición de
carrera), cada rama escribe en su propio archivo (por ejemplo `docs/mapa-procesos-rama-a.md` y
`docs/mapa-procesos-rama-b.md`), con la misma lógica de artifact y `needs:`. El job final depende de
las últimas tareas de ambas ramas (`needs: [rama_a_ultimo_proceso, rama_b_ultimo_proceso]`), descarga
ambos artifacts, los consolida en un único documento, añade la definición de su proceso y recién
entonces hace commit y push.

La documentación del Paso 3 queda así: el detalle en `03a-Mapa-Procesos-Caracterizacion` y en el
documento `docs/mapa-procesos.md` generado por el workflow, y el diagrama del mapa de procesos (que
muestra los procesos estratégicos, de apoyo y clave y su relación), elaborado con una herramienta libre
e incrustado en la página de la wiki arrastrándolo al editor. La definición formal del modelo de ciclo
de vida no va aquí: se documenta en el Paso 4.

#### Paso 4 — Declaración de alcance, EDT y modelo de ciclo de vida

La página `04a-Tailoring-Normativo-Planificacion-Proyecto` de la wiki es, igual que `02a`, material de
referencia y no un entregable del equipo: un ejercicio de tailoring resuelto para el proceso de
planificación del proyecto. La declaración de alcance (objetivos, restricciones, qué entra y qué no
entra, el EDT — incrustar la imagen resultante en la página arrastrándola al editor de la wiki — y los
entregables) va en `04b-Declaracion-Alcance`. La definición, explicación y justificación formal del
modelo de ciclo de vida va en `04c-Modelo-Ciclo-Vida`.

#### Paso 5 — Gestión de riesgos

La introducción y el tailoring (ítem 1) se documentan en la wiki, en `05a-Intro-Gestion-Riesgos`.

El registro de riesgos (ítems 2 a 4) se documenta como **Issues**, uno por riesgo, con el formulario
*Riesgo* y el label `riesgo`. Cada riesgo lleva un código en el título, con el prefijo `[RSG-XX]`
(`[RSG-01]`, `[RSG-02]`, …) y el campo **Assignee** del issue funciona como el responsable del riesgo.

El Project del equipo incluye la vista **"Registro de Riesgos"** (Risk Register), filtrada por el label
riesgo (`label:riesgo`), donde queda listado el conjunto completo de riesgos.

#### Paso 6 — Estimación de esfuerzos, cronograma y presupuesto

La introducción y el tailoring (ítem 1) se documentan en la wiki, en `06a-Intro-Estimacion`.

La estimación de esfuerzos (FPA y Planning Poker) se desarrolla en una **hoja de cálculo externa**
(Excel, Google Sheets o similar). Se adjunta a la página `06a-Intro-Estimacion` arrastrando el archivo
al editor, igual que con la imagen del EDT. En la misma página se agrega una tabla resumen en Markdown
con los resultados finales de ambas técnicas.

El cronograma se gestiona con GitHub Projects:

- Cada **hito** del EDT es un **Milestone** del repositorio.
- Cada **actividad** es un Issue creado con el formulario *Actividad de cronograma* (prefijo `[ACT-XX]`
  y label `actividad`), asociado al Milestone del hito al que pertenece y agregado al Project. El cuerpo
  del formulario contiene los datos PERT (estimación optimista, más probable y pesimista, en días;
  tiempo esperado y desviación estándar), los datos de ruta crítica (inicio y fin más temprano, inicio y
  fin más tardío, holgura), las actividades predecesoras y la semana de inicio y de fin. Estos valores
  se calculan en una hoja de cálculo o a mano y se transcriben al issue.
- Las actividades de la ruta crítica se resaltan con el label `ruta-critica`.
- Sobre el Project se crea la vista **"Roadmap"**, que dibuja cada actividad como una barra en una
  línea de tiempo agrupada por Milestone y funciona como diagrama de Gantt. Para posicionar las barras
  se utilizan los campos de issue **Start date** y **Target date** (definidos a nivel de la
  organización), que el equipo rellena en cada actividad desde el panel lateral del issue. Estos campos
  solo funcionan en Projects privados, por lo que el Project de cada equipo es privado: lo ven sus
  integrantes y los docentes. La vista Roadmap no ofrece escala semanal, por lo que la organización del
  resultado en semanas se registra en el campo de semanas del issue y en la hoja de cálculo.

Crear un Milestone y asociarlo a un issue son pasos de la guía de implementación.

El presupuesto y la curva S **no** se gestionan en Projects, porque GitHub no permite campos
acumulados o calculados. Se documentan íntegramente en la wiki, en `06b-Presupuesto-Curva-S`: reservas
de contingencia y de gestión, y la tabla o gráfico de curva S.

#### Paso 7 — Aplicación normativa

Se documenta íntegramente en la wiki. En `07a-Aplicacion-Normativa` se hace la selección justificada de
los procesos críticos. La página `07b-Molde-Caracterizacion-Proceso` es el molde de la caracterización
(citas textuales de la ISO/IEC/IEEE 12207:2017 y del CMMI, y narrativa de implementación) y se deja
intacta como referencia. Por cada proceso seleccionado (mínimo tres) se crea una página nueva a partir
del molde, con el nombre `07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, `07e-Proceso-<Nombre>`, y así
sucesivamente. Luego se modifica el menú lateral (`_Sidebar.md`) para consolidar su creación.

#### Paso 8 — Consolidación: PMP y contrato

El PMP y el contrato se documentan en la wiki, en páginas finales (`08a-PMP` y `08b-Contrato`) que
sintetizan el contenido de las páginas anteriores y enlazan al detalle solo como referencia. **El PMP no
puede ser una lista de enlaces:** debe cubrir cada sección de la ISO/IEC/IEEE 16326:2009 y declarar
explícitamente las brechas.

Todo el trabajo de los pasos anteriores, incluidos los ejercicios de tailoring, debe poder
reconstruirse a partir del historial del repositorio y de la wiki, como lo evalúa el criterio de
adherencia al flujo de trabajo de §1.4.
