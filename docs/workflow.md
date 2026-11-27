# Workflow de desarrollo — TDL

Este documento es la **única fuente de verdad** del proceso de desarrollo. AGENTS.md, el skill de spec-generator, `docs/specs/README.md` y el README deben remitir aquí y no redefinir el flujo.

## 1. Niveles de trabajo

Antes de empezar, determinar el nivel. Ante la duda, usar el nivel superior.

| Nivel | Criterio | Documentación mínima |
|---|---|---|
| **A — Cambio pequeño** | Afecta a un único componente o función. No cambia comportamiento aprobado, modelos de datos, API, persistencia, autenticación, sincronización ni permisos. | Brief breve (`docs/agent-context/task-brief-template.md`) en la conversación. |
| **B — Funcionalidad intermedia** | Añade comportamiento nuevo o modifica un flujo dentro de un área existente, sin tocar las áreas de nivel C. | Spec, revisada y aprobada (puede ser ligera: se omiten las secciones no aplicables), y plan técnico breve aprobado. |
| **C — Funcionalidad compleja** | Afecta a sincronización, autenticación, dispositivos, compartición, permisos, persistencia central o local, migraciones, notificaciones, o a varias áreas. Cambia la arquitectura. | Spec formal, plan técnico detallado, `tasks.md` de la spec y `context.md`. |

Si durante un cambio de nivel A se descubre un impacto de nivel B o C, detener el trabajo, explicarlo y proponer elevar el nivel. Un cambio de nivel A nunca debe alterar comportamiento aprobado.

## 2. Fases

### Fase 1 — Discovery
- Comprender el problema y el objetivo.
- Identificar actores, restricciones, dependencias y ambigüedades.
- Preguntar al usuario las decisiones funcionales relevantes pendientes, de una en una.
- No asumir comportamientos importantes sin validación.

### Fase 2 — Especificación funcional (`spec.md`)
- Redactar con `skills/spec-generator/spec-template.md`.
- Incluir objetivo, alcance, exclusiones, requisitos (RF/RNF), casos de uso y flujos, casos alternativos y de error, dependencias, restricciones, criterios de aceptación y dudas abiertas.
- Usar EARS en los criterios de aceptación cuando aporte claridad. No forzarlo en requisitos que no lo necesiten.
- Separar requisitos funcionales, no funcionales, restricciones y decisiones de implementación.
- Describir comportamiento, no implementación.

### Fase 3 — Revisión de la spec
- El agente revisa: consistencia, ambigüedades, contradicciones, requisitos no verificables, casos límite, exceso de alcance y criterios de aceptación.
- Presenta los hallazgos con el formato de la sección 5.
- No modifica la spec durante la revisión salvo autorización explícita del usuario.
- Emite un veredicto (sección 5).
- **Punto de aprobación 1:** el usuario aprueba explícitamente la spec.

### Fase 4 — Plan técnico (`technical-plan.md`)
- Solo tras la aprobación de la spec.
- Redactar con `skills/spec-generator/technical-plan-template.md`, proporcional al nivel.
- Incluir componentes, archivos a crear o modificar, contratos, persistencia, orden de implementación, pruebas, riesgos y consideraciones offline, sincronización y seguridad cuando correspondan.
- Trazar cada criterio de aceptación a una prueba prevista.
- **Punto de aprobación 2:** el usuario aprueba explícitamente el plan.

### Fase 5 — Tareas (`tasks.md` de la spec)
- Desglose técnico con estado, dependencias y verificación asociada.
- Es la fuente de verdad del checklist técnico de la spec. No se duplica en el `tasks.md` raíz.

### Fase 6 — Implementación
- Seguir la spec y el plan aprobados. No ampliar el alcance.
- Si el plan resulta incorrecto o incompleto, o hay que alterar comportamiento aprobado: detener la parte afectada, explicar el problema y su impacto, proponer alternativas y esperar aprobación si la decisión es relevante.
- No modificar silenciosamente requisitos ni decisiones aprobadas.

### Fase 7 — Pruebas y verificación
- Ejecutar las pruebas que correspondan: unitarias, de integración, de widgets, de API, validación de tipos, lint (Ruff en Python), formato, build y pruebas manuales cuando sean necesarias.
- Cada criterio de aceptación debe quedar cubierto por una prueba o por una verificación manual documentada.
- Distinguir pruebas ejecutadas de no ejecutadas. Indicar el motivo de las no ejecutadas.
- Las pruebas de privacidad, permisos, sincronización, offline, conflictos, vinculación de dispositivos, compartición y recuperación tienen prioridad.
- No afirmar que una funcionalidad está verificada sin evidencia.

### Fase 8 — Cierre
- Revisar los cambios y el diff. Verificar que no se haya ampliado el alcance.
- Actualizar el estado de la spec, el plan y `tasks.md`.
- Actualizar `MEMORY.md` solo si se cumple alguna condición de la sección 7.
- Informar con el formato de la sección 8.
- No ejecutar operaciones Git (ver `AGENTS.md`).

## 3. Estados de una spec

| Estado | Significado | Quién lo asigna |
|---|---|---|
| **Draft** | Spec en redacción. No revisada. | Agente |
| **In Review** | Spec presentada para revisión. Sin aprobación. | Agente |
| **Approved** | Spec aprobada explícitamente por el usuario. | Usuario confirma; agente registra |
| **Plan in Review** | Plan técnico presentado para revisión. | Agente |
| **Plan Approved** | Plan aprobado explícitamente por el usuario. Habilita la implementación. | Usuario confirma; agente registra |
| **In Implementation** | Implementación en curso según la spec y el plan aprobados. | Agente |
| **Blocked** | Trabajo detenido. Debe indicar el motivo y la condición de desbloqueo. | Agente |
| **Verified** | Todos los criterios de aceptación verificados con evidencia registrada. | Agente, tras Fase 7 |
| **Archived** | Funcionalidad cancelada, sustituida o retirada. | Usuario |

### Transiciones permitidas

| Desde | Hacia | Requiere aprobación del usuario |
|---|---|---|
| Draft | In Review | No |
| In Review | Approved | **Sí** |
| In Review | Draft | No (correcciones) |
| Approved | Plan in Review | No |
| Plan in Review | Plan Approved | **Sí** |
| Plan in Review | Approved | No (correcciones del plan) |
| Plan Approved | In Implementation | No |
| In Implementation | Verified | No, si todos los criterios tienen evidencia |
| In Implementation / In Review / Plan in Review | Blocked | No |
| Blocked | Estado anterior | No, cuando se cumpla la condición de desbloqueo |
| Verified | Archived | **Sí** |
| Cualquiera | Archived | **Sí** |

Transiciones prohibidas, entre otras:

- Pasar a Approved sin revisión previa y aprobación explícita.
- Pasar a In Implementation sin Plan Approved.
- Pasar a Verified sin evidencia de pruebas.
- Pasar directamente de Blocked a Verified.

Para los niveles A no se crea spec y no aplica esta tabla.

Los estados de plan (Plan in Review, Plan Approved) se registran en la cabecera de `technical-plan.md` y se reflejan en la spec.

### Reflejo en la documentación

- El estado vive en la cabecera de `spec.md` y se refleja en la tabla de `tasks.md` raíz y en `docs/specs/README.md`.
- No duplicar el estado en otros documentos.

## 4. Puntos de aprobación obligatorios

1. Aprobación de la spec (Fase 3).
2. Aprobación del plan técnico (Fase 4).
3. Cualquier cambio de comportamiento aprobado, de alcance o de decisión arquitectónica durante la implementación (Fase 6).
4. Cambio de nivel de trabajo (sección 1).
5. Cualquier operación Git (ver `AGENTS.md`).

La aprobación debe ser explícita. Un silencio, un «sí» a otra pregunta o la existencia de un documento no equivalen a aprobación.

## 5. Revisión de specs y planes

La revisión concluye con un veredicto:

| Veredicto | Estado resultante |
|---|---|
| Aprobada | In Review, a la espera de la aprobación del usuario |
| Aprobada con observaciones menores | In Review, con observaciones listadas |
| Requiere correcciones | Draft |
| Bloqueada por decisiones pendientes | Blocked |

Formato de los hallazgos. Para cada hallazgo:

- **Ubicación:** requisito o sección.
- **Texto original.**
- **Problema:** ambigüedad, contradicción, caso límite, exceso de alcance, criterio no verificable o conflicto con la constitución.
- **Propuesta:** reformulación o alternativa.
- **Justificación.**

Las observaciones se agrupan en cuatro bloques: ambigüedades, contradicciones, casos límite no cubiertos y conflictos con la constitución.

## 6. Contexto del agente

El agente trabaja con contexto progresivo. El procedimiento completo está en `docs/agent-context/README.md`. Resumen: leer `AGENTS.md` y `MEMORY.md`, consultar `docs/agent-context/project-map.md`, leer los artefactos de la tarea y ampliar solo con una dependencia justificada.

## 7. Cuándo actualizar MEMORY.md

Actualizar `MEMORY.md` únicamente cuando ocurra alguno de estos hechos:

- Se toma o cambia una decisión arquitectónica o técnica.
- Se aprueba o cambia una tecnología.
- Cambia una restricción global.
- Cambia la fase del proyecto.
- Se completa un hito relevante.
- Se establece o cambia un workflow.
- Se identifica un bloqueo que afecta al proyecto completo.
- Cambia el próximo paso principal.

No actualizar por cada tarea menor, ni por cada sesión.

## 8. Informe de cierre

Toda tarea termina con:

- Qué se hizo.
- Archivos creados y modificados.
- Pruebas ejecutadas y resultado.
- Pruebas no ejecutadas y motivo.
- Riesgos o limitaciones pendientes.
- Estado final (de la spec, del plan o de la tarea).
- Próximo paso.

No afirmar que una prueba pasó si no se ejecutó.
