# Plan de trabajo — Entrega 1 (PMP + Contrato) · Grupo 27

> Propuesta de reparto para 4 integrantes. Se confirma (o se ajusta) en la Reunión 1.
> Creado: 2026-11-29. Fuentes: [RubricaEntrega1.md](Rubricas/RubricaEntrega1.md),
> [contexto-proyecto.md](contexto-proyecto.md) y [excepciones.md](excepciones.md).

---

## 1. Punto de partida

| Paso | Estado hoy |
|---|---|
| 1 Modelo verbal y extensión | ✅ Hecho (requisito de calidad antifraude actualizado a sobrecarga ≤ 300 ms, manteniendo < 2 s) |
| 2 Actores y necesidades de negocio | ✅ Hecho (`N-01` a `N-08`) |
| 2 Necesidades de interesados | ✅ Hecho (`NI-01` a `NI-44`) |
| 2 Requisitos de interfaz | ✅ Hecho (`RI-01` a `RI-06`) |
| 2 Módulos, RF y RNF (issues) | 🟡 Creados los 11 módulos (`#1 [MOD-00]` a `#11 [MOD-10]`), 19 RF (`#12 [RF-01]`–`#22 [RF-11]` de Danna y `#35 [RF-12]`–`#42 [RF-19]` de Samuel G.) y 14 RNF (`#23 [RNF-01]`–`#34 [RNF-12]` transversales de Danna y `#43 [RNF-13]`–`#44 [RNF-14]` de Samuel G. en `MOD-07`), todos vinculados como sub-issues; faltan RF/RNF de Juan Pablo y Samuel A. (**continuar numeración desde `[RF-20]` y `[RNF-15]`**) |
| 3 a 8 | ⬜ Sin empezar |

## 2. Los ejercicios de *tailoring*: uno por persona

La rúbrica pide que **cada integrante lidere y pueda defender un ejercicio completo de tailoring**
(ISO/IEC/IEEE 12207 + CMMI, con citas textuales y narrativa). Los ejercicios son:

| Ejercicio | Página | Líder |
|---|---|---|
| T5 — Gestión de riesgos | `05a-Intro-Gestion-Riesgos` | **Samuel Andrade** |
| T6 — Estimación, cronograma y presupuesto | `06a-Intro-Estimacion` | **Juan Pablo Angel** |
| T7-1 — Proceso crítico 1 | `07c-Proceso-<Nombre>` | **Danna Perez** |
| T7-2 — Proceso crítico 2 | `07d-Proceso-<Nombre>` | **Samuel Gutierrez** |
| T7-3 — Proceso crítico 3 | `07e-Proceso-<Nombre>` | ⚠️ **Por definir** (ver abajo) |

> ⚠️ **Problema: 5 ejercicios para 4 personas.** La rúbrica está pensada para 5 integrantes, y el Paso 7
> exige **mínimo 3 procesos** aunque el equipo sea de 4. Opciones:
> 1. **(Recomendada) Preguntar al profesor** si, con 4 integrantes, el tercer proceso del Paso 7 puede
>    hacerse en conjunto sin que cuente como el ejercicio de nadie. Si lo acepta, registrarlo en
>    `excepciones.md`.
> 2. Si no hay respuesta a tiempo: lo lidera **Samuel Andrade**, cuyo paquete del Paso 3 termina temprano.
>    Sería la única persona con dos ejercicios.

## 3. Reparto de los demás artefactos

Cada artefacto tiene **un dueño** (coordina y responde por él) y **un revisor** distinto (revisión
cruzada, Paso 8). Los pesos son los del Componente A de la rúbrica.

| Persona | Tailoring | Artefactos de los que es dueño | Peso aprox. |
|---|---|---|---|
| **Danna Perez** | T7-1 | Paso 2 completo: `02d`, `02e`, lista de módulos y coordinación de RF/RNF (12 %) · `07a-Aplicacion-Normativa`: tablas y selección (parte de 12 %) · **Contrato** `08b` (15 %) | ~35 % |
| **Samuel Andrade** | T5 (+ T7-3 si aplica) | Paso 3: `03a`, diagrama del mapa de procesos y workflow de Actions (8 %) · `04c-Modelo-Ciclo-Vida` · **Registro de riesgos** (issues `[RSG]` y vista) (12 %) | ~25 % + T7-3 |
| **Juan Pablo Angel** | T6 | `04b`: objetivos, restricciones, alcance y **EDT** (8 %) · **FPA** (hoja de cálculo) y facilitación del Planning Poker · **PMP** `08a`: consolidación ISO 16326 (15 %) | ~30 % |
| **Samuel Gutierrez** | T7-2 | **Cronograma**: milestones, issues `[ACT]`, PERT, CPM y vista Roadmap · **Presupuesto y curva S** `06b` (parte de 15 %) · Mantener `Home.md`, `_Sidebar.md` y el índice de entregables de `04b` | ~25 % |

### Trabajo que se reparte entre los cuatro

Para que cada uno deje evidencia en el historial, estas tareas no las hace solo el dueño:

- **RF y RNF:** cada persona redacta y crea desde su cuenta los requisitos de sus módulos (propuesta
  abajo). Danna coordina la numeración, revisa la consistencia y escribe los RNF transversales.
- **Riesgos:** los cuatro proponen riesgos en la Reunión 3. Cada riesgo se asigna (Assignee) a quien
  mejor lo conoce. Samuel Andrade consolida el registro.
- **Planning Poker:** es una técnica grupal, así que juegan los cuatro.
- **PMP:** Juan Pablo arma la estructura y consolida, y cada dueño redacta el resumen de las secciones de
  la ISO 16326 que cubren sus artefactos.

### Módulos creados (`#1` a `#11`) y reparto de RF (meta: ≥ 30 RF)

| Issue / Módulo | Dueño de sus RF | Actor principal |
|---|---|---|
| `#1 [MOD-00]` Transversal (RNF globales) | Danna (`@pdanna632`) — ✅ `#23 [RNF-01]` a `#34 [RNF-12]` | Todos |
| `#2 [MOD-01]` Usuarios, registro y autenticación (2FA) | Danna (`@pdanna632`) — ✅ `#12 [RF-01]` a `#15 [RF-04]` | Todos |
| `#3 [MOD-02]` Gestión de certificaciones y exámenes | Juan Pablo (`@jangelz-unal`) | Organismo de certificación |
| `#4 [MOD-03]` Material de estudio | Juan Pablo (`@jangelz-unal`) | Institución educativa |
| `#5 [MOD-04]` Programación y presentación del examen (temporizador, autoguardado) | Samuel A. (`@saandrader19`) | Candidato |
| `#6 [MOD-05]` Sistema antifraude (cámara, gestos, bloqueo de pestaña, sobrecarga ≤ 300 ms) | Samuel A. (`@saandrader19`) | Candidato / Administrador |
| `#7 [MOD-06]` Calificación y resultados (opción múltiple + IA para preguntas abiertas) | Samuel G. (`@sgutierrezbe`) — ✅ `#35 [RF-12]` a `#38 [RF-15]` | Candidato / Organismo |
| `#8 [MOD-07]` Certificados y verificación (QR y código) | Samuel G. (`@sgutierrezbe`) — ✅ `#39 [RF-16]` a `#42 [RF-19]` y `#43 [RNF-13]`–`#44 [RNF-14]` | Empresa externa |
| `#9 [MOD-08]` Panel de administración y reportes | Juan Pablo (`@jangelz-unal`) | Administrador |
| `#10 [MOD-09]` Soporte, reportes técnicos y apelaciones | Danna (`@pdanna632`) — ✅ `#16 [RF-05]` a `#19 [RF-08]` | Candidato / Administrador |
| `#11 [MOD-10]` Pagos y comisiones (pasarela externa) | Danna (`@pdanna632`) — ✅ `#20 [RF-09]` a `#22 [RF-11]` | Candidato / Organismo / Institución |

> **Numeración actual:** ya están ocupados `[RF-01]` a `[RF-19]` (`#12`–`#22`, `#35`–`#42`) y `[RNF-01]` a `[RNF-14]` (`#23`–`#34`, `#43`–`#44`). Juan Pablo y Samuel A. deben continuar desde **`[RF-20]`** y **`[RNF-15]`** (revisando `gh issue list` antes de crear para no repetir códigos).

Unos 3–4 RF por módulo dan más de 30. Recordar **EXC-01**: el "Como `<rol>`" de cada historia solo puede
ser uno de los 5 actores directos.

### Revisión cruzada (rotación)

| Revisa → | los artefactos de |
|---|---|
| Danna | Samuel Andrade (mapa de procesos, ciclo de vida, riesgos, T5) |
| Samuel Andrade | Juan Pablo (alcance, EDT, FPA, T6, PMP) |
| Juan Pablo | Samuel Gutierrez (cronograma, presupuesto, T7-2) |
| Samuel Gutierrez | Danna (requisitos, `07a`, T7-1, contrato) |

La evidencia queda como **comentario en el issue** o como **commit de verificación en la wiki**
(mensaje del tipo `Revisión: 04b-Declaracion-Alcance — sin observaciones` o con los cambios). Ese
criterio separa "Sobresaliente" de "Excelente".

## 4. Qué va en serie y qué en paralelo

### La cadena en serie (ruta crítica del trabajo)

Estos pasos dependen uno del anterior. Si uno se atrasa, se atrasa todo:

```
Línea base de requisitos (P2)
  → Alcance (04b) + Mapa de procesos (03a)
    → Modelo de ciclo de vida (04c)
      → EDT (04b)
        → Estimación FPA + Planning Poker (P6)
          → Cronograma PERT/CPM → ruta crítica
            → Presupuesto y curva S
              → Selección de procesos críticos (07a)
                → Caracterización de los procesos (07c/d/e)
                  → PMP consolidado → revisión cruzada → entrega
```

```mermaid
flowchart LR
  REQ[P2 Requisitos<br/>línea base] --> ALC[04b Alcance]
  REQ --> MAP[03a Mapa de procesos]
  MAP --> CV[04c Ciclo de vida]
  ALC --> EDT[04b EDT]
  CV --> EDT
  REQ --> FPA[P6 FPA + Planning Poker]
  EDT --> CRO[P6 Cronograma<br/>PERT + CPM]
  FPA --> CRO
  CRO --> PRE[06b Presupuesto<br/>curva S]
  ALC --> RSG[P5 Registro de riesgos]
  REQ --> SEL[07a Selección<br/>procesos críticos]
  RSG --> SEL
  CRO --> SEL
  SEL --> T7[07c/d/e Caracterización]
  RSG --> CON[08b Contrato]
  PRE --> CON
  T7 --> PMP[08a PMP]
  CON --> PMP
  PMP --> REV[Revisión cruzada<br/>y entrega]
```

### Lo que se puede adelantar en paralelo desde el día 1

Estas partes **no dependen de los datos del proyecto** y se pueden empezar ya:

| Tarea | Quién | Por qué no tiene que esperar |
|---|---|---|
| Tablas normativas de T5 y T6: elegir y **citar textualmente** las cláusulas de 12207 (6.3.4 Gestión de riesgos; 6.3.1/6.3.2 Planificación, evaluación y control) y CMMI (RSKM, PP, PMC) | Samuel A., Juan Pablo | La selección de cláusulas depende del proceso, no del proyecto. La narrativa se escribe después |
| Estudiar 12207 y CMMI para los procesos candidatos del Paso 7 | Danna, Samuel G. | Se puede dejar una **selección provisional** en la Reunión 2 y avanzar las tablas |
| Estructura de la **ISO 16326**: identificar sus secciones y armar el esqueleto de `08a` | Juan Pablo | Solo requiere leer la norma |
| Estructura del **contrato** según la clase de procesos de acuerdo | Danna | La forma es fija; las cláusulas se adaptan al final |
| Plantillas de hoja de cálculo para PERT/CPM y curva S | Samuel G. | No necesita datos para montarse |
| RF y RNF por módulo | Los 4 | Cada módulo es independiente |
| `02d` y `02e` | Danna | Ya hay base en `02b` y `02c` |
| Pasos 3 y 4 (alcance): la rúbrica pide hacerlos en paralelo | Samuel A. y Juan Pablo | Se alimentan mutuamente y se cierran juntos en la Reunión 2 |

### Lo que se hace en paralelo más adelante

- **Registro de riesgos** (Samuel A.) en paralelo con **FPA** (Juan Pablo), una vez definido el alcance.
- **Workflow de Actions** del mapa de procesos (Samuel A.) en paralelo con la **EDT** (Juan Pablo).
- **Caracterizaciones del Paso 7** (las tres a la vez) en paralelo con el **contrato** (Danna, que también
  hace T7-1: empezar el contrato apenas haya presupuesto).
- **Narrativas** de T5 y T6 en cuanto estén el registro de riesgos y el cronograma.

## 5. Fases y reuniones

Sin fecha de entrega confirmada, las fases van en orden relativo. Cuando se conozca la fecha, ponerle una
fecha límite a cada reunión.

### Reunión 1 — Arranque (los 4, ~1 h) · Antes de empezar

- Confirmar este reparto y llenar la tabla de tailoring de `Home.md`.
- Decidir cómo resolver T7-3 y quién escribe al profesor.
- Cerrar la **lista de módulos** y el reparto de RF.
- Acordar convenciones: IDs `N-1…N-9` (hoy `02d` usa `N-01`), prefijos de los issues, mensajes de
  commit en la wiki y el formato de los comentarios de revisión.
- Recordar: **cada quien crea sus issues y edita sus páginas desde su propia cuenta**.

**→ Fase 1 (en paralelo):** RF/RNF por módulo · `02d`, `02e` · tablas normativas de T5 y T6 · esqueleto
16326 · estructura del contrato · borrador de `03a` y del alcance.

### Reunión 2 — Línea base y modelo del proyecto (los 4, ~1,5 h)

- **Aprobar la línea base de requisitos:** revisión de consistencia (requisitos sin origen, necesidades
  sin requisito, contradicciones). Desde aquí, cambiar un requisito exige comentarlo en su issue.
- Validar el mapa de procesos (estratégicos, de apoyo y clave) y **elegir el modelo de ciclo de vida**.
  Eso define qué workflow se usa: flujo único o paralelo.
- Cerrar qué entra y qué no entra en el alcance.
- **Selección provisional** de los 3 procesos críticos del Paso 7, para que los líderes de T7 avancen
  sus tablas normativas.

**→ Fase 2:** EDT (en serie después de la Reunión 2) · FPA · registro de riesgos · workflow de Actions
· `04c`.

### Reunión 3 — Estimación y riesgos (los 4, ~2 h)

- **Sesión de Planning Poker** con los cuatro sobre los RF. Guardar los resultados en la hoja.
- Comparar con el resultado del FPA y explicar las diferencias.
- **Lluvia de riesgos:** cada uno trae 3 o 4 riesgos propios del dominio (fraude, falsos positivos del
  antifraude, dependencia de las API de IA, protección de datos, carga en horas de examen…). Se asignan
  responsables.
- Definir los **hitos (milestones)** a partir de la EDT.

**→ Fase 3 (en serie):** actividades, PERT, CPM y **ruta crítica** → presupuesto con reservas y curva S.
En paralelo: narrativas de T5 y T6, tablas de `07a`.

### Reunión 4 — Procesos críticos (los 4, ~1 h)

- Revisar las tres tablas de `07a` (procesos frente a RNF, riesgos y ruta crítica) y **confirmar los 3
  procesos críticos** (principio de Pareto).
- Repasar cómo encaja cada tailoring con los demás, para que no se contradigan.

**→ Fase 4 (en paralelo):** caracterizaciones del Paso 7 (citas textuales y narrativa) · contrato ·
secciones del PMP.

### Reunión 5 — Consolidación y ensayo (los 4, ~2 h) · Antes de entregar

- Cerrar la **revisión cruzada**: todos los comentarios atendidos y con evidencia en el repositorio.
- Revisar el PMP completo: cubre cada sección de la 16326, **declara las brechas** y no es una lista de
  enlaces.
- Revisar que el contrato use los riesgos, entregables y penalizaciones reales del proyecto.
- **Simulacro de sustentación** con preguntas cruzadas: cada uno pregunta sobre lo que **no** hizo.
- Marcar ✅ en `Home.md` y verificar que todas las páginas nuevas estén en `_Sidebar.md` y en el índice
  de `04b`.

## 6. Reglas para que cuente como evidencia

- Cada uno trabaja **desde su cuenta**: issues, comentarios y ediciones de la wiki.
- Las decisiones de las reuniones se dejan por escrito: en un comentario en el issue que corresponda o
  en el historial de la página.
- Nada se sobrescribe sin explicarlo después de la línea base (GP 2.6): los cambios van con un
  comentario que diga por qué.
- Ninguna página o issue queda con un solo autor: el revisor siempre deja rastro.

## 7. Pendientes que este plan no resuelve

- [ ] **Fecha de entrega** de la Entrega 1, para fechar las reuniones.
- [ ] Respuesta del profesor sobre **T7-3** con 4 integrantes.
- [ ] El Paso 3 exige modificar y ejecutar un **workflow en `.github/workflows/`** del repo principal, y el
      workflow escribe `docs/mapa-procesos.md`. Es una excepción a la regla de "solo se modifica la
      wiki" que hay que aceptar explícitamente.
- [ ] Recordar que la Entrega 2 se construye sobre esto: cada líder de T7 tendrá después la página de
      KPI de su proceso (`E2-03b/c/d-KPI-…`).
