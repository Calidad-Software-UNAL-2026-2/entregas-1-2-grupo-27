# Mapa de Procesos y Modelo de Ciclo de Vida — ProCertify (Grupo 27)

> Generado con el workflow de flujo único. Procesos clave/misionales de la
> ISO/IEC/IEEE 12207:2017 seleccionados en la wiki, página
> `03a-Mapa-Procesos-Caracterizacion`. El modelo de ciclo de vida es
> incremental con dos incrementos (beta en el mes 3 y versión final en el
> mes 6): cada incremento recorre estos procesos en este orden. La
> definición formal (justificación, orden y relación entre procesos) está en
> la wiki, página `04c-Modelo-Ciclo-Vida`.

## Proceso: 6.4.2 Definición de necesidades y requisitos de los interesados

- **Entradas:** Modelo verbal extendido (`01`), actores (`02b`), indicaciones del profesor (`EXC-01`)
- **Actividades:** Identificar interesados; definir necesidades de negocio (`N-01` a `N-08`) y de interesados (`NI-XX`); transformarlas en `[RF]` (historias de usuario con criterios de aceptación) y `[RNF]` (métrica y umbral); definir requisitos de interfaz; establecer la línea base. En el Incremento 2 se incorporan los ajustes de la validación de la beta
- **Salidas:** Páginas `02b` a `02e`, issues `[MOD]`, `[RF]` y `[RNF]`, vista *Registro de Requisitos*, línea base de requisitos
- **Recursos:** Formularios de issues, GitHub Project, los 4 integrantes, el docente como representante del cliente

## Proceso: 6.4.4 Definición de la arquitectura

- **Entradas:** Línea base de requisitos, requisitos de interfaz `RI-01` a `RI-06` (`02e`), restricciones tecnológicas (`04b`)
- **Actividades:** Definir los microservicios a partir de los módulos `[MOD-00]` a `[MOD-10]`; definir su comunicación entre sí y con los servicios externos; evaluar alternativas frente a los RNF (≤ 2 s de carga, ≤ 300 ms de sobrecarga antifraude, 99,9 % de disponibilidad). Se ejecuta una sola vez, en el Incremento 1, cubriendo los diez módulos
- **Salidas:** Descripción de la arquitectura, mapa de microservicios, definición de las interfaces con los servicios externos
- **Recursos:** Integrantes con rol técnico, herramienta de modelado de arquitectura

## Proceso: 6.4.5 Definición del diseño

- **Entradas:** Descripción de la arquitectura, `[RF]` de los módulos del incremento, RNF de usabilidad y accesibilidad
- **Actividades:** Diseñar cada microservicio del incremento; diseñar el modelo de datos SQL; diseñar la interfaz en React según WCAG AA (`RNF-10`) y la meta SUS > 80 (`RNF-07`)
- **Salidas:** Especificaciones de diseño por módulo, modelo de datos, prototipos de interfaz
- **Recursos:** Integrantes con rol técnico, herramientas de diseño y prototipado

## Proceso: 6.4.7 Implementación

- **Entradas:** Especificaciones de diseño, historias de usuario con criterios de aceptación
- **Actividades:** Programar microservicios (Java y Python), frontend (React) y base de datos (SQL); hacer las pruebas unitarias; revisar el código respetando el límite de complejidad ciclomática (`RNF-12`)
- **Salidas:** Componentes de software construidos, pruebas unitarias aprobadas
- **Recursos:** Equipo de desarrollo, repositorio en GitHub, entornos de desarrollo

## Proceso: 6.4.8 Integración

- **Entradas:** Componentes construidos, definición de las interfaces, credenciales de los servicios adquiridos (6.1.1)
- **Actividades:** Integrar los microservicios entre sí; conectarlos con los servicios externos (Incremento 1: IA, antifraude, 2FA y correo; Incremento 2: pasarela de pagos); hacer pruebas de integración, incluido el comportamiento ante fallas de un servicio externo; desplegar en el entorno de pruebas
- **Salidas:** Sistema integrado, informe de pruebas de integración
- **Recursos:** Entornos de pruebas (6.2.2), acceso a las APIs de los proveedores, equipo de desarrollo

## Proceso: 6.4.9 Verificación

- **Entradas:** Sistema integrado, `[RF]` con criterios de aceptación, `[RNF]` con métrica y umbral
- **Actividades:** Planificar las pruebas; ejecutar pruebas funcionales contra los criterios de aceptación; ejecutar pruebas de rendimiento (≤ 2 s, ≤ 300 ms), seguridad (TLS 1.3, 2FA), accesibilidad (WCAG AA) y compatibilidad de navegadores; registrar y seguir los defectos (vuelven a 6.4.7)
- **Salidas:** Informes de verificación, defectos registrados y corregidos, evidencia del cumplimiento de cada requisito
- **Recursos:** Equipo de pruebas, herramientas de pruebas funcionales y de carga, entorno de pruebas

## Proceso: 6.4.11 Validación

- **Entradas:** Sistema verificado, criterios de aceptación de la beta (`01`, sección 3), necesidades `N-XX` y `NI-XX`
- **Actividades:** Incremento 1: beta con usuarios selectos de cada tipo de actor, medición del porcentaje de historias de usuario resueltas (≥ 70 %), encuesta SUS y encuesta de satisfacción tras una hora de uso (`RF-04`), visto bueno del cliente. Incremento 2: aceptación final del cliente
- **Salidas:** Informe de validación, decisión de visto bueno o aceptación final, ajustes para el siguiente incremento
- **Recursos:** Usuarios selectos de los cinco actores, encuestas SUS y de satisfacción, entorno de la beta

