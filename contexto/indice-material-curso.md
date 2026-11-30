# Índice del material del curso (clases y rúbricas)

> Cada original (PDF, DOCX, IPYNB) tiene al lado su versión en Markdown con el mismo nombre y
> extensión `.md`. Las versiones Markdown se generaron automáticamente (`pdftotext`, `pandoc` y un
> conversor de notebooks): el texto es el original, pero **las figuras y diagramas no se conservan**, y
> en algunas diapositivas las tablas quedan con una celda por línea. Si algo no se entiende, abrir el PDF.
>
> Profesor de todas las clases: Albeiro Espinosa Bedoya (Facultad de Minas, sede Medellín).
> Creado: 2026-11-29.

## 1. Rúbricas

| Archivo | Contenido | Ideas clave |
|---|---|---|
| [Rubricas/RubricaEntrega1.md](Rubricas/RubricaEntrega1.md) | Entrega 1: PMP inicial + Contrato (Pasos 1–8), checklist, matriz de niveles, sustentación y guía de GitHub | A 40 % + B 60 %. Pesos A: requisitos 12, riesgos 12, estimación 15, aplicación normativa 12, PMP 15, contrato 15. ~30 RF o justificar. Citas textuales obligatorias en los Pasos 5, 6 y 7. Escenario: licitación (el modelo verbal es un RFP) |
| [Rubricas/RubricaEntrega2.md](Rubricas/RubricaEntrega2.md) | Entrega 2: plan de calidad + actualización del PMP (Pasos 1–6) | **Nota = 0,4 × (0,4·A + 0,6·B) + 0,6 × Sustentación**. Pesos A: producto 25, en uso 10, KPI 20, PDCA 25, prácticas 8, PMP 12. Más medidas no suben la nota. Se usa ISO/IEC 25010:**2011**. Sustentación: revisión de calidad con el cliente, máximo **12 diapositivas**, reservar fecha |

## 2. Clases, por paso de las entregas

### Entrega 1

| Paso | Material que aplica |
|---|---|
| 1–2 Modelo verbal y requisitos | Sesión 02 (procesos), Sesión 06 (recopilación de requerimientos dentro del plan del proyecto); BABOK está en la wiki `02a` |
| 3 Mapa de procesos | **Sesión 03** (mapa de procesos, ISO 12207, áreas CMMI, prompts y ejemplo Hotel La Cabañita), Sesión 02 |
| 4 Alcance, EDT, ciclo de vida | **Sesión 06** (alcance, cronograma, integración de planes), **Sesión 04** (modelos de ciclo de vida) |
| 5 Riesgos | **Gestión de riesgos** (proceso en 5 pasos, probabilidad × impacto, estrategias de respuesta, monitoreo) |
| 6 Estimación, cronograma, presupuesto | **Sesión 06** (FPA paso a paso con ejemplo), **Planning Poker (docx)**, Sesión 07 (puntos de caso de uso) |
| 7 Aplicación normativa | **Sesión 19 CMMI**, **Introducción a CMMI (white paper)**, Sesión 03 (12207 y CMMI), Sesión 05 (SGC) |
| 8 PMP y contrato | **Procesos de acuerdo** (adquisición, suministro, tipos de contrato, contenido de un contrato), Sesión 06; Gestión de la configuración (líneas base, revisión cruzada) |

### Entrega 2

| Paso | Material que aplica |
|---|---|
| 1 Calidad de producto | **Sesión 12** (ISO 25010, de característica a medida), **Sesión 13 GQM** (plantilla de Basili), Sesión 14 (escalas de medición), Sesión 16 (árbol de requerimientos de calidad) |
| 2 Calidad en uso | **Sesión 12** (calidad en uso y **SUS**: cálculo e interpretación), Sesión 13 |
| 3 KPI de procesos críticos | **Sesión 13 GQM**, Sesión 14 (métricas de proceso, defectos y entrega; validez), Sesión 17 (DORA), notebook de métricas no estándar |
| 4 Ciclo PDCA | **Mejora continua** (PDCA, causa raíz, Pareto, 5 porqués, ejemplos resueltos), Sesión 19 CMMI (análisis causal, CAR) |
| 5 Prácticas de mejora continua | **Mejora continua** (IDEAL, DMAIC, retrospectivas ágiles), Sesión 19 CMMI (revisión entre pares, PPQA, V&V), Gestión de la configuración, Sesión 11 (testing y `unittest`) |
| 6 Actualización del PMP | Gestión de la configuración (líneas base, control de versiones) |

## 3. Detalle de cada material

### Sesión 01 — Presentación de la asignatura
[SQ_Sesion01_Presentacion_Asignatura_Optimizado.md](Clases/SQ_Sesion01_Presentacion_Asignatura_Optimizado.md) · 46 diapositivas
Objetivos y contenido del curso; por qué la calidad es estratégica y multidimensional, consecuencias
de la falta de calidad, métodos, desafíos y tendencias. Evaluación: cuatro seguimientos del proyecto
(15 % cada uno), actividades en clase (20 %) y actividades MinasLAP (20 %). *Las fechas de seguimiento de
la diapositiva son de 2025.*

### Sesión 02 — Procesos
[SQ_Sesion02_Procesos.md](Clases/SQ_Sesion02_Procesos.md) · 60 diapositivas
Qué es un proceso y un proceso de software, características de un proceso efectivo, tres ejemplos
(preparar limonada, levantar requisitos y probar una versión), clasificación de procesos (gestión, desarrollo y soporte), madurez,
estandarización, mejora continua y procesos en enfoques ágiles.

### Sesión 03 — Mapa de procesos
[SQ_Sesion03_Mapa_Procesos.md](Clases/SQ_Sesion03_Mapa_Procesos.md) · 46 diapositivas
Repaso de proceso (entradas, actividades, salidas y recursos), mapa de procesos y sus agrupaciones
(estratégicos, misionales y de apoyo), procesos de la ISO/IEC/IEEE 12207, áreas de proceso de CMMI-DEV
v1.3, prompts para representar procesos y un ejemplo de mapa de proyecto (Hotel La Cabañita).

### Sesión 04 — Ciclo de vida del software (capítulo de libro)
[Sesion04_Ciclo_de_Vida_del_Software.md](Clases/Sesion04_Ciclo_de_Vida_del_Software.md) · 22 páginas
Capítulo de un libro sobre implementación y depuración: etapas del ciclo de vida (análisis, diseño,
codificación, pruebas) y modelos de ciclo de vida. Insumo para `04c-Modelo-Ciclo-Vida`.

### Sesión 05 — Sistema de Gestión de Calidad
[SQ_Sesion05_SGC.md](Clases/SQ_Sesion05_SGC.md) · 37 diapositivas
Estructura de un SGC (familia ISO 9000, principios de gestión de la calidad): alcance, contexto de la organización, liderazgo, planificación,
apoyo, operación, evaluación del desempeño y mejora.

### Sesión 06 — Proceso Plan de Proyecto
[SQ_Sesion06_Proceso_Proyecto.md](Clases/SQ_Sesion06_Proceso_Proyecto.md) · 77 diapositivas
Planificación del proyecto relacionada con el PMBOK: requerimientos, alcance, cronograma, costos,
presupuesto, calidad, riesgos, comunicaciones, interesados e integración de planes. Estimación de
esfuerzo (precisión según la fase y métodos) y **FPA completo**: componentes, pesos, UFP, VAF, puntos de
función ajustados y conversión a esfuerzo, con un ejemplo resuelto.

### Sesión 07 — Estimación de esfuerzos (puntos de caso de uso)
[SQ_Sesion07_Estimacion_Casos_Uso.md](Clases/SQ_Sesion07_Estimacion_Casos_Uso.md) · 43 diapositivas
Método UCP: UAW, UUCW, UUCP, TCF, EF, UCP, esfuerzo en horas-hombre y su distribución por actividades.
Incluye un ejemplo y ejercicios.

### Estimación de esfuerzos con Planning Poker (documento)
[SQ_Estimacion_Esfuerzos_Planning_Poker_V01.md](Clases/SQ_Estimacion_Esfuerzos_Planning_Poker_V01.md)
Material de estudio. Esfuerzo, duración, costo, puntos de historia y velocidad; estimación relativa;
escala de Fibonacci modificada; Delphi y Wideband Delphi; roles; procedimiento antes, durante y
después de la sesión; ejemplo con HU-11 a HU-13; buenas prácticas, errores frecuentes, limitaciones y
alternativas.

### Sesión 11 — Proceso de testing (notebook)
[Sesion11_Proceso_de_Testing_v01_03.md](Clases/Sesion11_Proceso_de_Testing_v01_03.md)
Error, defecto y falla; STLC; niveles de prueba; caja negra (partición de equivalencia y valores
límite); caja blanca (cobertura de sentencias y de ramas); automatización con `unittest`.

### Sesión 12 — Modelos de calidad de software
[SQ_Sesion12_Modelos_Calidad.md](Clases/SQ_Sesion12_Modelos_Calidad.md) · 54 diapositivas
Calidad del producto, del proceso y en uso (analogía del restaurante); las visiones de Garvin; modelos
McCall, Boehm, Dromey y FURPS; **ISO/IEC 25010** (versión 2023 con nueve características) y su lugar en
SQuaRE; de la característica a la medida; errores comunes al medir. Ejemplo de **usabilidad (25010:2011)
con SUS**: cuestionario, cálculo e interpretación (> 80 excelente · 70–80 buena · 50–70 aceptable ·
< 50 problemas significativos; el puntaje no es un porcentaje).

### Sesión 13 — Método GQM
[SQ_Sesion13_GQM.md](Clases/SQ_Sesion13_GQM.md) · 60 diapositivas
Medir con propósito (entidad, atributo, medidas base y derivadas); el árbol objetivo–pregunta–métrica;
**plantilla del objetivo**: *Analizar [objeto] con el propósito de [propósito] con respecto a [foco],
desde el punto de vista de [quién], en el contexto de [entorno]*; tres grupos de preguntas; hoja de
abstracción, hipótesis e interpretación; validez de las métricas, incentivos y alineación. Todos los
temas con casos resueltos.

### Sesión 14 — Métricas en la calidad del software (capítulo)
[Sesion14_capitulo-metricas-en-la-calidad-del-software.md](Clases/Sesion14_capitulo-metricas-en-la-calidad-del-software.md)
Atributos, medidas e indicadores; **escalas de medición** (nominal, ordinal, intervalo y razón, y qué
operaciones admite cada una); ISO 25010; GQM; tamaño; complejidad ciclomática; métricas OO; métricas de
defectos y de pruebas; **métricas del proceso de entrega**; validez; ley de Goodhart; predicción de
defectos; programa de medición.

### Sesión 16 — Ejemplo de evaluación de calidad
[SQ_Sesion16_Ejemplo_Metricas.md](Clases/SQ_Sesion16_Ejemplo_Metricas.md) · 38 diapositivas
Marco de evaluación aplicado a dos CMS (Joomla! y Drupal) sobre normas ISO/IEC: árbol de requerimientos
de calidad, medición de atributos y agregación LSP. Ejercicio de taller: Bloc de notas vs. Notepad++.

### Sesión 17 — Métricas no estándar
[SQ_Sesion17_Metricas_No_Estandar.md](Clases/SQ_Sesion17_Metricas_No_Estandar.md) · 44 diapositivas
LOC/SLOC, Halstead, complejidad ciclomática de McCabe, CK, densidad de comentarios y complejidad
cognitiva, cada una con un ejemplo. Métricas emergentes: **DORA** (las 5 métricas clave) y puntuaciones
de sesgo y toxicidad en IA.

### Métricas no estándar en el ciclo de vida (notebook)
[metricas_no_estandar_ciclo_de_vida.md](Clases/metricas_no_estandar_ciclo_de_vida.md)
Guía práctica en Python: producto, proceso y proyecto como objetos de medición; métricas por fase del
ciclo de vida; plan GQM para un módulo de pagos; LOC y densidad de defectos; puntos de función (IFPUG) y
UCP (Karner) con ejemplos calculados, entre otras.

### Sesión 19 — CMMI
[SQC_Sesion19_CMMI.md](Clases/SQC_Sesion19_CMMI.md) · 67 diapositivas
Qué es CMMI y cómo se usa; los cinco niveles de madurez; estructura del modelo y niveles de capacidad;
prácticas para la calidad (aseguramiento de la calidad del proceso, verificación y validación,
revisión entre pares); medición y alta madurez (estadística en los niveles 4 y 5, **análisis causal**);
evaluación (SCAMPI). Caso guiado: SoftAndes.

### Una introducción a CMMI (white paper 2006)
[una-introduccion-a-cmmi.md](Clases/una-introduccion-a-cmmi.md) · 56 páginas
Niveles de madurez y **áreas de proceso con sus objetivos (SG) y prácticas específicas (SP)**; procesos
estadísticamente controlados. Fuente útil para las citas textuales de CMMI (Pasos 5, 6 y 7 de la
Entrega 1).

### Gestión de riesgos
[SQC_Gestion_de_Riesgos.md](Clases/SQC_Gestion_de_Riesgos.md) · 67 diapositivas
Qué es un riesgo de software; conceptos clave; proceso de gestión de riesgos; técnicas y herramientas;
ejemplo práctico en cinco pasos: planificación, identificación, análisis cualitativo (probabilidad ×
impacto), planificación de la respuesta (evitar, transferir, mitigar o aceptar) y monitoreo y control.

### Gestión de la configuración
[SQC_Gestion_Configuracion.md](Clases/SQC_Gestion_Configuracion.md) · 54 diapositivas
SCM: actividades, plan de SCM y **líneas base**. Práctica con Git: init, add, commit, ramas, merge,
reset, log, status y comandos frecuentes.

### Guía de Git con "Punto y Fama" (notebook)
[Guia_Git_Punto_y_Fama_v01_1.md](Clases/Guia_Git_Punto_y_Fama_v01_1.md)
Git paso a paso con un juego: commits con convención `CR-NNN`, ramas, `merge --no-ff`, **`git tag` como
línea base**, `revert` y `reset`.

### Gestión de proveedores y acuerdos
[SQC_Procesos_Acuerdo_20261001.md](Clases/SQC_Procesos_Acuerdo_20261001.md) · 56 diapositivas
Qué es un acuerdo y quiénes participan; procesos de **adquisición** y **suministro** (ISO 12207) y cómo se
relacionan; tipos de contrato; **contenido de un contrato de desarrollo de software** (lista de
verificación del contrato y plantilla). Es la "estructura vista en clase" para `08b-Contrato`.

### Mejora del proceso de software (mejora continua)
[SQC_Proceso_de_Mejora_Continua.md](Clases/SQC_Proceso_de_Mejora_Continua.md) · 70 diapositivas
Corrección, acción correctiva y mejora; **ciclo PDCA** (ejemplo: demasiados hotfixes); **análisis de
causa raíz**: síntoma frente a causa, **Pareto** y **5 porqués** (ejemplo: 200 incidentes); CMMI e
ISO/IEC 33000; programas **IDEAL** y **DMAIC** (ejemplo: una API lenta); medición en equipos ágiles,
GQM, línea base y retrospectiva. Es la referencia principal para `E2-04a` y `E2-05a`.
