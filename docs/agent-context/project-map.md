# Mapa del proyecto — TDL

Índice de navegación. Describe dónde está cada cosa, no su contenido. Actualizar cuando se añada, mueva o elimine un documento o un área.

## Documentos de referencia

| Ruta | Propósito |
|---|---|
| `README.md` | Descripción, estado, stack y estructura del repositorio. |
| `AGENTS.md` | Reglas operativas y punto de entrada para agentes. |
| `MEMORY.md` | Memoria persistente: decisiones, estado, pendientes. |
| `tasks.md` | Seguimiento macro del proyecto. |
| `docs/workflow.md` | Workflow SDD, niveles de trabajo, estados y aprobaciones. |
| `docs/constitution.md` | Principios innegociables. |
| `docs/architecture.md` | Arquitectura de alto nivel. |
| `docs/decisions/` | ADRs de decisiones técnicas significativas. |
| `docs/specs/README.md` | Convenciones y estado de las especificaciones. |
| `docs/specs/NNN-nombre/` | Spec, plan técnico, tareas y contexto de cada funcionalidad. Existe `001-task-core-local-persistence` (Plan Approved). |
| `docs/agent-context/` | Sistema de contexto para agentes y plantillas de briefs. |
| `skills/spec-generator/SKILL.md` | Procedimiento para redactar y revisar specs. |
| `skills/spec-generator/spec-template.md` | Plantilla de spec. |
| `skills/spec-generator/technical-plan-template.md` | Plantilla de plan técnico. |

## Plantillas de agentes

| Ruta | Uso |
|---|---|
| `docs/agent-context/task-brief-template.md` | Cambios de nivel A. |
| `docs/agent-context/session-brief-template.md` | Cierre, interrupción o delegación de sesión. |
| `docs/agent-context/task-context-template.md` | `context.md` de tareas de nivel C o de varias sesiones. |
| `docs/agent-context/prompts.md` | Instrucciones reutilizables para iniciar, retomar y delegar. |

## Código

No existe código de aplicación todavía. Este apartado se completará cuando se apruebe el plan técnico de la primera funcionalidad.

## Áreas previstas

Áreas definidas por la arquitectura aprobada. **Ninguna tiene código ni rutas todavía.** No crear contextos de área hasta que existan.

| Área | Lado | Referencia |
|---|---|---|
| Interfaz (UI) | Cliente | `docs/architecture.md` |
| Estado y repositorios | Cliente | `docs/architecture.md` |
| Persistencia local | Cliente | `docs/architecture.md` |
| Sincronización | Cliente y backend | `docs/architecture.md` |
| Comunicación HTTP | Cliente | `docs/architecture.md` |
| Notificaciones | Cliente y backend | `docs/architecture.md` |
| Autenticación y dispositivos | Backend | `docs/architecture.md` |
| Tareas, subtareas, agendas y proyectos | Backend | `docs/architecture.md` |
| Compartición y permisos | Backend | `docs/architecture.md` |
| Persistencia central y migraciones | Backend | `docs/architecture.md` |
| Infraestructura | Despliegue | `docs/architecture.md` |

## Especificaciones

Consultar `docs/specs/README.md` para el estado de cada spec. Existe la spec 001 (Plan Approved).
