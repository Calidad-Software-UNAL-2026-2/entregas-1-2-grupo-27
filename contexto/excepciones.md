# Excepciones e indicaciones del profesor

> Indicaciones del profesor que **modifican o prevalecen sobre** lo que dicen la rúbrica, las
> plantillas de la wiki o las normas. Si algo de este archivo contradice otra fuente, **manda este
> archivo**. Antes de trabajar cualquier paso, revisar si tiene una excepción aquí.
>
> Formato de cada entrada: a qué aplica, la indicación, qué se ignora y cómo se aplica en el proyecto.

## Resumen

| ID | Entrega · paso | Página de la wiki | Indicación |
|---|---|---|---|
| EXC-01 | E1 · Paso 2 (actores) | `02b-Actores` | Solo son actores quienes tienen necesidades directas con el software; no se incluyen proveedores ni actores indirectos |

---

## EXC-01 — Actores: solo actores con necesidades directas con el software

- **Aplica a:** Entrega 1, Paso 2, ítem 1 (actores). Página `02b-Actores`. Es el paso que el usuario
  llamó "2a"; en la wiki corresponde a "Paso 2.1 — Actores".
- **Indicación:** los únicos actores válidos para este trabajo son los que tienen **necesidades directas
  con el software**.
- **Qué se ignora:** la nota de la norma ISO sobre la identificación de partes interesadas. No se
  incluyen **proveedores (suppliers)** ni **actores indirectos**.
- **Cómo se aplica en ProCertify:**
  - **Son actores:** Candidato, Administrador, Organismo de certificación, Institución educativa y
    Empresa externa (verificadora de certificados). Los cinco usan el sistema directamente. Es la lista
    que tiene hoy `02b-Actores`, y cumple la indicación.
  - **No son actores:** el proveedor del servicio de IA que califica las respuestas abiertas, el
    proveedor del agente antifraude o de reconocimiento facial, los proveedores de infraestructura y
    nube, los reguladores, el equipo de desarrollo y los interesados indirectos (por ejemplo, la
    sociedad o el mercado laboral).
  - Los servicios externos (API de IA, antifraude, correo, 2FA, etc.) se documentan en
    **`02e-Requisitos-Interfaz`**, no como actores.
- **Efecto en otros pasos:**
  - `02d-Necesidades-Interesados` se construye solo con estos actores.
  - Los puntos de vista de los objetivos GQM (Entrega 2, Pasos 1 y 2) y los actores de los escenarios de
    calidad en uso salen de esta lista. **Excepción probable:** la rúbrica de la Entrega 2 permite que,
    para Mantenibilidad, el punto de vista sea el equipo de desarrollo o de soporte. Conviene
    confirmarlo con el profesor.
