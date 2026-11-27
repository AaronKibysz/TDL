# Tareas — TDL (seguimiento macro)

Seguimiento de alto nivel. El checklist técnico de cada funcionalidad vive en `docs/specs/NNN-nombre/tasks.md`; no se duplica aquí.

## Fases

| Fase | Descripción | Estado |
|---|---|---|
| 0 | Preparación: documentación, workflow SDD y sistema de contexto | Completada |
| 1 | Organización personal (tareas, fechas, estados, organización) | En curso (spec 001 Plan Approved; implementación pausada por entorno) |
| 2 | Cuentas, backend y dispositivos | Pendiente |
| 3 | Sincronización y funcionamiento offline | Pendiente |
| 4 | Colaboración y compartición | Pendiente |
| 5 | Notificaciones | Pendiente |

Las fases son orientativas y no constituyen un roadmap aprobado. Ver `docs/workflow.md`.

## Specs

| ID | Funcionalidad | Nivel | Estado |
|---|---|---|---|
| 001 | Núcleo de tareas y persistencia local | C | Plan Approved |

Estados posibles: `docs/workflow.md`, sección 3.

## Hitos

- [x] Primera funcionalidad especificada y aprobada.
- [x] Primer plan técnico aprobado.
- [ ] Primera funcionalidad verificada.

## Bloqueos

- Entorno: el equipo actual (macOS 12.7.6, Intel) no ejecuta Flutter reciente ni tiene Xcode. Detalle en `docs/specs/001-task-core-local-persistence/context.md`.

## Próximo paso

Instalar el entorno en un equipo compatible, crear `tasks.md` de la spec 001 y crear el proyecto `client/`.
