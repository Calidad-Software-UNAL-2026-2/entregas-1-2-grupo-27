# Rúbrica de Evaluación Entrega 2 — Calidad de Software

> Transcripción a Markdown de `RubricaEntrega2.pdf` (9 páginas). El contenido es fiel al
> original; solo se ajustó el formato.

## 0. Filosofía de evaluación

El trabajo escrito de este entregable se evalúa con dos componentes independientes:

| Componente | Qué mide | Naturaleza | Peso |
|---|---|---|---|
| A. Completitud (checklist ponderado) | Si los artefactos exigidos existen y contienen todos los elementos que pide cada paso | Objetiva, verificable, poco discutible | 40 % |
| B. Calidad situada en el dominio (matriz de niveles) | Qué tan bien resuelve el problema de ese dominio específico (IoT, web, infraestructura, etc.) | Holística, requiere juicio experto, pero acotada por descriptores de nivel | 60 % |

Los componentes A y B califican el **trabajo escrito**, que equivale al **40 %** de la nota de la
entrega. El **60 %** restante corresponde a la **sustentación** (§2.5). Todas las notas van de 0.0 a 5.0:

```
Nota de la entrega = 0.4 × (0.4 × A + 0.6 × B) + 0.6 × Sustentación
```

## 2. Entrega 2 — Plan de calidad + Actualización del PMP

### 2.1 Objetivo

Que el equipo defina cómo se controlará la calidad del proyecto que planificó en la Entrega 1, desde
tres perspectivas: la **calidad del producto**, la **calidad en uso** y la **calidad del proceso**. Para
ello convierte las necesidades declaradas e implícitas en medidas verificables, controla sus procesos
críticos con indicadores y simula cómo los mejoraría cuando se desvían.

### 2.2 Pasos de trabajo

> **Nota sobre el marco de trabajo:** en esta entrega se usa el modelo de calidad de la **ISO/IEC
> 25010:2011**, porque es la base sobre la que están construidas las medidas de la **ISO/IEC
> 25023:2016** (calidad de producto) y de la **ISO/IEC 25022:2016** (calidad en uso). La versión 2023 de
> la ISO/IEC 25010 vista en clase conserva la misma lógica, pero renombra algunas características (por
> ejemplo, *Usabilidad* pasa a llamarse *Capacidad de interacción*) y agrega elementos que todavía no
> tienen medidas en las normas que se usan en esta entrega.

> **Nota sobre la medición:** el sistema todavía no está construido, así que en esta entrega **no se
> mide nada real**. Los Pasos 1 a 3 definen qué se medirá, cómo, cuándo y qué valor se considera
> aceptable; el Paso 4 **simula** valores de esas medidas para practicar la mejora continua.

> **Nota sobre las cantidades:** los mínimos que se piden en cada paso son eso, mínimos. Agregar más
> medidas o KPI **no sube la nota**; lo que se valora es que cada uno esté bien definido y que sus
> umbrales estén justificados.

#### Paso 1 — Calidad de producto

La calidad de un producto es el grado en que satisface las necesidades declaradas e implícitas de sus
partes interesadas. Los requisitos no funcionales (RNF) de la Entrega 1 recogen las necesidades
declaradas; este paso usa el modelo de calidad para ubicar las declaradas y descubrir las implícitas, y
el enfoque **GQM (Goal-Question-Metric)** para convertirlas en medidas verificables.

1. **Selección de características.** De las ocho (8) características de calidad de producto de la
   ISO/IEC 25010:2011, seleccionar como mínimo **tres (3)** pertinentes al dominio, teniendo en cuenta
   los RNF, el modelo verbal y su extensión. Justificar brevemente por qué se **incluye** cada
   característica y por qué se **excluye** cada una de las restantes.
2. **Caracterización.** Para cada característica seleccionada, redactar su definición adaptada al
   dominio e indicar las necesidades o RNF que la motivan.
3. **Medidas.** Para cada característica, definir como mínimo **dos (2)** medidas de la ISO/IEC
   25023:2016. Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio. Por
   cada medida, documentar:
   - **Objetivo GQM:** una oración con la plantilla de Basili, donde el foco es la subcaracterística y
     el punto de vista es un actor o parte interesada de la Entrega 1 (por ejemplo, un usuario final o,
     para características como Mantenibilidad, el equipo de desarrollo o de soporte): *"Analizar [el
     sistema o módulo] con el propósito de evaluarlo con respecto a [subcaracterística], desde el punto
     de vista de [actor o parte interesada], en el contexto de [dominio]"*. Si a dos actores les
     interesa la misma subcaracterística de forma distinta, son dos objetivos distintos y por lo tanto
     dos medidas distintas.
   - **Medida de referencia:** código y nombre en la norma (por ejemplo, `FCp-1-G`, *Functional
     coverage*).
   - **Pregunta:** la descripción de la medida en la norma, que está planteada como pregunta,
     reformulada para el dominio.
   - **Métrica:** la función de medición adaptada al dominio, con la definición operativa de cada
     elemento (qué se cuenta, de dónde sale el dato y cuándo se recolectaría) y su escala.
   - **Umbral:** el valor aceptable y su justificación. La norma no fija umbrales: salen del RNF, del
     dominio o de referentes externos.
   - **Origen:** el RNF del que proviene o, si no proviene de ninguno, su marca como necesidad implícita.

> **Nota sobre las necesidades implícitas:** no modifican la línea base de requisitos de la Entrega 1,
> sobre la que ya se construyeron el alcance, los riesgos, el cronograma, etc. Simplemente se deben
> registrar como tales (con su marca de necesidad implícita) y su objetivo es mostrar qué faltó en el
> levantamiento de requisitos de la Entrega 1.

**Entregable:** selección justificada de características + caracterización + plan de medición de
producto (**mínimo 3 características y 6 medidas**).

#### Paso 2 — Calidad en uso

La calidad en uso es el efecto que el producto tiene en las personas que lo usan en un contexto
concreto. Siempre se define para **un usuario, una tarea y un contexto** determinados. La calidad de
producto influye en la calidad en uso, pero no la garantiza.

1. **Escenarios de uso.** Definir los escenarios sobre los que se plantea la medición. Cada escenario
   indica el **actor** (de la Entrega 1), la **tarea** que realiza y las **condiciones** en que la
   realiza (dispositivo, entorno, restricciones del dominio). Cada medida del ítem 3 se asocia a uno de
   estos escenarios; un mismo escenario puede servir para varias medidas.
2. **Selección de características.** De las cinco (5) características de calidad en uso de la ISO/IEC
   25010:2011 (Efectividad, Eficiencia, Satisfacción, Ausencia de riesgo y Cobertura del contexto),
   seleccionar como mínimo **tres (3)**, teniendo en cuenta los RNF, el modelo verbal y su extensión.
   Justificar brevemente por qué se incluye cada característica y por qué se excluye cada una de las
   restantes.
3. **Medidas.** Para cada característica seleccionada, como mínimo **una** medida de la ISO/IEC
   25022:2016. Por cada medida, documentar: **objetivo** (una oración con la plantilla de Basili, desde
   el punto de vista del actor del escenario), **medida de referencia** (código y nombre),
   **escenario** al que se aplica, **métrica** (función adaptada, definición operativa y escala),
   **umbral justificado** y **características de producto del Paso 1 que la influyen**.

> **Nota:** para *Satisfacción* puede usarse, por ejemplo, el cuestionario **SUS** visto en clase, con su
> tabla de interpretación como referencia para el umbral.

**Entregable:** escenarios de uso + selección justificada de características + plan de medición de
calidad en uso (**mínimo 3 medidas**).

#### Paso 3 — Calidad de los procesos críticos

La calidad del proceso es qué tan bien se construye el software. En la Entrega 1 (Paso 7) se
seleccionaron los procesos críticos: los que podrían ser la causa raíz de un fallo de calidad, de
cronograma o de un riesgo. En este paso se definen los **indicadores clave de desempeño (KPI)** con los
que se controlarán.

1. **Objetivo.** Para cada proceso crítico de la Entrega 1, redactar un objetivo GQM con la plantilla
   de Basili: *"Analizar [el proceso] con el propósito de [controlarlo / mejorarlo] con respecto a
   [foco], desde el punto de vista de [rol del proyecto], en el contexto de [proyecto]"*.
2. **Preguntas.** Formular las preguntas que permiten juzgar el objetivo, derivadas de lo que hizo
   crítico al proceso en la Entrega 1 (requisitos no funcionales, riesgos o actividades de la ruta
   crítica). Cada pregunta indica de cuál de ellos proviene.
3. **KPI.** Definir como mínimo **tres (3) KPI por proceso**. Por cada KPI, documentar: nombre, pregunta
   que responde, fórmula con definición operativa y escala, **meta** (el valor que se espera alcanzar),
   **umbral de alerta** (el valor a partir del cual el proceso se considera desviado y debe analizarse;
   puede coincidir con la meta, pero normalmente es más tolerante que ella) y la justificación de ambos
   valores.

> **Nota:** un KPI mide **el proceso**, es decir, cómo trabaja el equipo (tiempos, esfuerzo, retrabajo,
> cumplimiento, defectos detectados, etc.), **no el producto**. Por ejemplo, "el tiempo de respuesta del
> sistema es menor a 2 s" es una medida de producto (Paso 1). En cambio, "porcentaje de requisitos
> funcionales cuyos criterios de aceptación fueron validados con el cliente antes de iniciar su
> desarrollo" es un KPI del proceso de requisitos.

**Entregable:** por cada proceso crítico, objetivo GQM + preguntas con su origen + mínimo 3 KPI con meta
y umbral de alerta.

#### Paso 4 — Ciclo de mejora continua (PDCA)

El ciclo PDCA (Deming) es el mecanismo formal con el que una organización analiza un problema de su
proceso, encuentra su causa raíz, prueba una solución y la estandariza si funciona (en CMMI, el área de
proceso de **Análisis y Resolución de Causas, CAR**).

Simular **un (1) ciclo PDCA** sobre uno de los procesos críticos del Paso 3, elegido por el equipo. El
resultado del ciclo queda a criterio del equipo: un ciclo que no alcanza la meta también es válido. El
ciclo se documenta así:

1. **Disparo.** Indicar el proceso crítico elegido y por qué. Narrar una situación del proyecto en la que
   uno de sus KPI del Paso 3 cruza su umbral de alerta: en qué momento del cronograma ocurre, qué pasó y
   qué valor tomó el KPI. Ese valor es la **línea base** del ciclo. Justificar por qué es una señal real
   de desviación y no una variación normal.
2. **Planificar.** Elaborar un **diagrama de Ishikawa** (como mínimo con las categorías personas,
   proceso y herramientas, más las que el equipo considere) y explicar cada causa. Aplicar los **5
   porqués** sobre la causa o causas seleccionadas, formular la **hipótesis de causa raíz** (puede
   agrupar varias causas, justificando su elección) y definir el **plan de acción**: acciones,
   responsables, plazo y valor del KPI que se espera alcanzar.
3. **Hacer.** Narrar cómo se ejecutó el plan, preferiblemente a pequeña escala o como piloto, y qué
   desviaciones ocurrieron.
4. **Verificar.** Simular una nueva medición del KPI, compararla con la línea base y con la meta, y
   concluir si la hipótesis se confirma.
5. **Actuar.** Si la mejora es suficiente, indicar qué se **estandariza**: qué cambia en la definición
   del proceso (Entrega 1, Paso 7), en el PMP, en las plantillas o en las prácticas del equipo. Si no lo
   es, registrar la **lección aprendida** y describir el **siguiente ciclo propuesto** (no es necesario
   simularlo).

**Entregable:** un ciclo PDCA simulado, con disparo, Ishikawa, 5 porqués, hipótesis de causa raíz, plan
de acción, ejecución, verificación y actuación.

#### Paso 5 — Prácticas de mejora continua integradas al proceso

El PDCA es la mejora formal: se activa cuando un indicador se desvía. Las prácticas de mejora continua
son hábitos técnicos y de gestión que mejoran el proceso en pasos pequeños y constantes, y hacen más
efectivos los ciclos formales.

1. Seleccionar como mínimo **tres (3) prácticas** que el equipo aplicará en el proyecto, con al menos
   **una técnica y una de gestión**. Cada práctica se elige porque **impacta al menos un KPI del Paso 3**.
   Fuentes de referencia: lo visto en clase y las prácticas del CMMI (incluidas las de los ejercicios de
   tailoring de la Entrega 1).
2. Por cada práctica, documentar: nombre, naturaleza (técnica o de gestión), descripción de cómo se
   aplicará en el proyecto, proceso del mapa de procesos que refuerza y KPI que impacta.

**Entregable:** mínimo 3 prácticas caracterizadas.

#### Paso 6 — Consolidación: actualización del PMP

1. Realizar una **revisión cruzada** entre integrantes antes de entregar (ningún artefacto debe ser
   propiedad de una sola persona).
2. Identificar qué secciones del PMP (ISO/IEC/IEEE 16326:2009) deben actualizarse con lo producido en
   los Pasos 1 a 5, y actualizarlas siguiendo esa estructura.
3. Agregar al PMP un **historial de revisiones**: una tabla sencilla, en lenguaje natural, con la
   versión, la fecha, las secciones que cambiaron y por qué. La versión de la Entrega 1 es la primera.

> **Nota:** el contrato de la Entrega 1 **no se modifica** en esta entrega.

**Entregable:** PMP actualizado con su historial de revisiones.

### 2.3 Componente A — Checklist de completitud (40 %)

| # | Elemento exigido (paso correspondiente) | Peso |
|---|---|---|
| 1 | Calidad de producto: selección, caracterización y plan de medición (Paso 1) | 25 % |
| 2 | Calidad en uso: escenarios y plan de medición (Paso 2) | 10 % |
| 3 | KPI de los procesos críticos (Paso 3) | 20 % |
| 4 | Ciclo PDCA (Paso 4) | 25 % |
| 5 | Prácticas de mejora continua (Paso 5) | 8 % |
| 6 | PMP actualizado con historial de revisiones (Paso 6) | 12 % |

**Calificación por elemento:** 100 % si está completo (contiene todos los elementos que pide el paso);
entre 1 % y 99 % si está presente pero incompleto (valor exacto a criterio del calificador, según lo que
falte); 0 % si está ausente o no corresponde a lo que pide el paso. Este componente verifica que lo
pedido esté; la calidad y la corrección conceptual de lo entregado se califican en el Componente B.

**Nota del Componente A:** la suma de los porcentajes obtenidos, ponderados por su peso, llevada a la
escala de 0.0 a 5.0 (por ejemplo, 80 % equivale a 4.0).

### 2.4 Componente B — Matriz de niveles de desempeño (60 %)

> **Contexto para leer esta matriz:** el equipo **ganó la licitación** de la Entrega 1 y el proyecto está
> en su fase inicial de ejecución. El cliente convoca una **revisión de calidad** — la sustentación — en
> la que el equipo debe demostrar cómo sabrá, con datos, si el producto y el proceso cumplen lo
> prometido, y qué hará cuando no lo cumplan. "Excelente" corresponde a un trabajo que hace bien todo lo
> que pide esta rúbrica; cada nivel inferior describe un trabajo con fallas más graves.

| Criterio de calidad | Insuficiente | Básico | Sobresaliente | Excelente |
|---|---|---|---|---|
| **Coherencia** | Las medidas, umbrales y KPI son genéricos: se copian de la norma sin adaptar | Menciona el dominio, pero no lo usa para justificar umbrales ni KPI | La mayoría de medidas, umbrales y KPI están justificados por el dominio y sus actores, pero algunos umbrales se justifican de forma genérica (sin referencia al RNF, al dominio ni a un referente externo) | Las medidas, umbrales y KPI están justificados por las características del dominio y de sus actores, y las necesidades implícitas identificadas son propias del dominio y están registradas como tales |
| **Consistencia** | Los pasos no se conectan con la Entrega 1 ni entre sí, o se contradicen (por ejemplo, prácticas incompatibles con el ciclo de vida elegido) | Algunas conexiones se ven, pero otras de las principales (RNF con medidas, procesos críticos con KPI) faltan o se contradicen | Las conexiones principales se ven (los RNF llegan a medidas de producto; los procesos críticos, a KPI y al PDCA) y no hay contradicciones, pero faltan algunas secundarias (por ejemplo, prácticas sin KPI asociado) | Todas las conexiones se ven y no hay contradicciones: los RNF llegan a medidas de producto; las medidas de calidad en uso indican qué características de producto las influyen; los procesos críticos llegan a KPI, y estos al PDCA y a las prácticas |
| **Rigor normativo** | Confunde modelo y medidas, o producto y proceso (KPI que miden el producto); las métricas no se pueden calcular con lo que se describe | Aplica las normas y GQM con errores puntuales (por ejemplo, objetivos que no siguen la plantilla de Basili o medidas asociadas a una subcaracterística equivocada); varias definiciones operativas son ambiguas | Aplica correctamente las normas y GQM, pero algunas definiciones operativas omiten un elemento (de dónde sale el dato o cuándo se recolecta) o no declaran la escala | Aplica correctamente las normas y GQM; cada medida cita su código en la norma; las definiciones operativas son claras (qué se cuenta, de dónde sale el dato y cuándo se recolecta) y respetan la escala de cada medida |
| **Mejora continua** | El PDCA confunde síntomas con causas, o el plan de acción no ataca la causa raíz identificada | El Ishikawa y los 5 porqués se aplican de forma mecánica (causas listadas sin explicar, o porqués que terminan en causas que el equipo no puede controlar); la verificación no se compara con la línea base | El ciclo está completo y la hipótesis de causa raíz está justificada, pero algún paso queda débil: el disparo no justifica por qué es una desviación real, algunas causas no se explican, o Actuar no concreta qué cambia | El disparo justifica la desviación; cada causa del Ishikawa se explica; los 5 porqués llegan a una causa que el equipo puede controlar; el plan de acción ataca la hipótesis de causa raíz; la verificación se compara con la línea base y con la meta; y Actuar dice qué se estandariza o, si no se alcanzó la meta, registra la lección aprendida y propone el siguiente ciclo |
| **Evidencias en repositorio** | No hay evidencia de haber seguido el flujo de §2.6; el reparto parece haberse coordinado por fuera de la herramienta | Hay evidencia parcial de uso de la herramienta, pero es incompleta o no tiene una relación clara con los pasos | El historial del repositorio y de la wiki permite reconstruir qué se hizo, quién y en qué orden, pero la revisión cruzada no deja evidencia o el historial de revisiones del PMP no coincide del todo con los cambios reales | El historial del repositorio y de la wiki permite reconstruir qué se hizo, quién y en qué orden; hay evidencia de la revisión cruzada entre integrantes (comentarios en issues o commits de verificación en las wikis) antes de consolidar el PMP; y el historial de revisiones del PMP refleja los cambios reales |

**Nota por nivel.** Cada criterio se califica con una nota dentro del rango de su nivel; el valor exacto
queda a criterio del evaluador. La nota del Componente B es el promedio de las notas de los cinco
criterios.

| Nivel | Rango de nota |
|---|---|
| Insuficiente | 0.0 – 2.9 |
| Básico | 3.0 – 3.9 |
| Sobresaliente | 4.0 – 4.5 |
| Excelente | 4.6 – 5.0 |

### 2.5 Sustentación de Entrega 2

- El escenario de la sustentación es la **revisión de calidad con el cliente**: el equipo defiende su
  plan de calidad ante un comité que quiere saber cómo se controlará el proyecto. Sobre esa base se
  hacen preguntas situadas en el dominio, además de preguntas teóricas.
- **Cualquier integrante debe poder explicar cualquier medida, KPI o parte del ciclo PDCA**, no solo lo
  que elaboró.
- Se evalúa: defensa argumentada de decisiones, manejo de preguntas imprevistas y claridad de
  comunicación.
- La sustentación se califica de 0.0 a 5.0 y equivale al **60 %** de la nota de la entrega (ver §0).
- Deben preparar una presentación de **máximo 12 diapositivas** para la sustentación. Además, una vez el
  profesor publique el anuncio, tienen que **reservar el día y la hora** en los que realizarán este
  ejercicio.

### 2.6 Guía técnica de implementación en GitHub por paso

Esta sección describe el flujo de trabajo de la entrega: para cada paso de §2.2, dónde se documenta cada
artefacto dentro de GitHub y con qué mecanismo (wiki, issues o GitHub Project). Seguir este flujo es
parte de la entrega, porque es lo que permite reconstruir el trabajo del equipo (criterio "Evidencias en
repositorio" de §2.4). Aun así, se admiten ajustes razonables, como páginas, secciones o labels
adicionales, siempre que el trabajo se pueda seguir rastreando.

**Cómo está organizado el entorno de trabajo.**

- **Mismo repositorio:** la Entrega 2 se desarrolla en el mismo repositorio, la misma wiki y el mismo
  Project de la Entrega 1.
- **Cambio de nombre:** el repositorio pasa de `entrega1-<equipo>` a `entregas-1-2-<equipo>`, porque en
  él se trabajan las dos entregas, que se califican juntas. Conserva todo su contenido (código, wiki,
  issues y Project). GitHub redirige el nombre anterior al nuevo, y cada integrante debe actualizar su
  clon local con
  `git remote set-url origin https://github.com/<organización>/entregas-1-2-<equipo>.git`.
- **Lo que agrega el equipo docente:** antes de iniciar, y sin modificar nada de lo que el equipo ya
  escribió, se agregan nuevas páginas en la wiki (agrupadas bajo la sección *Entrega 2* del menú
  lateral, con el prefijo `E2-`), dos nuevos formularios de issues, nuevos labels y una nueva vista en
  el Project.

En esta entrega se usan tres de los lugares de trabajo de la Entrega 1 (**no se usa GitHub Actions**):

- **La wiki** guarda la documentación narrativa: selección de características, calidad en uso, KPI de
  procesos, ciclo PDCA, prácticas y el PMP actualizado.
- **Los Issues** guardan el plan de medición de producto: las características seleccionadas y sus
  medidas.
- **El GitHub Project** del equipo ofrece una nueva vista sobre esos issues: *Plan de Medición*.

La única página molde de la Entrega 2 es `E2-03a-Molde-KPI-Proceso` (Paso 3): no se modifica, sino que se
copia para crear una página por proceso, igual que `07b-Molde-Caracterizacion-Proceso` en la Entrega 1.
Las demás páginas `E2-` son páginas de trabajo y se completan directamente. Después de crear una página
nueva a partir del molde, se agrega su enlace en la sección *Entrega 2* de `_Sidebar.md`.

#### Paso 1 — Calidad de producto

La selección de características (ítem 1) se documenta en la wiki, en `E2-01a-Seleccion-Caracteristicas`:
una tabla con las ocho características de la ISO/IEC 25010:2011, indicando si se incluye o no y por qué.

La caracterización y las medidas (ítems 2 y 3) se gestionan con **Issues**, estructurados mediante la
relación Padre-Hijo (sub-issues: Característica → Medidas):

- **Características (issues padre):** cada característica seleccionada se crea con el formulario
  *Característica de calidad*, con el prefijo `[CAR-XX]` y el label `tipo:caracteristica-calidad`.
  Contiene la definición adaptada al dominio y las necesidades o RNF que la motivan. El **Assignee** es
  el integrante responsable de la característica.
- **Medidas (issues hijo):** cada medida se crea con el formulario *Medida de calidad de producto*, con
  el prefijo `[MED-XX]` y el label `tipo:medida-producto`, y se asocia como sub-issue de su
  característica. El formulario contiene todos los campos del ítem 3 del Paso 1. Se recomienda titularla
  `[MED-XX] <Subcaracterística>: <nombre de la medida>`.
- **Origen de la medida:** después de crear la medida, se le agrega el label `origen:rnf` u
  `origen:implicita`. Si proviene de un RNF, en el campo *RNF de origen* se escribe su número precedido
  de `#` (por ejemplo, `#14`): GitHub enlaza automáticamente ambos issues, y en el historial del RNF
  aparece la medida que lo referencia.

El Project del equipo incluye una vista nueva, **"Plan de Medición"**, que agrega el equipo docente: una
tabla con el filtro `label:"tipo:medida-producto"` y la columna *Labels* visible. El equipo solo debe
activar en ella la opción *Group by: Parent issue* (menú de la vista → Group by → Parent issue) y guardar
la vista. Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista
cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo sin
issue padre aún no se ha asociado a su característica.

#### Paso 2 — Calidad en uso

Se documenta íntegramente en la wiki, en una única página: `E2-02a-Calidad-En-Uso`, que contiene los
escenarios de uso, una tabla con las cinco características de calidad en uso de la ISO/IEC 25010:2011
(indicando si se incluye o no y por qué) y una tabla de medidas por característica.

#### Paso 3 — Calidad de los procesos críticos

Se documenta íntegramente en la wiki. La página `E2-03a-Molde-KPI-Proceso` es el molde y se deja intacta.
Por cada proceso crítico de la Entrega 1 se crea una página nueva a partir del molde, con el nombre
`E2-03b-KPI-<Proceso>`, `E2-03c-KPI-<Proceso>`, y así sucesivamente. Cada página enlaza a la
caracterización del proceso hecha en la Entrega 1 (`07c-Proceso-<Nombre>`, etc.) y, en la tabla de
preguntas, al RNF, riesgo o actividad de cronograma del que proviene cada pregunta (por ejemplo, `#14`).

#### Paso 4 — Ciclo de mejora continua (PDCA)

Se documenta íntegramente en la wiki, en una única página de trabajo: `E2-04a-Ciclo-PDCA`, que ya trae
las secciones del ciclo (disparo, planificar, hacer, verificar y actuar) y se completa directamente. El
disparo enlaza a la página de KPI del proceso elegido (`E2-03b-KPI-<Proceso>` o la que corresponda). El
diagrama de Ishikawa se elabora con una herramienta libre y se incrusta en la página arrastrando la
imagen al editor.

#### Paso 5 — Prácticas de mejora continua integradas al proceso

Se documenta en la wiki, en una única página: `E2-05a-Practicas-Mejora-Continua`, con una tabla de
prácticas.

#### Paso 6 — Consolidación: actualización del PMP

El PMP se actualiza sobre **la misma página** de la Entrega 1 (`08a-PMP`), no en una página nueva: el
PMP es un documento vivo. Al inicio de la página se agrega la tabla de historial de revisiones. El
historial de la wiki permite comparar la versión entregada en la Entrega 1 con la actual.

Todo el trabajo de los pasos anteriores debe poder reconstruirse a partir del historial del repositorio
y de la wiki, como lo evalúa el criterio "Evidencias en repositorio" de §2.4.
