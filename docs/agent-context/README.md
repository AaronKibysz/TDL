# Contexto para agentes — TDL

Este directorio define cómo un agente obtiene el contexto necesario para una tarea sin releer el repositorio completo. El proceso de desarrollo está en `docs/workflow.md`; las reglas operativas, en `AGENTS.md`.

## Principio

Contexto mínimo → contexto de tarea → contexto de área → contexto adicional bajo demanda.

El agente no lee el repositorio por defecto. Cada lectura debe estar justificada por la tarea.

## Niveles

### Nivel 0 — Base (siempre)
- `AGENTS.md`: reglas operativas.
- `MEMORY.md`: estado persistente del proyecto.

### Nivel 1 — Mapa
- `docs/agent-context/project-map.md`: índice de documentos, áreas y código. Compacto. Sin contenido duplicado.

### Nivel 2 — Tarea
Según el nivel de trabajo (`docs/workflow.md`, sección 1):

- Nivel A: el brief de la tarea (en la conversación) y los archivos que identifique el agente.
- Nivel B: `spec.md`, `technical-plan.md` y `tasks.md` de la spec.
- Nivel C: lo anterior más `context.md` de la spec.

`context.md` debe ser compacto y apuntar a las fuentes de verdad. No copiar la spec. Plantilla: `docs/agent-context/task-context-template.md`.

### Nivel 3 — Área
Contextos por área (`docs/agent-context/areas/`). **No existen todavía.** Se crearán cuando un área tenga código o documentación suficiente para describirla con precisión. Deben describir propósito, responsabilidades, límites, archivos relevantes, dependencias, reglas, tests y riesgos, sin copiar arquitectura ni MEMORY.

### Nivel 4 — Bajo demanda
Arquitectura, constitución, ADRs, otras specs, código de otros módulos, tests, configuración, modelos o contratos de API.

Ampliar al nivel 4 solo cuando:

- La tarea depende de una decisión arquitectónica.
- Hay dependencia entre áreas.
- Puede cambiar comportamiento compartido.
- Afecta a seguridad, persistencia, sincronización, autenticación, permisos o migraciones.
- Existe una inconsistencia que impide decidir.
- El contexto anterior no basta para resolver la tarea correctamente.

Al ampliar, indicar en el informe qué se leyó y por qué.

## Orden de trabajo

1. Leer `AGENTS.md` y `MEMORY.md`.
2. Identificar la tarea y su nivel de trabajo.
3. Consultar `project-map.md`.
4. Leer los artefactos de la tarea (nivel 2).
5. Localizar los archivos con búsqueda (`glob`, `grep`) antes de leer archivos completos.
6. Leer solo los fragmentos y archivos pertinentes.
7. Ampliar el contexto solo con justificación.
8. Presentar un resumen breve: alcance, estado, archivos previstos, riesgos y siguiente paso.
9. Implementar, verificar y reportar.

## Lectura selectiva de código

Preferir:

- Búsqueda de símbolos, funciones, clases, rutas y referencias.
- Fragmentos concretos.
- Tests relacionados con el cambio.

Evitar:

- Leer directorios completos sin motivo.
- Leer todos los archivos de un módulo por defecto.
- Releer archivos sin cambios desde la última lectura en la misma sesión.
- Leer todas las specs o todos los ADRs para una tarea concreta.
- Recorrer el repositorio para un problema localizado.

Ejemplo: cambiar el color de un botón requiere el componente, sus estilos y sus tests. No requiere backend, base de datos ni sincronización. Si el botón gestiona permisos o estados globales, ampliar según esa dependencia real.

## Documentos de continuidad

| Documento | Cuándo se usa | Dónde vive |
|---|---|---|
| Brief de tarea | Nivel A | En la conversación |
| Brief de sesión | Al cerrar una sesión, al interrumpir o al delegar | En la conversación; si la tarea tiene `context.md`, se reflejan allí su estado y su próximo paso |
| `context.md` | Nivel C o tareas que se extienden en varias sesiones o requieren coordinación | `docs/specs/NNN-nombre/context.md` |

No crear archivos de sesión persistentes. Los detalles de una sesión se pierden si no tienen valor futuro; el estado duradero vive en la spec, el plan, `tasks.md` y `context.md`.

Plantillas:

- `docs/agent-context/task-brief-template.md`
- `docs/agent-context/session-brief-template.md`
- `docs/agent-context/task-context-template.md`

## Delegación a otros agentes

Cuando un agente delega en un subagente, debe entregar:

- Objetivo concreto.
- Alcance y archivos que puede tocar.
- Contexto mínimo necesario, con referencias a las fuentes de verdad.
- Restricciones y dependencias.
- Resultado esperado y tests que debe ejecutar.
- Criterios de finalización.

Un subagente no recibe instrucciones genéricas como «revisa el proyecto».

Reglas:

- No dos agentes modifican los mismos archivos a la vez sin coordinación explícita.
- Un subagente no modifica `MEMORY.md`, la arquitectura, las decisiones ni la constitución salvo que sea parte explícita de su tarea.
- El agente principal integra los resultados y es responsable de la revisión final.

Informe del subagente: qué investigó, qué modificó, archivos involucrados, decisiones tomadas, tests ejecutados, problemas y dependencias detectadas.

## Reglas de mantenimiento

- Un dato vive en una sola fuente. Los demás documentos enlazan.
- `AGENTS.md` debe mantenerse breve.
- Si un documento de este directorio contradice `docs/workflow.md` o `AGENTS.md`, prevalecen estos últimos y el documento debe corregirse.
- No crear áreas, mapas ni contextos para código que no existe.
