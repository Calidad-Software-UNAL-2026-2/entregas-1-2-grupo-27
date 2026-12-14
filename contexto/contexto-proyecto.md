# Contexto del proyecto — Entregas 1 y 2 (Grupo 27)

> Archivo de contexto de trabajo. Se actualiza a medida que avanza el proyecto.
> Última actualización: 2026-12-13.

---

## 1. Reglas de trabajo

- **Los únicos archivos que se modifican son los de la wiki** (`wiki/`), que es un
  repositorio git aparte (`entregas-1-2-grupo-27.wiki.git`), con su propio historial
  y sus propios commits y push.
- El repositorio principal (`.github/`, `docs/`, `scripts/`, `wiki-plantillas/`,
  `README.md`) es **solo de consulta**: no se edita. Excepción: `.gitignore` y `contexto/` sí se
  suben al repo principal, para que el equipo los reciba al clonar.
- Todo el contexto del proyecto (decisiones, avances, pendientes, notas y guías visuales de
  avance) se guarda en la carpeta `contexto/`, principalmente en Markdown (más la guía interactiva
  autocontenida `guia-interactiva-procertify.html`).
- `wiki/`, `contexto/Clases/` y `contexto/Clases.zip` están en el `.gitignore` del repo principal.
- **Lo que se agrega a la wiki va en _cursiva_.** En `01-Extension-Modelo-Verbal`, el texto que no
  está en cursiva es el enunciado original del profesor y no se edita.

### Regla para el asistente (IA): no decidir por su cuenta

El asistente **no toma decisiones libremente**. Durante el desarrollo de cualquier tarea debe
**preguntarle al usuario cada decisión** antes de aplicarla, presentándole las opciones y una
recomendación.

- **Qué cuenta como decisión:**
  - Contenido: qué necesidades, requisitos, riesgos, medidas, umbrales, procesos o KPI incluir o
    excluir, y cómo redactarlos.
  - Interpretación: cuando la rúbrica, una plantilla o una instrucción admiten más de una lectura.
  - Estructura: renombrar, reorganizar, crear o borrar páginas, archivos o secciones.
  - Correcciones: arreglar algo hecho por el equipo, o resolver una inconsistencia.
  - Acciones hacia afuera: commit, push, crear, editar o cerrar issues, publicar.
- **Cómo preguntar:** con preguntas concretas y cortas, una por decisión, con 2 a 4 opciones y la
  recomendada primero. Se pregunta **antes** de escribir, no después.
- **Lo que sí puede hacer sin preguntar:** leer y consultar archivos, issues y material del curso;
  verificar lo hecho (por ejemplo, que el texto original de `01` no cambió); proponer borradores en el
  chat para revisión; actualizar la bitácora y los pendientes de `contexto/` para reflejar lo que el
  usuario ya decidió.
- **Si una tarea tiene muchas decisiones:** se agrupan en una sola ronda de preguntas al inicio, en
  lugar de decidir sobre la marcha.
- Las decisiones tomadas se registran en la bitácora (sección 8), para que no se vuelvan a preguntar.

### Regla de sincronización de la guía visual de avance (para todos los agentes)

Los archivos [`guia-interactiva-procertify.html`](guia-interactiva-procertify.html) (tablero interactivo local con árbol de módulos, traductor y fases) y [`guia-procertify.md`](guia-procertify.md) (resumen con árbol Mermaid visible en GitHub web) funcionan como **referencia visual viva del avance del equipo**.

Cada vez que un agente de IA revise el estado real del proyecto o cierre un bloque de trabajo (creación/cierre de issues `[MOD]`/`[RF]`/`[RNF]`/`[RSG]`/`[ACT]`/`[CAR]`/`[MED]`, cambios en páginas de la `wiki/`, creación de Milestones o ejecución de GitHub Actions), **debe actualizar ambos archivos** junto con la bitácora de `contexto-proyecto.md`:

1. En `contexto/guia-interactiva-procertify.html`, actualizar el bloque `// === ESTADO VIVO DEL PROYECTO ===` (`PROJECT_STATE`: fecha, `totalIssues`, `rfDone`, `rnfDone`, `nextRf`, `nextRnf`), el arreglo `TREE_MODS` (estado `done`/`todo`, badges y hojas reales `#NN`) y el estado/resumen de `ACCORDION_DATA`.
2. En `contexto/guia-procertify.md`, sincronizar el encabezado de fecha/contadores, el árbol Mermaid de la sección 2 y la tabla de progreso por bloque.
3. Si hubo cambios locales en `contexto/`, **preguntar al usuario antes de hacer `commit` y `push`** (conforme a la regla de acciones hacia afuera).

### Regla del tablero de tareas (para todos los agentes)

El estado de las tareas vive **solo** en el GitHub Project #27,
[*Kanban Equipo — grupo-27*](https://github.com/orgs/Calidad-Software-UNAL-2026-2/projects/27):
consúltalo y actualízalo con `gh` (`gh project item-list 27 --owner Calidad-Software-UNAL-2026-2`,
`gh project item-edit`) y **no lo copies a Markdown**. Requiere `gh auth refresh -s project`.

### Archivos de esta carpeta

| Archivo | Qué contiene |
|---|---|
| `contexto-proyecto.md` | Este archivo: estado del proyecto, convenciones, pendientes y reglas para agentes |
| [`guia-interactiva-procertify.html`](guia-interactiva-procertify.html) | Guía visual interactiva del proyecto (modo claro/oscuro, simulador, traductor sin jerga, árbol vivo de `[MOD]`/`[RF]`/`[RNF]` con filtro por integrante y fases). Abrir localmente en el navegador |
| [`guia-procertify.md`](guia-procertify.md) | Versión Markdown de la guía visual y árbol Mermaid de avance (se renderiza directo en la web de GitHub) |
| [`guia-instalacion-equipo.md`](guia-instalacion-equipo.md) | Guía para el equipo: instalar Git y `gh`, autenticarse, clonar y anidar el repo y la wiki, flujo diario |
| [`plan-entrega-1.md`](plan-entrega-1.md) | Reparto del trabajo de la Entrega 1 entre 4 personas, dependencias (serie/paralelo) y reuniones |
| [Project #27 *Kanban Equipo — grupo-27*](https://github.com/orgs/Calidad-Software-UNAL-2026-2/projects/27) | Tablero de tareas del equipo (fuera de esta carpeta, en GitHub): tarjetas `K-00a`, `K-00b`, `K-01`–`K-29` con estado, prioridad, encargados y prerrequisitos. Ver la regla del tablero arriba |
| [`excepciones.md`](excepciones.md) | Indicaciones del profesor que **prevalecen** sobre la rúbrica, las plantillas y las normas. Revisar antes de trabajar cada paso |
| [`indice-material-curso.md`](indice-material-curso.md) | Índice de clases y rúbricas: qué trae cada una y a qué paso aplica |
| [`Rubricas/RubricaEntrega1.md`](Rubricas/RubricaEntrega1.md), [`Rubricas/RubricaEntrega2.md`](Rubricas/RubricaEntrega2.md) | Rúbricas transcritas a Markdown (junto a los PDF originales) |
| `Clases/*.md` | Cada clase convertida a Markdown, junto a su original (PDF, DOCX o IPYNB) |

## 1b. Cómo se califica (resumen de las rúbricas)

**Entrega 1 (PMP + Contrato).** Componente A (checklist, 40 %) + Componente B (matriz de niveles, 60 %).
- Pesos de A: modelo verbal 3 · requisitos 12 · mapa de procesos 8 · alcance y EDT 8 · riesgos 12 ·
  estimación, cronograma y presupuesto 15 · aplicación normativa 12 · PMP 15 · contrato 15.
- Criterios de B: coherencia con el dominio, consistencia entre artefactos, rigor normativo,
  aprendizaje en clase (contrato) y evidencias en el repositorio.
- Escenario: somos una consultora en una **licitación**; el modelo verbal es el RFP y la sustentación es
  la entrevista. Cualquier integrante debe poder explicar cualquier sección.
- Exigencias que se olvidan con facilidad: ~**30 RF** (o justificar por qué son menos), escritos como
  historias de usuario con criterios de aceptación; **citas textuales** de 12207 y CMMI en los Pasos 5, 6
  y 7; PERT en días, organizado en semanas; el PMP **no** puede ser una lista de enlaces y debe declarar
  las brechas; el contrato se adapta a los riesgos y al dominio.

**Entrega 2 (Plan de calidad + PMP).**
`Nota = 0,4 × (0,4·A + 0,6·B) + 0,6 × Sustentación` → la **sustentación vale el 60 %**.
- Pesos de A: calidad de producto 25 · calidad en uso 10 · KPI 20 · PDCA 25 · prácticas 8 · PMP 12.
- Criterios de B: coherencia, consistencia, rigor normativo, mejora continua y evidencias. Rangos:
  Insuficiente 0–2,9 · Básico 3–3,9 · Sobresaliente 4–4,5 · Excelente 4,6–5.
- Escenario: **ganamos la licitación** y el cliente convoca una revisión de calidad. Presentación de
  máximo **12 diapositivas**; hay que reservar la fecha cuando el profesor lo anuncie.
- Errores que más penalizan: KPI que miden el producto y no el proceso; umbrales genéricos sin
  referencia al RNF, al dominio o a un referente externo; definiciones operativas sin fuente del dato,
  momento de recolección o escala; 5 porqués que terminan en causas que el equipo no controla.
- Se usa la ISO/IEC 25010:**2011**, no la de 2023 vista en clase. No se mide nada real: el PDCA se
  simula. Más medidas o KPI no suben la nota. El contrato no se modifica.

## 2. Datos generales

| Dato | Valor |
|---|---|
| Asignatura | Calidad de Software 2026-2 (UNAL) |
| Profesor | Albeiro Espinosa Bedoya |
| Equipo docente / monitor | Edinson Andrés Ariza Mendoza (`edarizam`), cuenta `monitor` |
| Organización GitHub | `Calidad-Software-UNAL-2026-2` |
| Repo principal | `Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27` (antes se llamaba solo Entrega 1; GitHub redirige) |
| Repo wiki | `https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27.wiki.git` |
| GitHub Project | `Calidad-Software-UNAL-2026-2/22` (vistas: Registro de Requisitos, Registro de Riesgos, Roadmap, Plan de Medición) |
| Integrantes (según el modelo verbal) | Samuel Andrade, Juan Pablo Angel, Samuel Gutierrez, Danna Perez |
| Autores en el historial de la wiki | `Danniee` / `Dannie`, `Andy AM`, `edarizam` |

> Ojo: la rúbrica asume **cinco** integrantes (cada uno lidera un ejercicio de
> *tailoring*: Paso 5, Paso 6 y tres procesos del Paso 7). El modelo verbal lista
> **cuatro**. Hay que aclarar el reparto en la tabla de `Home.md`.

Las Entregas 1 y 2 se **califican juntas** y se trabajan en el mismo repo, la misma
wiki y el mismo Project.

## 3. El sistema: ProCertify

**Sistema de Certificación Profesional "ProCertify"**: plataforma web para
administrar exámenes de certificación profesional de forma 100 % virtual, desde la
inscripción del candidato hasta la emisión de un certificado digital verificable.

### Actores (página `02b-Actores`)

| Actor | Rol |
|---|---|
| Candidato | Se inscribe, estudia, presenta el examen y recibe el certificado |
| Administrador | Panel de control: gestiona exámenes, resultados, informes, soporte y apelaciones |
| Organismo de certificación | Publica, edita, actualiza y borra certificaciones/exámenes |
| Institución educativa | Publica material de estudio (PDF, MP4, JPG… < 100 MB); no hace exámenes ni certificados |
| Empresa externa | Verifica certificados con un código alfanumérico/QR (ve nombre, certificación y fecha) |

### Funcionalidades clave (modelo verbal extendido)

- Registro, selección de certificación, programación de fecha, acceso a material.
- Examen con preguntas de opción múltiple y abiertas; las abiertas se califican con
  un **servicio externo de IA vía API** (aceptadas con > 70 % de compatibilidad).
- **Antifraude**: acceso a cámara, reconocimiento de movimiento con agente externo,
  bloqueo de cambio de pestaña, gestos físicos pedidos periódicamente; 3 acciones
  fraudulentas → examen cerrado con nota 0.
- Autoguardado cada 5 s; al acabar el tiempo, pulsar terminar o caer la red se envía
  el último autoguardado.
- Interfaz para reportar problemas técnicos y apelar decisiones del antifraude.
- Certificados con código QR + código alfanumérico.

### Funcionalidad adicional del equipo (Paso 1)

Bloqueo de cambio de pestaña/ventana + reconocimiento facial que alerta sobre
actividad sospechosa + solicitud aleatoria (cada 10–30 min) de un gesto físico
(alzar las manos, saludar, aplaudir).
**Requisito de calidad asociado:** sobrecarga del sistema antifraude **≤ 300 ms**
en la carga inicial del examen y la transición entre preguntas, manteniendo el tiempo
total de respuesta **< 2 s** en condiciones óptimas de red (> 20 Mbps). *(Actualizado
el 2026-12-08: se descartó el umbral de < 3 % de falsos positivos por indicación del
monitor de no incluir requisitos de calidad asociados a IA).*

### Metas y requisitos de calidad cuantificados (insumo directo para la Entrega 2)

| Tema | Valor | Característica ISO 25010 probable |
|---|---|---|
| Beta a los 3 meses; 70 % de RF (historias de usuario) cumplidos | 6 meses de duración total | Adecuación funcional (completitud) |
| SUS ≥ 80 | Usabilidad / Satisfacción (calidad en uso) |
| Tasa de éxito en tareas > 80 % | Usabilidad (operabilidad) / Efectividad (calidad en uso) |
| Satisfacción > 85 % (85 % de usuarios dan 4–5 estrellas tras 1 h de uso) | Satisfacción (calidad en uso) |
| Carga de página < 2 s con red > 20 Mbps | Eficiencia de desempeño (comportamiento temporal) |
| Disponibilidad 99,9 % (sin contar mantenimientos programados) | Fiabilidad (disponibilidad) |
| MTBF ≥ 1000 h; MTTR < 43 min al mes | Fiabilidad (madurez, recuperabilidad) |
| TLS 1.3 en tránsito; autenticación en dos factores | Seguridad (confidencialidad, autenticidad) |
| WCAG AA (discapacidad visual) | Usabilidad (accesibilidad) |
| Chromium, Firefox y Safari en versiones estables; varios dispositivos | Compatibilidad / Portabilidad (adaptabilidad) |
| Escalabilidad ante más usuarios | Eficiencia de desempeño (capacidad) |
| Complejidad ciclomática ≤ 12; documentación exhaustiva | Mantenibilidad (modificabilidad, analizabilidad) |
| Sobrecarga del sistema antifraude ≤ 300 ms (carga inicial y transición entre preguntas, manteniendo total < 2 s con red > 20 Mbps) | Eficiencia de desempeño (comportamiento temporal) |

### Stack

Microservicios; backend en Java y Python; frontend en React; base de datos SQL;
agentes externos vía API (IA para calificar respuestas abiertas, reconocimiento de
movimiento para el antifraude).

### Interfaces externas (`02e-Requisitos-Interfaz`, RI-01 a RI-06)

- `RI-01`: Servicio externo de IA para evaluación de respuestas abiertas (API, > 70 %).
- `RI-02`: Agente externo de reconocimiento facial y de movimiento (antifraude, API).
- `RI-03`: Pasarela de pagos externa (servicio de terceros; ProCertify no construye pasarela propia).
- `RI-04`: Servicio de autenticación en dos factores (2FA).
- `RI-05`: Servicio de correo electrónico y notificaciones.
- `RI-06`: Cámara del dispositivo y APIs del navegador web (interfaz hardware/cliente).

### Necesidades del negocio (página `02c`, depurada a N-01 a N-08)

`N-01` democratizar el acceso · `N-02` credenciales confiables y verificables · `N-03`
transparencia, justicia e integridad (antifraude y equidad) · `N-04` plataforma virtual
para organismos · `N-05` reducir costos eliminando presencialidad · `N-06` escalar a
nuevas disciplinas y formatos de examen · `N-07` ambiente virtual para material educativo ·
`N-08` modelo sostenible de recaudo y comisiones. *(Se excluyeron de `02c` los RNF y
funcionalidades específicas para ceñirse a intenciones de mercado según BABOK v3).*

Necesidades de los interesados (`02d`): `NI-01` a `NI-44` remapeadas a `N-01`–`N-08`, con
los 5 actores directos (`EXC-01`), completas respecto a `01` y sin duplicados.

> Pagos (N-16, NI-20/NI-21): ya están declarados en `01` como extensión del equipo, en cursiva.
> Falta registrar la pasarela como interfaz en `02e`.
>
> **Convención del modelo verbal (`01`):** lo que **no** está en cursiva es el enunciado original del
> profesor, mal escrito a propósito, y **no se corrige ni se edita**. Todo lo que agrega el equipo va en
> _cursiva_ (y lo que se descarta del original, ~~tachado~~).

## 4. Mapa de la wiki y estado

Estado comparado contra `wiki-plantillas/` (✅ con contenido del equipo, 🟡 parcial,
⬜ plantilla sin tocar).

### Entrega 1 — PMP + Contrato

| Paso | Página | Estado | Notas |
|---|---|---|---|
| 1 | `01-Extension-Modelo-Verbal` | ✅ | Modelo verbal completo + funcionalidad adicional + requisito de calidad + justificación |
| 2 | `02a-Tailoring-Normativo-Requisitos` | — | Material de referencia del curso (caso "Consultora Nova"); no se edita |
| 2 | `02b-Actores` | ✅ | 5 actores |
| 2 | `02c-Necesidades-Negocio` | ✅ | N-01 a N-08 (depuradas a intenciones de mercado según BABOK v3) |
| 2 | `02d-Necesidades-Interesados` | ✅ | NI-01 a NI-44, trazadas a N-01–N-08 con los 5 actores |
| 2 | `02e-Requisitos-Interfaz` | ✅ | RI-01 a RI-06 (IA, antifraude, pasarela de pagos externa, 2FA, correo/notificaciones, cámara/navegador) |
| 2 | Issues de módulos y RF/RNF | 🟡 | Creados `#1 [MOD-00]` a `#11 [MOD-10]`, `#12 [RF-01]`–`#22 [RF-11]` (`MOD-01`, `MOD-09`, `MOD-10`, Danna), `#23 [RNF-01]`–`#34 [RNF-12]` (`MOD-00`, Danna), `#35 [RF-12]`–`#38 [RF-15]` (`MOD-06`, Samuel G.), `#39 [RF-16]`–`#42 [RF-19]` y `#43 [RNF-13]`–`#44 [RNF-14]` (`MOD-07`, Samuel G.) — **44 issues totales**, todos vinculados como sub-issues de su módulo (pendiente confirmar/agregar `#35`–`#44` en Project #22 tras `gh auth refresh -s project`); Juan Pablo y Samuel A. siguen desde **`[RF-20]`** y **`[RNF-15]`** |
| 3 | `03a-Mapa-Procesos-Caracterizacion` | ⬜ | + correr el workflow de Actions para `docs/mapa-procesos.md` |
| 4 | `04a-Tailoring-Normativo-Planificacion-Proyecto` | — | Material de referencia; no se edita |
| 4 | `04b-Declaracion-Alcance` | 🟡 | Objetivos, restricciones y alcance alineados (≤ 300 ms antifraude, pasarela externa en alcance / desarrollo propio fuera de alcance, encuesta 1 h); falta imagen EDT |
| 4 | `04c-Modelo-Ciclo-Vida` | ⬜ | |
| 5 | `05a-Intro-Gestion-Riesgos` + issues `[RSG-XX]` | 🟡 | `05a` tailoring T5 hecho; **17 de 17 riesgos creados** (`#66`–`#70` `@saandrader19`, `#71`–`#74` `@pdanna632`, `#75`–`#78` `@sgutierrezbe`, `#79`–`#82` `@jangelz-unal`); solo falta la narrativa de `05a` |
| 6 | `06a-Intro-Estimacion` (FPA + Planning Poker) | ⬜ | |
| 6 | Cronograma (Milestones + `[ACT-XX]` + Roadmap) | ⬜ | Sin milestones ni actividades |
| 6 | `06b-Presupuesto-Curva-S` | ⬜ | |
| 7 | `07a-Aplicacion-Normativa` | ⬜ | Mínimo 3 procesos críticos (Pareto) |
| 7 | `07b-Molde-Caracterizacion-Proceso` | — | Molde; **no se modifica**. Crear `07c-Proceso-<Nombre>`, `07d-…`, `07e-…` |
| 8 | `08a-PMP` | ⬜ | Artefacto de mayor peso; estructura ISO/IEC/IEEE 16326:2009, redactado (no lista de enlaces), brechas declaradas |
| 8 | `08b-Contrato` | ⬜ | Adaptado al dominio y a los riesgos (no genérico) |

### Entrega 2 — Plan de calidad + actualización del PMP

| Paso | Página / artefacto | Estado | Qué pide |
|---|---|---|---|
| 1 | `E2-01a-Seleccion-Caracteristicas` | ⬜ | Tabla de las 8 características ISO/IEC 25010:2011: ≥ 3 incluidas, justificar inclusión **y** exclusión; citar RNF con `#NN` |
| 1 | Issues `[CAR-XX]` y `[MED-XX]` | ⬜ | ≥ 3 características y ≥ 6 medidas (≥ 2 por característica) de ISO/IEC 25023:2016; cada `[MED]` es sub-issue de su `[CAR]`; label `origen:rnf` u `origen:implicita` |
| 1 | Vista "Plan de Medición" del Project | ⬜ | Hacer una vez: Group by → Parent issue → Save |
| 2 | `E2-02a-Calidad-En-Uso` | ⬜ | Escenarios (actor, tarea, condiciones); ≥ 3 de las 5 características de calidad en uso (justificar inclusión y exclusión); ≥ 1 medida ISO/IEC 25022:2016 por característica, con objetivo Basili, métrica, escala, umbral y enlace a los `[CAR]` |
| 3 | `E2-03a-Molde-KPI-Proceso` | — | Molde; **no se modifica**. Crear `E2-03b-KPI-<Proceso>`, `E2-03c-…` por cada proceso crítico del Paso 7 |
| 3 | Páginas `E2-03b-KPI-…` | ⬜ | Objetivo GQM, preguntas con origen `#NN`, ≥ 3 KPI con fórmula, escala, meta y umbral de alerta. **KPI mide el proceso, no el producto** |
| 4 | `E2-04a-Ciclo-PDCA` | ⬜ | Un ciclo PDCA simulado: disparo, Ishikawa (imagen + tabla), 5 porqués, hipótesis, plan, hacer, verificar, actuar |
| 5 | `E2-05a-Practicas-Mejora-Continua` | ⬜ | ≥ 3 prácticas (≥ 1 técnica y ≥ 1 de gestión), cada una ligada a un KPI del Paso 3 |
| 6 | `08a-PMP` (misma página) | ⬜ | Historial de revisiones al inicio (v1.0 Entrega 1, v2.0 Entrega 2) + evidencia de revisión cruzada (cada artefacto revisado por alguien distinto a su autor) |

### Dependencias importantes

- La Entrega 2 depende de lo que falta de la Entrega 1: los `[CAR]`/`[MED]` citan
  **RNF por número de issue** (aún no existen), los KPI salen de los **procesos
  críticos del Paso 7** y el PDCA cita **actividades del cronograma** (`#NN`).
- Todo Paso 7 depende del mapa de procesos (Paso 3), los riesgos (Paso 5) y la ruta
  crítica (Paso 6).

## 5. Convenciones

### Formularios de issues (`.github/ISSUE_TEMPLATE/`)

| Formulario | Prefijo | Label | Relación |
|---|---|---|---|
| Módulo | `[MOD-XX]` | `tipo:modulo` | Padre de los requisitos |
| Requisito funcional | `[RF-XX]` | `tipo:funcional` | Sub-issue de un módulo |
| Requisito no funcional | `[RNF-XX]` | `tipo:no-funcional` | Sub-issue de un módulo (`[MOD-00] Transversal` si afecta a todo) |
| Riesgo | `[RSG-XX]` | `riesgo` | |
| Actividad | `[ACT-XX]` | `actividad` (+ `ruta-critica`) | Ligada a un milestone |
| Característica de calidad | `[CAR-XX]` | `tipo:caracteristica-calidad` | Padre de las medidas |
| Medida de producto | `[MED-XX] <Subcaracterística>: <medida>` | `tipo:medida-producto` + `origen:rnf`/`origen:implicita` | Sub-issue de una característica |

Labels existentes: `tipo:funcional`, `tipo:no-funcional`, `tipo:modulo`, `riesgo`,
`actividad`, `ruta-critica`, `tipo:caracteristica-calidad`, `tipo:medida-producto`,
`origen:rnf`, `origen:implicita`, `accessibility`.

### Wiki

- Enlaces internos con `[[Nombre-De-Pagina]]`.
- Toda página nueva se agrega **a `_Sidebar.md` y al índice de `04b-Declaracion-Alcance`**;
  si no está en ninguno de los dos, para quien califica no existe.
- Las imágenes (EDT, mapa de procesos, Ishikawa, curva S) se suben arrastrándolas al
  editor web de GitHub.
- Los moldes (`07b`, `E2-03a`) y las páginas de referencia (`02a`, `04a`) no se modifican.
- En `Home.md` se marca ✅ cada artefacto terminado.

### Estructura de los ejercicios de *tailoring* (Pasos 5, 6 y 7)

1. Introducción del proceso y documentos complementarios.
2. Tabla de decisiones por norma (ISO/IEC/IEEE 12207:2017 y CMMI: GG/GP y SG/SP):
   se aplica / parcial / no se aplica, con justificación.
   En los Pasos 5 y 7 es **obligatorio citar textualmente** cada cláusula seleccionada.
3. Narrativa de implementación que cite cada cláusula seleccionada.
   Modelos: `02a` y `04a`.

### Normas involucradas

ISO/IEC/IEEE 12207:2017 (procesos del ciclo de vida) · CMMI · BABOK v3 ·
ISO/IEC/IEEE 16326:2009 (PMP) · ISO/IEC 25010:2011 (modelo de calidad) ·
ISO/IEC 25023:2016 (medidas de producto) · ISO/IEC 25022:2016 (medidas de calidad en uso) ·
GQM / plantilla de Basili · SUS.

## 6. Comandos útiles

```bash
# Trabajar en la wiki (repo aparte)
cd wiki && git pull && git status
git add <pagina>.md && git commit -m "..." && git push

# Consultar el estado en GitHub (solo lectura)
R=Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27
gh issue list -R $R --state all --limit 200
gh api repos/$R/milestones
gh label list -R $R
```

## 7. Pendientes y dudas abiertas

- [ ] Confirmar número de integrantes (4 o 5) y llenar el reparto de *tailoring* en `Home.md`.
- [x] Completar `02d` con las necesidades del resto de interesados y unificar IDs `N-x`.
- [x] Commit y push de los agregados en cursiva de `01`, `02c` y `02d` (wiki `49c81cc`, `9317f70`, `d39652b`).
- [x] Compartir `contexto/`: se sube al repo principal, menos `contexto/Clases/`, que va en `.gitignore` y se reparte como `contexto/Clases.zip` (8,3 MB, también ignorado).
- [x] Commit y push del `.gitignore` y de `contexto/` en el repo principal (`0eaabce`).
- [x] Pagos (N-16, NI-20, NI-21) declarados como extensión en `01`. Falta agregar la pasarela de pagos como interfaz en `02e`.
- [x] Intervalo del antifraude unificado en `01`: **aleatorio, entre 10 y 30 minutos** (decisión del equipo, 2026-11-29).
- [x] Secciones "Funcionalidad adicional", "Requisito de calidad asociado" y "Justificación" de `01` puestas en cursiva.
- [x] Llenar `02e` (interfaces externas: `RI-01` a `RI-06`).
- [ ] Crear los issues de módulos, RF (~30, como historias de usuario con criterios de aceptación) y RNF (característica, enunciado, métrica y umbral). Los necesita la Entrega 2.
- [ ] Preparar la presentación de la sustentación de la Entrega 2 (máximo 12 diapositivas) y reservar la fecha.
- [ ] Pasos 3 a 8 de la Entrega 1.
- [ ] Toda la Entrega 2.
- [ ] Actualizar `Home.md`: hoy solo el Paso 1 está marcado ✅.

## 8. Bitácora

| Fecha | Cambio |
|---|---|
| 2026-12-13 | Registro de riesgos (`K-18b` y `K-18c`): `@sgutierrezbe` crea `#75 [RSG-05]`, `#76 [RSG-07]`, `#77 [RSG-10]` y `#78 [RSG-16]`; `@jangelz-unal` crea `#79 [RSG-03]`, `#80 [RSG-04]`, `#81 [RSG-14]` y `#82 [RSG-17]` (label `riesgo`, Assignee propio, agregados a Project #22) y se pasa `K-18b` a *Hecho* en Project #27. Total: **17 de 17 `[RSG]` creados** (82 issues totales); solo falta cerrar la narrativa de `05a` |
| 2026-12-10 | Registro de riesgos (`K-18a`): `@pdanna632` crea sus 4 riesgos `#71 [RSG-09]`, `#72 [RSG-11]`, `#73 [RSG-13]` y `#74 [RSG-15]` (label `riesgo`, Assignee `@pdanna632`, agregados a Project #22) y pasa `K-18a` a *Hecho* en Project #27. Total: 9 de 17 `[RSG]` creados (74 issues totales); faltan `K-18b` (Juan Pablo) y `K-18c` (Samuel G.) |
| 2026-12-10 | Registro de riesgos (`K-18`): el usuario aprueba 17 riesgos propuestos (15 amenazas + 2 oportunidades `[RSG-16]`, `[RSG-17]`), numerados por nivel (altos 01–07, medios 08–15). Cada integrante crea los suyos desde su cuenta (evidencia §1.4). `@saandrader19` crea #66 `[RSG-01]`, #67 `[RSG-02]`, #68 `[RSG-06]`, #69 `[RSG-08]` y #70 `[RSG-12]` (label `riesgo`, Project #22, Assignee propio; nivel P × I en el plan de acción). Los textos listos de los demás quedan en las tarjetas `K-18a` (Danna: 09, 11, 13, 15), `K-18b` (Juan Pablo: 03, 04, 14, 17) y `K-18c` (Samuel G.: 05, 07, 10, 16) del Project #27. `K-18` en *En progreso*; la narrativa de `05a` (sección 3) se escribe cuando estén los 17 |
| 2026-12-10 | Wiki `05a` (`K-08`, parte T5, commit `8c00f4c`): tailoring de 12207 6.3.4 (texto de la norma aportado por el usuario; citas en traducción al español, como `04a`), CMMI GG 2 (GP 2.2, 2.3, 2.4, 2.6, 2.7, 2.8) y RSKM (SG 1–3; SP 3.2 no aplica). Decisiones del usuario: se aplican a), b) y c) completas (b)3) parcial); d)2) no aplica (ejecución); e) parcial (plan de monitoreo); se **incluyen 1–2 oportunidades** (como O1 del ejemplo de clase; en el issue, «Aceptar» + plan Explotar/Mejorar/Compartir); escala de **3 niveles del formulario *Riesgo*** (obligatorio por rúbrica) en lugar de la de 1 a 5 de clase: nivel P × I de 1 a 9, bajo 1–2, medio 3–4 (revisión cada 15 días), alto 6–9 (revisión semanal). La sección 3 (narrativa) queda para `K-18`. `K-08` en *En progreso* con nota: falta la parte T6 (`06a`) de `@jangelz-unal` |
| 2026-12-10 | Repo principal (`K-14`, con autorización explícita del usuario para editar `.github/`): `mapa-procesos-flujo-unico.yml` reescrito con los 7 procesos clave de `03a` en cadena (6.4.2 → 6.4.4 → 6.4.5 → 6.4.7 → 6.4.8 → 6.4.9 → 6.4.11), commit `d8fc509`. Ejecutado a mano desde Actions (run `48486753824`, 7/7 jobs `success`); el workflow generó `docs/mapa-procesos.md` (commit `70c7357`). El workflow paralelo no se toca |
| 2026-12-10 | Wiki `04c` (`K-13`, commit `de3369a`): ciclo de vida **incremental con 2 incrementos**. Incremento 1 (beta, mes 3): `[MOD-01]`, `02`, `04`, `05`, `06`, `07`, `08`, 27/36 RF (75 % ≥ 70 % exigido). Incremento 2 (final, mes 6): `[MOD-03]`, `09`, `10`. Cada incremento recorre los 7 procesos clave de `03a` en secuencia (la arquitectura 6.4.4 solo en el Incremento 1), y los estratégicos y de apoyo son transversales. Consecuencias: en la beta no hay cobro (pagos en Inc. 2) ni apelaciones (Inc. 2). Diagrama `wiki/images/04c-ciclo-vida.png`. Decisiones del usuario: modelo incremental (no paralelo, V ni espiral), beta = núcleo + `[MOD-08]`. Implica el workflow de **flujo único** en `K-14`. Se agrega una nota en las tarjetas `K-15` (EDT) y `K-19` (cronograma) del Project #27 |
| 2026-12-10 | Wiki `03a` (`K-11`, commit `e4ebe02`): mapa de procesos con 15 procesos de la 12207:2017. Estratégicos: 6.1.2, 6.3.1, 6.3.2, 6.3.4. Clave: 6.4.2, 6.4.4, 6.4.5, 6.4.7, 6.4.8, 6.4.9, 6.4.11. Apoyo: 6.1.1, 6.3.5, 6.3.8, 6.2.2. Cada uno con justificación y Entradas/Actividades/Salidas/Recursos, más la lista de no seleccionados con su motivo. Diagrama en franjas (`wiki/images/03a-mapa-procesos.png`, con el código Mermaid en la página). Decisiones del usuario: selección compacta, nombres y cláusulas de 2017, texto sin cursiva, se reemplazan las instrucciones de la plantilla. Insumo para `K-13` (`04c`) y `K-14` (workflow con los 7 procesos clave) |
| 2026-12-10 | GitHub Issues (`K-06`): `@saandrader19` crea 8 RF y 3 RNF como sub-issues, asignados a él y en Project #22. `#5 [MOD-04]`: `#55 [RF-29]` programación, `#56 [RF-30]` examen adaptativo, `#57 [RF-31]` autoguardado 5 s, `#58 [RF-32]` temporizador/finalización/cierres, `#65 [RNF-18]` pérdida ≤ 5 s. `#6 [MOD-05]`: `#59 [RF-33]` aviso y cámara, `#60 [RF-34]` bloqueo de pestaña, `#61 [RF-35]` reconocimiento facial y gestos, `#62 [RF-36]` nota 0 al 3.er evento, `#63 [RNF-16]` sobrecarga ≤ 300 ms, `#64 [RNF-17]` confidencialidad. Decisiones del usuario: 8 RF agrupados; «adaptativo» = dificultad adaptativa (empieza en media, sube con acierto y baja con error solo en opción múltiple; las abiertas no cambian el nivel; usa niveles de `RF-21`). Total: 36 RF (meta ≥ 30 cumplida). Siguiente numeración libre: `[RF-37]` y `[RNF-19]` |
| 2026-12-10 | Tablero: se crea el GitHub Project #27 *Kanban Equipo — grupo-27* (privado, vinculado al repo) con las 31 tarjetas como draft items: `Status` Por hacer / En progreso / En revisión / Hecho, campo `Prioridad` y encargados como `Assignees`. Se borra `tablero-kanban.md`: el estado de las tareas vive solo en el Project #27 (nueva regla en la sección 1). El Project #22 calificable no se toca |
| 2026-12-09 | GitHub Issues + `contexto/`: `@sgutierrezbe` crea y vincula como sub-issues sus 8 RF (`#35 [RF-12]`–`#38 [RF-15]` en `#7 [MOD-06]`; `#39 [RF-16]`–`#42 [RF-19]` en `#8 [MOD-07]`) y 2 RNF específicos (`#43 [RNF-13]` ≤ 3 clics en verificación y `#44 [RNF-14]` unicidad de códigos, sin métricas de IA, en `#8 [MOD-07]`); siguiente numeración libre: `[RF-20]` y `[RNF-15]`. Se sincronizan `plan-entrega-1.md`, `tablero-kanban.md`, `guia-procertify.md` y `guia-interactiva-procertify.html` |
| 2026-12-09 | `contexto/`: se agregan al repo principal `guia-interactiva-procertify.html` (versión multi-integrante con filtro para los 4, árbol vivo de los 11 módulos y `PROJECT_STATE` estructurado) y `guia-procertify.md` (con árbol Mermaid visible en GitHub); se añade en `contexto-proyecto.md` la regla para que todo agente actualice ambos archivos al revisar o completar avances |
| 2026-12-08 | GitHub Issues + `contexto/`: `@pdanna632` crea y vincula como sub-issues en Project #22 sus 11 RF consecutivos (`#12 [RF-01]`–`#22 [RF-11]` en `#2 [MOD-01]`, `#10 [MOD-09]`, `#11 [MOD-10]`) y los 12 RNF transversales (`#23 [RNF-01]`–`#34 [RNF-12]` en `#1 [MOD-00]`); se documenta continuar numeración desde `[RF-12]` y `[RNF-13]` |
| 2026-12-08 | GitHub Issues + `contexto/`: se crean los 10 issues padre de módulos `#2 [MOD-01]` a `#11 [MOD-10]` (incluyendo `#11 [MOD-10] Pagos y comisiones (pasarela externa)` asignado a `@pdanna632`), se vinculan todos al Project #22, y se actualizan `plan-entrega-1.md`, `tablero-kanban.md` y `contexto-proyecto.md` con los 10 módulos y el cambio de RNF antifraude (≤ 300 ms, sin métricas de IA) |
| 2026-12-08 | Wiki (`01`, `02c`, `02d`, `02e`, `04b`): se reemplaza el requisito de calidad asociado del antifraude (< 3 % falsos positivos, descartado por indicación del monitor sobre métricas de IA) por sobrecarga ≤ 300 ms manteniendo < 2 s; se corrigen tildes y `ñ` en cursivas de `01`; se depura `02c` a 8 necesidades de negocio (`N-01`–`N-08`) según BABOK v3; se actualiza y completa `02d` (`NI-01`–`NI-44`) remapeada; se completa `02e` (`RI-01`–`RI-06`); y se alinea `04b` (≤ 300 ms, pasarela de pagos como servicio externo en alcance y desarrollo propio fuera de alcance, encuesta a 1 h) |
| 2026-12-08 | Se crea `tablero-kanban.md` (Entrega 1 completa, Martes 8 → Viernes 11 dic, 29 tarjetas `K-01`–`K-29` + `K-00a`/`K-00b`) según decisiones del usuario: Draft items en Project #22 + respaldo en `contexto/`, reparto de `plan-entrega-1.md` con T7-3 conjunto, y tarea prioritaria `K-01` para alinear pagos (y encuesta 1 h vs 2 h) en `04b` |
| 2026-11-29 | Se crea este archivo de contexto a partir del repo, la wiki y el estado de GitHub |
| 2026-11-29 | Nueva regla de trabajo: el asistente no decide por su cuenta y le pregunta al usuario cada decisión (sección 1) |
| 2026-11-29 | `contexto/Clases/` y `contexto/Clases.zip` se agregan a `.gitignore`. Se crea `Clases.zip` para repartirlo a mano. La guía de instalación se actualiza: ya no hace falta `.git/info/exclude` |
| 2026-11-29 | Se crea `guia-instalacion-equipo.md`. Se detecta que `.gitignore` (con `/wiki/`) y `contexto/` no están en GitHub; la guía usa `.git/info/exclude` para no modificar el repo principal |
| 2026-11-29 | Wiki: `01-Extension-Modelo-Verbal` ampliado en cursiva para respaldar N-01–N-18 y NI-01–NI-43 (pagos, consentimiento y privacidad de la cámara, discapacidad auditiva, moderación, analítica, cuentas y permisos, apelación de calificaciones, banco de preguntas, vigencia y registro corto para empresas). Se verificó que el texto no cursivo (original) no cambió |
| 2026-11-29 | Wiki: `02c` +N-17 (calificación objetiva) y N-18 (dispositivos y navegadores); `02d` +NI-27 a NI-43. Todo en cursiva. Para entonces el equipo ya había llevado `02c` hasta N-16 y `02d` hasta NI-26 |
| 2026-11-29 | Se crea `plan-entrega-1.md` (propuesta de reparto para 4 integrantes; pendiente confirmar en la Reunión 1) |
| 2026-11-29 | Se crea `excepciones.md` con EXC-01 (actores: solo con necesidades directas con el software) |
| 2026-11-29 | Se agregan las rúbricas (transcritas) y las clases (convertidas) a Markdown, más `indice-material-curso.md` y el resumen de calificación (sección 1b) |
