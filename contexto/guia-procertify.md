# Guía visual y mapa de avance — ProCertify (Grupo 27)

> **Estado vivo sincronizado con GitHub · Última actualización:** `2026-12-10` (`74 issues`: `#1`–`#74`, `36 RF` + `18 RNF` + `9 RSG` creados, siguiente numeración: **`[RF-37]`** y **`[RNF-19]`**). Tablero de tareas: [Project #27](https://github.com/orgs/Calidad-Software-UNAL-2026-2/projects/27).
> **Versión interactiva local (modo claro/oscuro, simulador, traductor y árbol clicable):** abrir [`guia-interactiva-procertify.html`](guia-interactiva-procertify.html) en cualquier navegador.
> **Nota para agentes (IA):** este archivo y `guia-interactiva-procertify.html` son la referencia visual de avance del equipo. Al revisar el repo o terminar un bloque de trabajo, actualiza ambos según la regla de [`contexto-proyecto.md`](contexto-proyecto.md).

> [!IMPORTANT]
> **La idea más importante para entender todo de golpe:**
> En este curso **NO programamos ProCertify**. Nuestro equipo actúa como una **consultora de software** que:
> 1. **Entrega 1:** responde a una **licitación** diseñando el plan completo del proyecto (**PMP + Contrato**).
> 2. **Entrega 2:** asume que **ganó la licitación** y presenta ante el cliente su **Plan de Calidad** (cómo vamos a medir el producto, el uso y los procesos, y cómo corregir fallas si algo sale mal).

---

## 1. ¿Qué es ProCertify? (Nuestro enunciado)

**ProCertify** es una plataforma web 100 % virtual para administrar exámenes de certificación profesional — desde que una persona se inscribe y estudia hasta que presenta el examen vigilado por cámara y recibe un certificado digital verificable en segundos con un código QR.

- **Plazo simulado:** 6 meses (versión **beta al mes 3** con ≥ 70 % de RF cumplidos).
- **Stack definido:** microservicios, backend en **Java y Python**, frontend en **React**, base de datos **SQL** y APIs externas especializadas (`RI-01`–`RI-06`).

### Los 5 actores directos (`EXC-01`) y las interfaces externas (`02e`)

```mermaid
flowchart LR
    C["Candidato<br/>Se inscribe, paga, estudia,<br/>presenta examen y recibe certificado"] --> P["Plataforma<br/>ProCertify"]
    O["Organismo de Certificación<br/>Publica y edita exámenes,<br/>banco de preguntas y vigencia"] --> P
    I["Institución Educativa<br/>Sube material de estudio<br/>(PDF, MP4, JPG menor a 100 MB)"] --> P
    E["Empresa Externa<br/>Verifica autenticidad y vigencia<br/>con código QR o alfanumérico"] --> P
    A["Administrador<br/>Panel de control, cuentas,<br/>moderación, soporte y apelaciones"] --> P

    P -.->|"RI-01 API"| IA["Servicio externo de IA<br/>(respuestas abiertas > 70%)"]
    P -.->|"RI-02 API"| AF["Agente antifraude<br/>(facial/gestos, ≤ 300 ms)"]
    P -.->|"RI-03 API"| PG["Pasarela de pagos externa<br/>(cobro y dispersión)"]
    P -.->|"RI-04/05/06"| OT["2FA · Correo · Cámara/Navegador"]
```

> [!WARNING]
> **Dos reglas clave del curso que siempre aplican:**
> 1. **Excepción `EXC-01`:** solo son **actores** los 5 de arriba. Los servicios externos (`RI-01`–`RI-06`) **NO son actores**; se documentan en `02e-Requisitos-Interfaz`.
> 2. **Indicación del monitor (2026-12-08):** **no incluir requisitos de calidad asociados a IA**. Por eso se reemplazó `< 3 % falsos positivos` por **sobrecarga del antifraude ≤ 300 ms** manteniendo el tiempo total **< 2 s**.

---

## 2. Árbol de avance en vivo: módulos (`[MOD]`) y requisitos (`[RF]`/`[RNF]`)

> [!NOTE]
> **Cómo se organiza en GitHub:** cada **`[MOD-XX]`** es una rama (issue padre). No existe carpeta intermedia de "funcionalidad": cada **`[RF-XX]`** *es* una funcionalidad concreta (Historia de Usuario + Criterios de Aceptación) colgada como hoja (sub-issue) de su módulo, y cada **`[RNF-XX]`** es una regla medible colgada de `[MOD-00] Transversal` o de su módulo específico.

```mermaid
flowchart LR
    ROOT["ProCertify · Estado 2026-12-10<br/>11 módulos (#1–#11) · 36 RF + 18 RNF<br/>Siguiente: [RF-37] y [RNF-19]"]

    ROOT --> M0["✅ #1 MOD-00 Transversal<br/>Danna · 12 RNF (#23–#34)"]
    ROOT --> M1["✅ #2 MOD-01 Usuarios y 2FA<br/>Danna · RF-01..04 (#12–#15)"]
    ROOT --> M2["✅ #3 MOD-02 Certificaciones<br/>Juan Pablo · RF-20..22 (#45–#47)"]
    ROOT --> M3["✅ #4 MOD-03 Material estudio<br/>Juan Pablo · RF-23..24 + RNF-15 (#48–#50)"]
    ROOT --> M4["✅ #5 MOD-04 Examen<br/>Samuel A. · RF-29..32 + RNF-18 (#55–#58, #65)"]
    ROOT --> M5["✅ #6 MOD-05 Antifraude<br/>Samuel A. · RF-33..36 + RNF-16..17 (#59–#64)"]
    ROOT --> M6["✅ #7 MOD-06 Calificación IA<br/>Samuel G. · RF-12..15 (#35–#38)"]
    ROOT --> M7["✅ #8 MOD-07 Certificados QR<br/>Samuel G. · RF-16..19 + RNF-13..14 (#39–#44)"]
    ROOT --> M8["✅ #9 MOD-08 Panel Admin<br/>Juan Pablo · RF-25..28 (#51–#54)"]
    ROOT --> M9["✅ #10 MOD-09 Soporte y apelaciones<br/>Danna · RF-05..08 (#16–#19)"]
    ROOT --> M10["✅ #11 MOD-10 Pagos externos<br/>Danna · RF-09..11 (#20–#22)"]
```

### Resumen de progreso por bloque (Entrega 1)

| Bloque | Estado | Qué existe hoy | Qué falta |
|---|---|---|---|
| **Paso 1 · Modelo verbal** | ✅ Hecho | `01-Extension-Modelo-Verbal` (actualizado a `≤ 300 ms`) | — |
| **Paso 2 · Wiki (`02b`–`02e`)** | ✅ Hecho | Actores (`02b`), `N-01`–`N-08` (`02c`), `NI-01`–`NI-44` (`02d`), `RI-01`–`RI-06` (`02e`) | — |
| **Paso 2 · Issues (`[MOD]`/`[RF]`/`[RNF]`)** | ✅ Hecho | 11 módulos (`#1`–`#11`), 36 RF y 18 RNF: Danna `#12`–`#34`, Samuel G. `#35`–`#44`, Juan Pablo `#45`–`#54`, Samuel A. `#55`–`#65` (meta ≥ 30 RF cumplida) | Aprobar la línea base (Reunión 2) |
| **Paso 3 · Mapa de procesos** | ✅ Hecho | `03a`: 15 procesos 12207 (4 estratégicos, 7 clave, 4 de apoyo) + diagrama; workflow de flujo único ejecutado → `docs/mapa-procesos.md` | Revisión cruzada (Danna) |
| **Paso 4 · Alcance, EDT y ciclo de vida** | 🟡 Parcial | `04b` alineada (pagos externos, `≤ 300 ms`, encuesta 1 h); `04c`: ciclo **incremental** (beta mes 3: MOD-01, 02, 04–08; final mes 6: MOD-03, 09, 10) + diagrama | Diagrama EDT en `04b` (según los incrementos de `04c`) |
| **Paso 5 · Gestión de riesgos** | 🟡 En curso | `05a`: tailoring T5 (12207 6.3.4, CMMI GG 2 y RSKM, escala del formulario); 9 de 17 `[RSG]` (`#66`–`#70` Samuel A., `#71`–`#74` Danna) | 8 `[RSG]` de Juan Pablo y Samuel G. (tarjetas `K-18b/c`) + narrativa de `05a` |
| **Paso 6 · Estimación, PERT y Curva S** | ⬜ Pendiente | Plantillas `06a` y `06b`, 0 Milestones, 0 `[ACT]` | Tailoring T6 + FPA/Poker + Milestones/PERT/Roadmap + `06b` Curva S |
| **Paso 7 · Aplicación normativa** | ⬜ Pendiente | Plantilla `07a` y molde `07b` | Tablas `07a` (Pareto) + `07c`, `07d`, `07e` con citas textuales |
| **Paso 8 · PMP, Contrato y Revisión** | ⬜ Pendiente | Plantillas `08a` y `08b` | `08a-PMP` (ISO 16326 con brechas), `08b-Contrato`, revisión cruzada, `Home.md` |

---

## 3. Reparto del equipo y rotación de revisión cruzada

| Integrante | GitHub | Módulos RF | Tailoring | Artefactos principales | Revisa el trabajo de |
|---|---|---|---|---|---|
| **Danna Perez** | `@pdanna632` | `MOD-00`, `MOD-01`, `MOD-09`, `MOD-10` ✅ | T7-1 (`07c`) | `02b`–`02e` ✅ · `07a` · Contrato (`08b`) | `@saandrader19` |
| **Samuel Andrade** | `@saandrader19` | `MOD-04`, `MOD-05` ✅ | T5 (`05a`) ✅ · coord. T7-3 | `03a` + Actions ✅ · `04c` ✅ · Riesgos (`[RSG]`) | `@jangelz-unal` |
| **Juan Pablo Angel** | `@jangelz-unal` | `MOD-02`, `MOD-03`, `MOD-08` ✅ | T6 (`06a`) | `04b` + EDT · FPA/Poker · PMP (`08a`) | `@sgutierrezbe` |
| **Samuel Gutierrez** | `@sgutierrezbe` | `MOD-06`, `MOD-07` ✅ | T7-2 (`07d`) | Milestones, PERT/CPM, Roadmap · Curva S (`06b`) · `Home`/`_Sidebar` | `@pdanna632` |

---

## 4. Traductor rápido de etiquetas y siglas

| Código / Sigla | Qué significa en palabras simples | Ejemplo en ProCertify |
|---|---|---|
| **`[MOD-XX]`** | Carpeta padre que agrupa funciones afines (`tipo:modulo`). | `#7 [MOD-06] Calificación y resultados`. |
| **`[RF-XX]`** | Acción concreta del sistema (Historia de Usuario + Criterios de Aceptación, `tipo:funcional`). | `#20 [RF-09] Pago mediante pasarela externa`. |
| **`[RNF-XX]`** | Qué tan rápido, seguro o confiable debe ser (`tipo:no-funcional`, siempre con número). | `#23 [RNF-01] Tiempo de carga < 2 s`. |
| **`[RSG-XX]`** | Problema potencial con causa, efecto, probabilidad × impacto y plan B (`riesgo`). | Caída de la API externa de IA en fecha de examen. |
| **`[ACT-XX]`** | Tarea del cronograma de 6 meses (`actividad` + `ruta-critica` si holgura = 0). | Integración de antifraude bajo Milestone Beta Mes 3. |
| **`[CAR]` / `[MED]`** | Entrega 2: cualidad ISO 25010:2011 (`[CAR]`) y su fórmula exacta ISO 25023 (`[MED]`). | `[CAR-01] Fiabilidad` → `[MED-01] Disponibilidad ≥ 99,9 %`. |
| **`PERT / CPM`** | Estimar días en 3 escenarios (O, M, P) y hallar la ruta crítica sin holgura. | Tabla en días → organizada en semanas → vista Roadmap. |
| **`Tailoring`** | Seleccionar y citar textualmente las cláusulas de ISO 12207 y CMMI aplicables al proyecto. | Pasos 5, 6 y 7 (`05a`, `06a`, `07c`–`07e`). |
| **`KPI / PDCA`** | Entrega 2: indicador que mide **el proceso del equipo** (nunca el producto) y ciclo de mejora continua simulado. | KPI válido: *% de RF validados entre pares antes de programar*. |
