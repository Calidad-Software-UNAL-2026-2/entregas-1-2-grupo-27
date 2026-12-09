# Tablero Kanban — Entrega 1 (PMP + Contrato) · Grupo 27

> **Meta:** Entrega 1 completa, revisada y ensayada para el **viernes 11 de diciembre de 2026**.
> **Ventana de trabajo:** Martes 8 dic → Viernes 11 dic 2026 (4 días).
> **Fuentes:** [RubricaEntrega1.md](Rubricas/RubricaEntrega1.md), [contexto-proyecto.md](contexto-proyecto.md), [plan-entrega-1.md](plan-entrega-1.md) y [excepciones.md](excepciones.md).
> **Sincronización con GitHub:** estas tarjetas se reflejan como **Draft items** en el GitHub Project #22 (`Calidad-Software-UNAL-2026-2/22`) en una vista Board propia (*Kanban Equipo*), sin contaminar la pestaña *Issues* ni las 4 vistas calificables.

---

## 1. Equipo y rotación de revisión cruzada

| Integrante | Usuario GitHub | Bloques principales | Revisa el trabajo de |
|---|---|---|---|
| **Danna Perez** | `@pdanna632` | Paso 2 (`02e`, `[MOD]`, coordinación RF/RNF) · `07a` · T7-1 (`07c`) · Contrato (`08b`) | `@saandrader19` |
| **Samuel Andrade** | `@saandrader19` | Paso 3 (`03a`, diagrama, Actions) · `04c` · T5 (`05a`) · Riesgos (`[RSG]`) · coordina T7-3 | `@jangelz-unal` |
| **Juan Pablo Angel** | `@jangelz-unal` | Paso 4 (`04b`, EDT) · T6 (`06a`) · FPA + Planning Poker · PMP (`08a`) | `@sgutierrezbe` |
| **Samuel Gutierrez** | `@sgutierrezbe` | Cronograma (Milestones, `[ACT]`, PERT/CPM, Roadmap) · Presupuesto/Curva S (`06b`) · T7-2 (`07d`) · `Home`/`_Sidebar`/auditoría | `@pdanna632` |

> **Regla de evidencia (rúbrica §1.4):** cada integrante crea y edita sus propios entregables desde su cuenta de GitHub. Las revisiones cruzadas (`K-27`) deben dejar rastro explícito en GitHub (comentarios en issues y commits de verificación en la wiki).

---

## 2. Vista Kanban (estado actual: 2026-12-09)

| 📋 Por hacer | 🔄 En progreso | 👀 En revisión | ✅ Hecho |
|---|---|---|---|
| **Pendientes de Día 1**<br>• `K-01` 🔴 Reunión 1: arranque, reparto en `Home.md` y T7-3 *(Todos — pagos ya resuelto)*<br>• `K-05` RF/RNF `[MOD-02]` (`#3`), `[MOD-03]` (`#4`), `[MOD-08]` (`#9`) *(`@jangelz-unal` · seguir desde `[RF-20]` / `[RNF-15]`)*<br>• `K-06` RF/RNF `[MOD-04]` (`#5`), `[MOD-05]` (`#6`) *(`@saandrader19` · seguir desde `[RF-20]` / `[RNF-15]`)*<br>• `K-08` ⚡ Adelanto citas normativas T5 y T6 *(`@saandrader19`, `@jangelz-unal`)*<br>• `K-09` ⚡ Plantillas PERT/Curva S, esqueleto 16326 y contrato *(`@sgutierrezbe`, `@jangelz-unal`, `@pdanna632`)*<br><br>**Miércoles 9 dic (hoy)**<br>• `K-11` Paso 3: `03a` Mapa de procesos + diagrama *(`@saandrader19`)*<br>• `K-12` 🔴 Reunión 2: línea base P2, ciclo de vida y P7 prov. *(Todos)*<br>• `K-13` Paso 4.3: `04c` Ciclo de vida + diagrama *(`@saandrader19`)*<br>• `K-14` Paso 3.3: GitHub Actions → `docs/mapa-procesos.md` *(`@saandrader19`)*<br>• `K-15` 🔴 Paso 4.2: Diagrama EDT/WBS en `04b` *(`@jangelz-unal`)*<br>• `K-16` Paso 6.2a: Hoja de cálculo FPA *(`@jangelz-unal`)*<br>• `K-17` 🔴 Reunión 3: Planning Poker, riesgos e hitos *(Todos)*<br><br>**Jueves 10 dic**<br>• `K-18` Paso 5: Issues `[RSG-XX]` + cierre `05a` *(`@saandrader19` + Todos)*<br>• `K-19` 🔴 Paso 6: Milestones, `[ACT-XX]` PERT/CPM, Roadmap y cierre `06a` *(`@sgutierrezbe`, `@jangelz-unal`)*<br>• `K-20` Paso 6.4: Presupuesto, reservas y Curva S (`06b`) *(`@sgutierrezbe`)*<br>• `K-21` 🔴 Paso 7.1: `07a` 3 tablas + Reunión 4 Pareto *(`@pdanna632` + Todos)*<br>• `K-22` Paso 7: Proceso crítico 1 (`07c`, T7-1) *(`@pdanna632`)*<br>• `K-23` Paso 7: Proceso crítico 2 (`07d`, T7-2) *(`@sgutierrezbe`)*<br>• `K-24` Paso 7: Proceso crítico 3 (`07e`, T7-3 conjunto) *(Todos · coord. `@saandrader19`)*<br><br>**Viernes 11 dic**<br>• `K-25` Paso 8.3: Contrato (`08b`) *(`@pdanna632`)*<br>• `K-26` 🔴 Paso 8.2: PMP ISO 16326 (`08a`) *(`@jangelz-unal` + Todos)*<br>• `K-27` 🔴 Paso 8.1: Revisión cruzada en GitHub *(Todos)*<br>• `K-28` Cierre de `Home.md`, `_Sidebar.md`, índice `04b` y auditoría *(`@sgutierrezbe`)*<br>• `K-29` Reunión 5: Simulacro de sustentación *(Todos)* | • `K-10` Paso 4.1: `04b-Declaracion-Alcance` *(`@jangelz-unal` — pagos externos, encuesta 1 h y sobrecarga ≤300 ms ya alineados; falta validar consistencia final con RF/RNF)* | *(vacío)* | • `K-00a` Paso 1: `01-Extension-Modelo-Verbal` *(requisito antifraude actualizado a ≤300 ms, tildes/ñ corregidas en cursivas)*<br>• `K-00b` Pasos 2.1–2.3: `02b` (5 actores, EXC-01), `02c` (`N-01`–`N-08`), `02d` (`NI-01`–`NI-44`)<br>• `K-02` Paso 2.5: `02e-Requisitos-Interfaz` (`RI-01`–`RI-06`) *(`@pdanna632`)*<br>• `K-03` Módulos padre `#2 [MOD-01]` a `#11 [MOD-10]` creados y en Project #22 *(`@pdanna632`)*<br>• `K-04` RF `#12 [RF-01]`–`#22 [RF-11]` (`MOD-01`, `MOD-09`, `MOD-10`) + RNF `#23 [RNF-01]`–`#34 [RNF-12]` (`MOD-00`) creados y vinculados como sub-issues *(`@pdanna632`)*<br>• `K-07` RF `#35 [RF-12]`–`#38 [RF-15]` (`MOD-06`), `#39 [RF-16]`–`#42 [RF-19]` y RNF `#43 [RNF-13]`–`#44 [RNF-14]` (`MOD-07`) creados y vinculados como sub-issues *(`@sgutierrezbe` · verificar vínculo al Project #22)* |

> Leyenda: 🔴 = en ruta crítica o bloqueante del equipo · ⚡ = adelantable en paralelo desde hoy sin esperar dependencias.

---

## 3. Grafo de dependencias y ruta crítica

```mermaid
flowchart TD
    K01["K-01 · Mar 14:00<br/>Reunión 1: Arranque y pagos"] --> K02["K-02 · Mar noche<br/>02e Interfaces"]
    K01 --> K03["K-03 · Mar 16:00<br/>Crear MOD-01 a MOD-09"]
    K01 --> K10["K-10 · Mié 11:00<br/>Alinear 04b Alcance"]

    K03 --> K04["K-04 · Mar noche<br/>RF MOD-01/09 + RNF MOD-00"]
    K03 --> K05["K-05 · Mar noche<br/>RF MOD-02/03/08"]
    K03 --> K06["K-06 · Mar noche<br/>RF MOD-04/05"]
    K03 --> K07["K-07 · Mar noche<br/>RF MOD-06/07"]

    K04 & K05 & K06 & K07 --> K10
    K04 & K05 & K06 & K07 --> K11["K-11 · Mié 13:00<br/>03a Mapa de procesos"]
    K10 --> K11

    K02 & K10 & K11 --> K12["K-12 · Mié 14:00<br/>Reunión 2: Línea base P2 y ciclo de vida"]

    K12 --> K13["K-13 · Mié 16:00<br/>04c Ciclo de vida + diagrama"]
    K12 --> K16["K-16 · Mié noche<br/>FPA hoja de cálculo"]
    K13 --> K14["K-14 · Mié noche<br/>Actions: docs/mapa-procesos.md"]
    K13 --> K15["K-15 · Mié 17:30<br/>EDT/WBS en 04b"]

    K15 & K16 --> K17["K-17 · Mié noche / Jue 09:00<br/>Reunión 3: Planning Poker, riesgos e hitos"]

    K08["K-08 · Paralelo desde Mar<br/>Citas 12207/CMMI de T5 y T6"] --> K18["K-18 · Jue 12:00<br/>Issues RSG + cierre 05a"]
    K17 --> K18
    K08 & K09["K-09 · Paralelo desde Mar<br/>Plantillas PERT/16326/Contrato"] & K17 --> K19["K-19 · Jue 13:00<br/>Cronograma PERT/CPM, Roadmap y 06a"]

    K18 & K19 --> K20["K-20 · Jue 16:00<br/>06b Presupuesto y Curva S"]
    K11 & K18 & K19 --> K21["K-21 · Jue 15:00<br/>07a Selección 3 procesos + Reunión 4"]

    K21 --> K22["K-22 · Jue noche<br/>07c Proceso 1 - T7-1"]
    K21 --> K23["K-23 · Jue noche<br/>07d Proceso 2 - T7-2"]
    K21 --> K24["K-24 · Jue noche<br/>07e Proceso 3 - T7-3 conjunto"]

    K09 & K18 & K20 --> K25["K-25 · Vie 12:00<br/>08b Contrato adaptado"]
    K09 & K20 & K22 & K23 & K24 & K25 --> K26["K-26 · Vie 14:00<br/>08a PMP ISO 16326"]

    K14 & K26 --> K27["K-27 · Vie 16:30<br/>Revisión cruzada en GitHub"]
    K27 --> K28["K-28 · Vie 18:00<br/>Índices, Home, Sidebar y auditoría"]
    K28 --> K29["K-29 · Vie noche<br/>Reunión 5: Simulacro sustentación"]
```

**Ruta crítica de estos 4 días:**
`K-01 → K-03 → K-04..K-07 → K-10/K-11 → K-12 → K-13 → K-15 → K-17 → K-19 → K-21 → K-22..K-24 → K-26 → K-27 → K-28 → K-29`

> Cualquier atraso en esa cadena empuja el cierre del viernes. Por eso **`K-08` y `K-09` arrancan hoy en paralelo**, y los RF (`K-04`–`K-07`) deben quedar creados **hoy martes en la noche**.

---

## 4. Plan de ejecución día por día (Martes 8 → Viernes 11)

### Día 1 — Martes 8 de diciembre (Arranque + Paso 2 completo + adelantos)
| Meta del día | Tarjetas | Responsables | Hora límite |
|---|---|---|---|
| Alinear pagos, reparto, `Home.md` y módulos | `K-01` | Todos (coord. `@sgutierrezbe`) | 14:00 |
| Crear issues padres `[MOD-01]` a `[MOD-09]` | `K-03` | `@pdanna632` | 16:00 |
| Cerrar `02e-Requisitos-Interfaz` y los ≥30 RF + RNF como sub-issues | `K-02`, `K-04`, `K-05`, `K-06`, `K-07` | Todos (cada quien sus módulos) | 22:00 |
| Adelantar citas textuales T5/T6 y plantillas (PERT, 16326, contrato) | `K-08`, `K-09` | `@saandrader19`, `@jangelz-unal`, `@sgutierrezbe`, `@pdanna632` | 22:00 (cierre máx. Mié 12:00) |

### Día 2 — Miércoles 9 de diciembre (Línea base P2 + Pasos 3 y 4 + FPA + Planning Poker)
| Meta del día | Tarjetas | Responsables | Hora límite |
|---|---|---|---|
| Alinear `04b` (pagos + encuesta 1 h) y completar `03a` + diagrama | `K-10`, `K-11` | `@jangelz-unal`, `@saandrader19` | 13:00 |
| Reunión 2: aprobar línea base P2, elegir ciclo de vida y P7 provisional | `K-12` | Todos (coord. `@pdanna632`) | 14:00 |
| Documentar `04c` + diagrama y elaborar diagrama EDT en `04b` | `K-13`, `K-15` | `@saandrader19`, `@jangelz-unal` | 17:30 |
| Ejecutar workflow Actions (`docs/mapa-procesos.md`) y calcular FPA | `K-14`, `K-16` | `@saandrader19`, `@jangelz-unal` | 20:00 |
| Reunión 3: Planning Poker grupal, lluvia de riesgos e hitos | `K-17` | Todos | 21:30 *(máx. Jue 09:00)* |

### Día 3 — Jueves 10 de diciembre (Pasos 5, 6 y 7 completos)
| Meta del día | Tarjetas | Responsables | Hora límite |
|---|---|---|---|
| Consolidar `[RSG-XX]` + `05a`, y cerrar Milestones + `[ACT-XX]` PERT/CPM + Roadmap + `06a` | `K-18`, `K-19` | `@saandrader19`, `@sgutierrezbe`, `@jangelz-unal` | 13:00 |
| Seleccionar 3 procesos críticos en `07a` (Reunión 4 exprés, 30 min) | `K-21` | `@pdanna632` + Todos | 15:00 |
| Presupuesto con reservas y Curva S (`06b`) | `K-20` | `@sgutierrezbe` | 16:00 |
| Redactar las 3 caracterizaciones de Paso 7 (`07c`, `07d`, `07e`) con citas textuales | `K-22`, `K-23`, `K-24` | `@pdanna632`, `@sgutierrezbe`, Todos (coord. `@saandrader19`) | 22:00 |

### Día 4 — Viernes 11 de diciembre (Paso 8 + Revisión cruzada + Auditoría + Simulacro)
| Meta del día | Tarjetas | Responsables | Hora límite |
|---|---|---|---|
| Redactar contrato adaptado al dominio y riesgos (`08b`) | `K-25` | `@pdanna632` | 12:00 |
| Consolidar PMP narrativo ISO 16326 con brechas declaradas (`08a`) | `K-26` | `@jangelz-unal` + aportes de los 4 | 14:00 |
| Completar revisión cruzada con comentarios en issues y commits en wiki | `K-27` | Todos (rotación tabla §1) | 16:30 |
| Cerrar `Home.md`, `_Sidebar.md`, índice `04b` y auditoría de consistencia | `K-28` | `@sgutierrezbe` | 18:00 |
| Reunión 5: simulacro de sustentación con preguntas cruzadas | `K-29` | Todos | 20:00 |

---

## 5. Detalle de tarjetas (especificación lista para GitHub Project #22)

### K-01 · Reunión 1: Arranque, decisión de pagos, reparto en `Home.md` y entorno
- **Estado:** `Por hacer` · **Prioridad:** 🔴 Crítica / Bloqueante · **Límite:** Martes 8 dic — 14:00
- **Paso rúbrica:** Preparación / Pasos 1–2–4
- **Encargado:** Todos (`@sgutierrezbe` coordina) · **Revisor:** Todos
- **Prerrequisitos:** Ninguno · **Desbloquea:** `K-02`, `K-03`, `K-10`
- **Checklist:**
  - [ ] **Decidir alcance de pasarela de pagos** y resolver contradicción entre `04b` (fuera de alcance) vs `01`, `02c` (`N-16`) y `02d` (`NI-20`, `NI-21`).
  - [ ] Confirmar el reparto de `plan-entrega-1.md` y llenar la tabla de *tailoring* en `wiki/Home.md` con los usuarios `@pdanna632`, `@saandrader19`, `@jangelz-unal`, `@sgutierrezbe`.
  - [ ] Definir quién le escribe hoy al profesor sobre **T7-3** con 4 integrantes (trabajo conjunto vs. líder individual).
  - [ ] Confirmar la lista de módulos (`[MOD-00]` a `[MOD-09]`, más pagos si entra) y convenciones de commits/revisiones.
  - [ ] Confirmar que los 4 tienen `wiki/` clonada, `gh auth refresh -s project` y `contexto/Clases/`.

### K-02 · Paso 2.5 — Requisitos de interfaz (`02e-Requisitos-Interfaz`)
- **Estado:** ✅ `Hecho` · **Límite:** Martes 8 dic — 22:00
- **Paso rúbrica:** Paso 2.5 (12 % junto con RF/RNF)
- **Encargado:** `@pdanna632` · **Revisor:** `@sgutierrezbe`
- **Prerrequisitos:** `K-01` · **Desbloquea:** `K-12`
- **Checklist:**
  - [x] Documentar en `wiki/02e-Requisitos-Interfaz.md` las 6 interfaces externas (`RI-01` a `RI-06`): API de IA (respuestas abiertas >70 %), agente externo antifraude, pasarela de pagos externa, servicio 2FA, servicio de correo/notificaciones e interfaz de cámara/navegador.
  - [x] Verificar cumplimiento de `EXC-01`: los proveedores externos van aquí, no en `02b-Actores`.
  - [x] Hacer commit y push en `wiki/` desde la cuenta `@pdanna632` (`8e79482`).

### K-03 · Paso 2.4 — Crear issues padres de módulos `[MOD-01]` a `[MOD-10]`
- **Estado:** ✅ `Hecho` · **Prioridad:** 🔴 Bloqueante · **Límite:** Martes 8 dic — 16:00
- **Paso rúbrica:** Paso 2.4
- **Encargado:** `@pdanna632` · **Revisor:** `@sgutierrezbe`
- **Prerrequisitos:** `K-01` · **Desbloquea:** `K-04`, `K-05`, `K-06`, `K-07`
- **Checklist:**
  - [x] Crear en GitHub Issues (label `tipo:modulo`) los **10 módulos**: `#2 [MOD-01]` Usuarios/2FA, `#3 [MOD-02]` Certificaciones y exámenes, `#4 [MOD-03]` Material de estudio, `#5 [MOD-04]` Programación y presentación de examen, `#6 [MOD-05]` Sistema antifraude, `#7 [MOD-06]` Calificación y resultados, `#8 [MOD-07]` Certificados y verificación (QR y código), `#9 [MOD-08]` Panel de administración y reportes, `#10 [MOD-09]` Soporte, reportes técnicos y apelaciones, `#11 [MOD-10]` Pagos y comisiones (pasarela externa).
  - [x] Confirmar que todos queden en Project #22 junto a `#1 [MOD-00] Transversal`.

### K-04 · Paso 2.4 — RF de `[MOD-01]`, `[MOD-09]` y `[MOD-10]` + RNF transversales (`[MOD-00]`)
- **Estado:** ✅ `Hecho` · **Límite:** Martes 8 dic — 22:00
- **Paso rúbrica:** Paso 2.4 (meta global ≥ 30 RF)
- **Encargado:** `@pdanna632` · **Revisor:** `@sgutierrezbe`
- **Prerrequisitos:** `K-03` · **Desbloquea:** `K-10`, `K-11`, `K-12`
- **Checklist:**
  - [x] Crear desde `@pdanna632` los 11 RF consecutivos (`#12 [RF-01]` a `#15 [RF-04]` en `#2 [MOD-01]`, `#16 [RF-05]` a `#19 [RF-08]` en `#10 [MOD-09]`, `#20 [RF-09]` a `#22 [RF-11]` en `#11 [MOD-10]`) y asociarlos como sub-issues.
  - [x] Crear los 12 RNF transversales (`#23 [RNF-01]` a `#34 [RNF-12]`) bajo `#1 [MOD-00]` (carga ≤2 s, escalabilidad, disponibilidad 99.9 %, MTBF ≥1000 h / MTTR <43 min, TLS 1.3, 2FA, SUS ≥80, éxito tareas >80 %, satisfacción ≥85 % tras 1 h, WCAG AA + texto auditivo, compatibilidad Chromium/Firefox/Safari, complejidad ciclomática ≤12).
  - [x] Verificar que los 34 ítems queden en Project #22 agrupados bajo su padre sin huérfanos (**los demás integrantes siguen desde `[RF-12]` y `[RNF-13]`**).

### K-05 · Paso 2.4 — RF y RNF de `[MOD-02]`, `[MOD-03]` y `[MOD-08]`
- **Estado:** `Por hacer` · **Límite:** Martes 8 dic — 22:00
- **Paso rúbrica:** Paso 2.4
- **Encargado:** `@jangelz-unal` · **Revisor:** `@saandrader19`
- **Prerrequisitos:** `K-03` · **Desbloquea:** `K-10`, `K-11`, `K-12`
- **Checklist:**
  - [ ] Crear desde `@jangelz-unal` 9–12 RF (3–4 por módulo, historia de usuario + criterios de aceptación, `EXC-01`): gestión de certificaciones/banco aleatorio de preguntas/vigencia (`#3 [MOD-02]`), carga de material educativo <100 MB (`#4 [MOD-03]`), panel administrativo, moderación de contenido, validación de instituciones/organismos y analítica (`#9 [MOD-08]`).
  - [ ] Crear RNF específicos de estos módulos (límite 100 MB, flujo ≤5 clics si aplica) y vincular cada issue como sub-issue de su módulo padre.

### K-06 · Paso 2.4 — RF y RNF de `[MOD-04]` y `[MOD-05]`
- **Estado:** `Por hacer` · **Límite:** Martes 8 dic — 22:00
- **Paso rúbrica:** Paso 2.4
- **Encargado:** `@saandrader19` · **Revisor:** `@pdanna632`
- **Prerrequisitos:** `K-03` · **Desbloquea:** `K-10`, `K-11`, `K-12`
- **Checklist:**
  - [ ] Crear desde `@saandrader19` 8–10 RF (historia de usuario + criterios de aceptación, `EXC-01`): programación de fecha, examen adaptativo (opción múltiple y abiertas), temporizador, autoguardado cada 5 s y envío ante caída de red (`#5 [MOD-04]`); consentimiento de monitoreo, acceso a cámara, bloqueo de pestaña/ventana, gestos aleatorios cada 10–30 min, 3 acciones fraudulentas → cierre con nota 0 (`#6 [MOD-05]`).
  - [ ] Crear RNF específicos (**sobrecarga del sistema antifraude ≤ 300 ms** en carga inicial y transición entre preguntas manteniendo < 2 s — **NO** usar falsos positivos de IA, descartado por el monitor —, y confidencialidad de grabaciones/registros biométricos) y vincular como sub-issues.

### K-07 · Paso 2.4 — RF y RNF de `[MOD-06]` y `[MOD-07]`
- **Estado:** `Hecho` *(2026-12-09 · `#35 [RF-12]`–`#42 [RF-19]` y `#43 [RNF-13]`–`#44 [RNF-14]`)* · **Límite:** Martes 8 dic — 22:00
- **Paso rúbrica:** Paso 2.4
- **Encargado:** `@sgutierrezbe` · **Revisor:** `@jangelz-unal`
- **Prerrequisitos:** `K-03` · **Desbloquea:** `K-10`, `K-11`, `K-12`
- **Checklist:**
  - [x] Crear desde `@sgutierrezbe` 8 RF (historia de usuario + criterios de aceptación, `EXC-01`): `#35 [RF-12]` a `#38 [RF-15]` bajo `#7 [MOD-06]` y `#39 [RF-16]` a `#42 [RF-19]` bajo `#8 [MOD-07]` (registro corto de empresa ya cubierto en `#12 [RF-01]`).
  - [x] Crear 2 RNF específicos sin métricas de IA (`#43 [RNF-13]` ≤ 3 clics en verificación y `#44 [RNF-14]` unicidad e integridad de códigos) y vincular todos los 10 issues como sub-issues de `#7 [MOD-06]` y `#8 [MOD-07]`. *(Nota: verificar/agregar `#35`–`#44` al Project #22 tras `gh auth refresh -s project` o desde la interfaz web).*

### K-08 · Adelanto normativo: tablas con citas textuales de T5 (`05a`) y T6 (`06a`)
- **Estado:** `Por hacer` · **Tipo:** ⚡ Paralelo desde hoy · **Límite:** Miércoles 9 dic — 12:00
- **Paso rúbrica:** Pasos 5.1 y 6.1 (citas textuales obligatorias)
- **Encargado:** `@saandrader19` (T5 en `05a`) y `@jangelz-unal` (T6 en `06a`) · **Revisor:** `@pdanna632` / `@saandrader19`
- **Prerrequisitos:** Ninguno · **Desbloquea:** `K-18`, `K-19`
- **Checklist:**
  - [ ] En `wiki/05a-Intro-Gestion-Riesgos.md`: tabla de decisiones ISO/IEC/IEEE 12207:2017 (`6.3.4` Gestión de riesgos) + CMMI (`RSKM`, GG/GP y SG/SP) con **citas textuales** (siguiendo el modelo `02a`/`04a`).
  - [ ] En `wiki/06a-Intro-Estimacion.md`: tabla de decisiones ISO/IEC/IEEE 12207:2017 (`6.3.1` Planificación, `6.3.2` Evaluación y control) + CMMI (`PP`, `PMC`, GG/GP y SG/SP) con **citas textuales**.
  - [ ] Dejar las narrativas listas para completar en `K-18` y `K-19`.

### K-09 · Adelanto de plantillas: PERT/CPM/Curva S, esqueleto ISO 16326 (`08a`) y estructura de Contrato (`08b`)
- **Estado:** `Por hacer` · **Tipo:** ⚡ Paralelo desde hoy · **Límite:** Miércoles 9 dic — 12:00
- **Paso rúbrica:** Pasos 6.3, 6.4, 8.2 y 8.3
- **Encargado:** `@sgutierrezbe` (hoja PERT/CPM/Curva S), `@jangelz-unal` (esqueleto `08a`), `@pdanna632` (esqueleto `08b`) · **Revisor:** según rotación §1
- **Prerrequisitos:** Ninguno · **Desbloquea:** `K-19`, `K-20`, `K-25`, `K-26`
- **Checklist:**
  - [ ] `@sgutierrezbe`: montar hoja de cálculo con fórmulas listas de PERT ($T_e$, $\sigma$), CPM (ES, EF, LS, LF, holgura, ruta crítica), semanas y gráfico de Curva S.
  - [ ] `@jangelz-unal`: listar todas las secciones oficiales de la **ISO/IEC/IEEE 16326:2009** como esqueleto en `wiki/08a-PMP.md` mapeando qué paso cubre cada una y cuáles serán brechas.
  - [ ] `@pdanna632`: armar en `wiki/08b-Contrato.md` el índice de cláusulas según la estructura de Procesos de Acuerdo vista en clase.

### K-10 · Paso 4.1 — Alinear y cerrar texto de `04b-Declaracion-Alcance`
- **Estado:** `En progreso` *(borrador de `@jangelz-unal` del 2026-12-01)* · **Límite:** Miércoles 9 dic — 11:00
- **Paso rúbrica:** Paso 4.1 (8 % con EDT)
- **Encargado:** `@jangelz-unal` · **Revisor:** `@saandrader19`
- **Prerrequisitos:** `K-01`, `K-04`–`K-07` · **Desbloquea:** `K-11`, `K-12`
- **Checklist:**
  - [ ] Alinear la sección 4 (*Qué NO entra*) respecto a **pasarelas de pago** según lo acordado en `K-01`.
  - [ ] Resolver la discrepancia de encuesta de satisfacción: `04b` dice *"tras 2 horas de uso"* mientras `01-Extension-Modelo-Verbal` dice *"después de una hora de uso"*.
  - [ ] Verificar coherencia entre objetivos, restricciones y línea base de requisitos (`K-04`–`K-07`).

### K-11 · Paso 3.1–3.2 — Mapa de procesos completo (`03a`) y diagrama
- **Estado:** `Por hacer` · **Límite:** Miércoles 9 dic — 13:00
- **Paso rúbrica:** Paso 3 (8 %)
- **Encargado:** `@saandrader19` · **Revisor:** `@pdanna632`
- **Prerrequisitos:** `K-04`–`K-07`, `K-10` · **Desbloquea:** `K-12`, `K-21`
- **Checklist:**
  - [ ] Seleccionar y justificar procesos de ISO/IEC/IEEE 12207:2017 clasificados en **estratégicos**, **de apoyo** y **clave/misionales**.
  - [ ] Completar Entradas, Actividades, Salidas y Recursos de cada proceso en `wiki/03a-Mapa-Procesos-Caracterizacion.md` usando el molde de la página.
  - [ ] Elaborar diagrama gráfico del mapa de procesos e incrustarlo en `03a` (subiéndolo por el editor web de la wiki).

### K-12 · Reunión 2: Aprobar línea base de requisitos, ciclo de vida y selección provisional Paso 7
- **Estado:** `Por hacer` · **Prioridad:** 🔴 Bloqueante · **Límite:** Miércoles 9 dic — 14:00
- **Paso rúbrica:** Hito de control (Pasos 2, 3, 4 y adelanto 7)
- **Encargado:** Todos (`@pdanna632` coordina) · **Revisor:** Todos
- **Prerrequisitos:** `K-02`, `K-04`–`K-07`, `K-10`, `K-11` · **Desbloquea:** `K-13`, `K-14`, `K-15`, `K-16`, `K-17`
- **Checklist:**
  - [ ] Revisar vista **Registro de Requisitos** en Project #22 (≥ 30 RF, cero huérfanos, trazabilidad completa a `N-XX`/`NI-XX`) y **aprobar línea base** (cambios posteriores requieren comentario en el issue).
  - [ ] Validar `03a` y **elegir el modelo de ciclo de vida** (define si en `K-14` se usa workflow flujo único o paralelo).
  - [ ] Aprobar el alcance de `04b`.
  - [ ] Acordar **3 procesos críticos provisionales** para que `@pdanna632` y `@sgutierrezbe` adelanten las citas textuales de 12207/CMMI del Paso 7.

### K-13 · Paso 4.3 — Modelo de ciclo de vida (`04c-Modelo-Ciclo-Vida`) + diagrama
- **Estado:** `Por hacer` · **Límite:** Miércoles 9 dic — 16:00
- **Paso rúbrica:** Paso 4.3
- **Encargado:** `@saandrader19` · **Revisor:** `@pdanna632`
- **Prerrequisitos:** `K-12` · **Desbloquea:** `K-14`, `K-15`
- **Checklist:**
  - [ ] Completar `wiki/04c-Modelo-Ciclo-Vida.md`: nombre del modelo, orden y relación entre procesos clave de `03a`, justificación ligada a ProCertify (beta 3 meses, final 6 meses, microservicios + APIs externas).
  - [ ] Incrustar representación gráfica del ciclo de vida en la página (exigido explícitamente en la rúbrica §1.2 Paso 4.3).

### K-14 · Paso 3.3 — Configurar y ejecutar GitHub Actions (`docs/mapa-procesos.md`)
- **Estado:** `Por hacer` · **Límite:** Miércoles 9 dic — 20:00
- **Paso rúbrica:** Paso 3 (evidencia en GitHub Actions)
- **Encargado:** `@saandrader19` · **Revisor:** `@pdanna632`
- **Prerrequisitos:** `K-12`, `K-13` · **Desbloquea:** `K-27`
- **Checklist:**
  - [ ] Editar **solo uno** de los dos workflows en `.github/workflows/` (`mapa-procesos-flujo-unico.yml` o `mapa-procesos-paralelo.yml`) según `04c`, con los procesos clave/misionales de `03a` (Entradas, Actividades, Salidas, Recursos).
  - [ ] Ejecutar el workflow manualmente desde la pestaña *Actions* (*Run workflow*) y verificar el commit generado en `docs/mapa-procesos.md`.

### K-15 · Paso 4.2 — Diagrama EDT / WBS en `04b-Declaracion-Alcance`
- **Estado:** `Por hacer` · **Prioridad:** 🔴 Bloqueante · **Límite:** Miércoles 9 dic — 17:30
- **Paso rúbrica:** Paso 4.2 (8 % con alcance)
- **Encargado:** `@jangelz-unal` · **Revisor:** `@saandrader19`
- **Prerrequisitos:** `K-12`, `K-13` · **Desbloquea:** `K-17`, `K-19`
- **Checklist:**
  - [ ] Construir diagrama EDT/WBS completo a partir de los entregables definidos y las fases del ciclo de vida (`04c`).
  - [ ] Incrustar la imagen en la sección 5 de `wiki/04b-Declaracion-Alcance.md` (y limpiar el texto suelto `EDT/WBS` de la línea 46).

### K-16 · Paso 6.2a — Estimación por Puntos de Función (FPA)
- **Estado:** `Por hacer` · **Límite:** Miércoles 9 dic — 20:00
- **Paso rúbrica:** Paso 6.2 (15 % junto con cronograma y presupuesto)
- **Encargado:** `@jangelz-unal` · **Revisor:** `@saandrader19`
- **Prerrequisitos:** `K-12` · **Desbloquea:** `K-17`, `K-19`
- **Checklist:**
  - [ ] Calcular en hoja de cálculo externa los componentes FPA (EI, EO, EQ, ILF, EIF) a partir de los RF en línea base, UFP, VAF, puntos de función ajustados y esfuerzo estimado en horas-hombre.
  - [ ] Dejar pestaña lista para registrar Planning Poker en `K-17`.

### K-17 · Reunión 3: Planning Poker grupal, lluvia de riesgos e hitos del cronograma
- **Estado:** `Por hacer` · **Prioridad:** 🔴 Bloqueante · **Límite:** Miércoles 9 dic — 21:30 *(máx. Jueves 10 dic 09:00)*
- **Paso rúbrica:** Pasos 5.2, 6.2 y 6.3
- **Encargado:** Todos (`@jangelz-unal` Poker, `@saandrader19` Riesgos, `@sgutierrezbe` Hitos) · **Revisor:** Todos
- **Prerrequisitos:** `K-12`, `K-15`, `K-16` · **Desbloquea:** `K-18`, `K-19`
- **Checklist:**
  - [ ] Ejecutar sesión de **Planning Poker** entre los 4 sobre los RF, guardar resultados en la hoja de cálculo y explicar diferencias frente al FPA (`K-16`).
  - [ ] Identificar 12–16 **riesgos propios de ProCertify** (falsos positivos/evasión antifraude, fallo/costos API IA, privacidad biométrica, picos de carga en exámenes, caída de red, cambios de alcance, pasarela si aplica, etc.) y asignar responsable a cada uno.
  - [ ] Definir los **hitos (Milestones)** y paquetes de actividades a partir de la EDT (`K-15`).

### K-18 · Paso 5 — Registro de Riesgos (Issues `[RSG-XX]`) + cierre de `05a-Intro-Gestion-Riesgos`
- **Estado:** `Por hacer` · **Límite:** Jueves 10 dic — 12:00
- **Paso rúbrica:** Paso 5 (12 %)
- **Encargado:** `@saandrader19` (consolida y redacta `05a`) + cada integrante crea/revisa sus riesgos asignados · **Revisor:** `@pdanna632`
- **Prerrequisitos:** `K-08`, `K-17` · **Desbloquea:** `K-20`, `K-21`, `K-25`
- **Checklist:**
  - [ ] Crear issues `[RSG-XX]` con formulario *Riesgo* (label `riesgo`, Assignee = responsable): causa, efecto, análisis cualitativo (probabilidad × impacto), estrategia (evitar/transferir/mitigar/aceptar) y plan de acción.
  - [ ] Verificar vista **Registro de Riesgos** en Project #22.
  - [ ] Completar narrativa de implementación en `wiki/05a-Intro-Gestion-Riesgos.md` citando las cláusulas de `K-08`.

### K-19 · Paso 6.1–6.3 — Cronograma (Milestones, `[ACT-XX]` PERT/CPM, Roadmap) + cierre de `06a`
- **Estado:** `Por hacer` · **Prioridad:** 🔴 Bloqueante · **Límite:** Jueves 10 dic — 13:00
- **Paso rúbrica:** Paso 6.1–6.3 (15 % junto con `06b`)
- **Encargado:** `@sgutierrezbe` (cronograma/PERT/CPM/Roadmap) y `@jangelz-unal` (cierre de `06a`) · **Revisor:** `@jangelz-unal` / `@saandrader19`
- **Prerrequisitos:** `K-08`, `K-09`, `K-15`, `K-17` · **Desbloquea:** `K-20`, `K-21`
- **Checklist:**
  - [ ] Crear los **Milestones** del repositorio a partir de `K-17` (cubriendo beta mes 3 y entrega mes 6).
  - [ ] Calcular en la hoja de cálculo PERT (O, M, P en **días**, $T_e$, $\sigma$), CPM (ES, EF, LS, LF, holgura, ruta crítica) y distribución en **semanas**.
  - [ ] Crear issues `[ACT-XX]` (formulario *Actividad de cronograma*, label `actividad` + `ruta-critica` si holgura = 0), asociar a Milestone y Project #22, llenar `Start date` y `Target date`, y verificar diagrama Gantt en vista **Roadmap**.
  - [ ] Adjuntar hoja FPA + Planning Poker en `wiki/06a-Intro-Estimacion.md`, llenar tabla resumen y completar narrativa de tailoring T6.

### K-20 · Paso 6.4 — Presupuesto, reservas y Curva S (`06b-Presupuesto-Curva-S`)
- **Estado:** `Por hacer` · **Límite:** Jueves 10 dic — 16:00
- **Paso rúbrica:** Paso 6.4
- **Encargado:** `@sgutierrezbe` · **Revisor:** `@jangelz-unal`
- **Prerrequisitos:** `K-18`, `K-19` · **Desbloquea:** `K-25`, `K-26`
- **Checklist:**
  - [ ] Calcular costo planeado por actividad/semana (6 meses) y total del proyecto.
  - [ ] Definir y justificar **reserva de contingencia** (conectada a riesgos de `K-18`) y **reserva de gestión**.
  - [ ] Generar tabla y gráfico de **Curva S** e incrustarlo en `wiki/06b-Presupuesto-Curva-S.md`, junto con el resumen ejecutivo del cronograma en GitHub Projects.

### K-21 · Paso 7.1 — Selección de procesos críticos (`07a`) + Reunión 4 exprés
- **Estado:** `Por hacer` · **Prioridad:** 🔴 Bloqueante · **Límite:** Jueves 10 dic — 15:00
- **Paso rúbrica:** Paso 7.1 (12 % junto con `07c`–`07e`)
- **Encargado:** `@pdanna632` (redacta `07a`) + Todos confirman en Reunión 4 (~30 min) · **Revisor:** `@sgutierrezbe`
- **Prerrequisitos:** `K-11`, `K-18`, `K-19` · **Desbloquea:** `K-22`, `K-23`, `K-24`
- **Checklist:**
  - [ ] Completar en `wiki/07a-Aplicacion-Normativa.md` las 3 tablas: procesos vs. RNF (`#NN`), vs. riesgos (`#NN`) y vs. ruta crítica (`#NN`).
  - [ ] Confirmar en Reunión 4 los **3 procesos críticos** (principio de Pareto) y verificar que ningún tailoring (T5, T6, T7-1/2/3) se contradice.

### K-22 · Paso 7.2–7.4 — Caracterización Proceso Crítico 1 (`07c-Proceso-<Nombre>`, T7-1)
- **Estado:** `Por hacer` · **Límite:** Jueves 10 dic — 22:00
- **Paso rúbrica:** Paso 7.2–7.4 (citas textuales obligatorias)
- **Encargado:** `@pdanna632` · **Revisor:** `@sgutierrezbe`
- **Prerrequisitos:** `K-21` · **Desbloquea:** `K-26`, `K-27`
- **Checklist:**
  - [ ] Crear `wiki/07c-Proceso-<Nombre>.md` copiando `07b-Molde-Caracterizacion-Proceso.md` (**sin modificar `07b`**).
  - [ ] Completar tailoring ISO/IEC/IEEE 12207:2017 y CMMI (GG/GP y SG/SP) con **citas textuales obligatorias** y justificación.
  - [ ] Redactar narrativa de implementación integrando explícitamente cada cláusula seleccionada en ProCertify.
  - [ ] Enlazar la nueva página en `07a`, `_Sidebar.md` y sección 6 de `04b`.

### K-23 · Paso 7.2–7.4 — Caracterización Proceso Crítico 2 (`07d-Proceso-<Nombre>`, T7-2)
- **Estado:** `Por hacer` · **Límite:** Jueves 10 dic — 22:00
- **Paso rúbrica:** Paso 7.2–7.4 (citas textuales obligatorias)
- **Encargado:** `@sgutierrezbe` · **Revisor:** `@jangelz-unal`
- **Prerrequisitos:** `K-21` · **Desbloquea:** `K-26`, `K-27`
- **Checklist:**
  - [ ] Crear `wiki/07d-Proceso-<Nombre>.md` a partir del molde `07b` (**sin modificar `07b`**).
  - [ ] Completar tailoring ISO/IEC/IEEE 12207:2017 y CMMI (GG/GP y SG/SP) con **citas textuales obligatorias**.
  - [ ] Redactar narrativa de implementación en ProCertify e incluir el enlace en `07a`, `_Sidebar.md` y `04b`.

### K-24 · Paso 7.2–7.4 — Caracterización Proceso Crítico 3 (`07e-Proceso-<Nombre>`, T7-3 conjunto)
- **Estado:** `Por hacer` · **Límite:** Jueves 10 dic — 22:00
- **Paso rúbrica:** Paso 7.2–7.4 (citas textuales obligatorias)
- **Encargado:** Trabajo conjunto de los 4 (coordina `@saandrader19`; si el profesor exige líder individual, lidera `@saandrader19`) · **Revisor:** Revisión cruzada entre los 4
- **Prerrequisitos:** `K-21` · **Desbloquea:** `K-26`, `K-27`
- **Checklist:**
  - [ ] Registrar respuesta del profesor en `contexto/excepciones.md` si aprueba trabajo conjunto con 4 integrantes.
  - [ ] Crear `wiki/07e-Proceso-<Nombre>.md` desde `07b` con **citas textuales obligatorias** (12207 + CMMI) y narrativa de implementación.
  - [ ] Enlazar en `07a`, `_Sidebar.md` y `04b`.

### K-25 · Paso 8.3 — Contrato adaptado al dominio y riesgos (`08b-Contrato`)
- **Estado:** `Por hacer` · **Límite:** Viernes 11 dic — 12:00
- **Paso rúbrica:** Paso 8.3 (15 % + criterio *Aprendizaje en clase* en Componente B)
- **Encargado:** `@pdanna632` · **Revisor:** `@sgutierrezbe`
- **Prerrequisitos:** `K-09`, `K-18`, `K-20` · **Desbloquea:** `K-26`, `K-27`
- **Checklist:**
  - [ ] Redactar `wiki/08b-Contrato.md` con la estructura de Procesos de Acuerdo vista en clase.
  - [ ] Adaptar cláusulas de alcance, entregables (beta mes 3 con 70 % RF, final mes 6), pagos/presupuesto (`06b`), SLA/calidad (<2 s, sobrecarga antifraude ≤300 ms, 99.9 %), protección de datos biométricos, APIs externas (IA, antifraude, pasarela de pagos externa), gestión de cambios, penalizaciones e incumplimiento a los riesgos reales de ProCertify.

### K-26 · Paso 8.2 — PMP consolidado ISO/IEC/IEEE 16326:2009 (`08a-PMP`)
- **Estado:** `Por hacer` · **Prioridad:** 🔴 Crítica · **Límite:** Viernes 11 dic — 14:00
- **Paso rúbrica:** Paso 8.2 (15 % + criterio *Rigor normativo* en Componente B)
- **Encargado:** `@jangelz-unal` (consolida) + aportes narrativos de `@pdanna632`, `@saandrader19` y `@sgutierrezbe` · **Revisor:** `@saandrader19`
- **Prerrequisitos:** `K-09`, `K-20`, `K-22`–`K-25` · **Desbloquea:** `K-27`
- **Checklist:**
  - [ ] Cubrir cada sección de la **ISO/IEC/IEEE 16326:2009** con **resumen narrativo propio** (NO lista de enlaces; enlazar páginas/issues/vistas solo como referencia).
  - [ ] Declarar explícitamente las **brechas** (secciones de la 16326 no cubiertas por los Pasos 1–7).
  - [ ] Verificar cero contradicciones entre cifras (fechas, presupuesto, # RF, riesgos, procesos críticos) del PMP y el resto de la wiki.

### K-27 · Paso 8.1 — Revisión cruzada completa con evidencia en GitHub
- **Estado:** `Por hacer` · **Prioridad:** 🔴 Obligatoria para nivel Excelente · **Límite:** Viernes 11 dic — 16:30
- **Paso rúbrica:** Paso 8.1 + criterio *Evidencias en repositorio* (§1.4)
- **Encargado:** Todos (rotación tabla §1) · **Revisor:** Mutua
- **Prerrequisitos:** `K-14`, `K-22`–`K-26` *(se puede ir ejecutando incrementalmente desde el miércoles)* · **Desbloquea:** `K-28`
- **Checklist:**
  - [ ] `@pdanna632` revisa artefactos de `@saandrader19` (`03a`, `docs/mapa-procesos.md`, `04c`, `05a`, `[RSG-XX]`).
  - [ ] `@saandrader19` revisa artefactos de `@jangelz-unal` (`04b`, EDT, FPA, `06a`, `08a`).
  - [ ] `@jangelz-unal` revisa artefactos de `@sgutierrezbe` (Milestones, `[ACT-XX]`, Roadmap, `06b`, `07d`).
  - [ ] `@sgutierrezbe` revisa artefactos de `@pdanna632` (`02e`, `[MOD]`/`[RF]`/`[RNF]`, `07a`, `07c`, `08b`).
  - [ ] Dejar evidencia visible en GitHub: comentarios en issues y commits de verificación en la wiki (`Revisión: <página> — ...`), y corregir observaciones.

### K-28 · Cierre de navegación, checklists y auditoría final
- **Estado:** `Por hacer` · **Límite:** Viernes 11 dic — 18:00
- **Paso rúbrica:** Verificación transversal de completitud y consistencia
- **Encargado:** `@sgutierrezbe` · **Revisor:** `@jangelz-unal`
- **Prerrequisitos:** `K-27` · **Desbloquea:** `K-29`
- **Checklist:**
  - [ ] Confirmar que todas las páginas nuevas (`07c`, `07d`, `07e`) estén en `_Sidebar.md` y en la tabla de sección 6 de `04b-Declaracion-Alcance.md`.
  - [ ] Marcar ✅ todos los pasos de Entrega 1 en `wiki/Home.md` y verificar la tabla de reparto de tailoring.
  - [ ] Verificar que no se modificó el texto original no cursivo de `01`, ni las páginas `02a`, `04a`, `07b`.
  - [ ] Verificar las 3 vistas de Entrega 1 en Project #22 (*Registro de Requisitos*, *Registro de Riesgos*, *Roadmap*) sin ítems huérfanos.

### K-29 · Reunión 5: Simulacro de sustentación (entrevista de licitación)
- **Estado:** `Por hacer` · **Límite:** Viernes 11 dic — 20:00
- **Paso rúbrica:** §1.5 Sustentación de Entrega 1
- **Encargado:** Todos · **Revisor:** Todos
- **Prerrequisitos:** `K-28` · **Desbloquea:** Entrega lista
- **Checklist:**
  - [ ] Practicar preguntas cruzadas: cada integrante defiende una sección que **no** escribió (requisitos, PERT/CPM, FPA, riesgos, tailoring 12207/CMMI, PMP 16326, contrato).
  - [ ] Confirmar manejo de preguntas difíciles del dominio ProCertify (sobrecarga antifraude ≤300 ms, privacidad de cámara, dependencia de API IA y pasarela externa, brechas 16326).

---

## 6. Resumen de carga por integrante y día

| Integrante | Martes 8 | Miércoles 9 | Jueves 10 | Viernes 11 |
|---|---|---|---|---|
| **Danna (`@pdanna632`)** | `K-01`, `K-03`, `K-02`, `K-04`, `K-09` (contrato) | `K-12` (coord.), adelanto citas T7-1, `K-17` | `K-21` (`07a` + R4), `K-22` (`07c`), apoyo `K-24` | `K-25` (`08b`), aportes `K-26`, `K-27`, `K-29` |
| **Samuel A. (`@saandrader19`)** | `K-01`, `K-06`, `K-08` (citas T5) | `K-11` (`03a`), `K-12`, `K-13` (`04c`), `K-14` (Actions), `K-17` | `K-18` (`[RSG]` + `05a`), `K-21`, coord. `K-24` (`07e`) | Aportes `K-26`, `K-27`, `K-29` |
| **Juan Pablo (`@jangelz-unal`)** | `K-01`, `K-05`, `K-08` (citas T6), `K-09` (`08a`) | `K-10` (`04b`), `K-12`, `K-15` (EDT), `K-16` (FPA), `K-17` | `K-19` (cierre `06a`), `K-21`, apoyo `K-24` | `K-26` (consolida `08a`), `K-27`, `K-29` |
| **Samuel G. (`@sgutierrezbe`)** | `K-01` (coord.), `K-07`, `K-09` (PERT/Curva S) | `K-12`, adelanto citas T7-2, `K-17` | `K-19` (PERT/CPM/Roadmap), `K-20` (`06b`), `K-21`, `K-23` (`07d`) | Aportes `K-26`, `K-27`, `K-28` (cierre/auditoría), `K-29` |
