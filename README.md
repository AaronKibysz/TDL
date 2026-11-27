# TDL

> Nombre de trabajo. El nombre definitivo del producto está pendiente de decisión.

Aplicación de organización personal y colaborativa para gestionar tareas, agendas, proyectos y actividades desde distintos dispositivos, con funcionamiento sin conexión, sincronización confiable, privacidad y control sobre la información compartida.

## Estado actual del desarrollo

Fase 0: preparación del proyecto y de la metodología de desarrollo (SDD).

No existe todavía código de aplicación. No hay instalador, ejecutable ni comandos de desarrollo verificados.

## Objetivo

Construir progresivamente una plataforma de productividad personal que sea:

- Fácil de usar, con interfaz minimalista y moderna.
- Multiplataforma: Android, Windows y macOS.
- Accesible desde varios dispositivos de una misma cuenta.
- Usable sin conexión, con sincronización posterior.
- Privada por defecto, con compartición selectiva de recursos.
- Extensible sin rehacer su estructura principal.

## Funcionalidades

Las siguientes funcionalidades son objetivos generales del proyecto. **Ninguna está aprobada todavía ni forma parte de un MVP definido.** Cada una se especificará y aprobará antes de implementarse.

- Gestión de tareas: crear, ver, editar, completar y eliminar.
- Subtareas.
- Organización mediante listas, agendas, proyectos u otras estructuras (pendiente de definir).
- Fechas, horarios y recordatorios.
- Funcionamiento sin conexión y sincronización entre dispositivos.
- Cuentas de usuario y vinculación de dispositivos.
- Compartición selectiva con otros usuarios, con permisos.
- Notificaciones locales y remotas.

## Stack tecnológico aprobado

| Área | Tecnología |
|---|---|
| Cliente | Flutter, Dart, Riverpod, GoRouter, Dio, Freezed, Drift (SQLite) |
| Backend | Python, FastAPI, SQLAlchemy, Alembic |
| Base de datos central | PostgreSQL |
| API | REST y WebSockets (solo cuando exista necesidad real de tiempo real) |
| Notificaciones | Flutter Local Notifications, Firebase Cloud Messaging |
| Infraestructura | VPS o servidor cloud, Docker, reverse proxy con HTTPS |
| Pruebas | Pytest (backend), Flutter Test (cliente), Ruff (calidad Python) |
| Control de versiones | Git, GitHub |

Decisión registrada en `docs/decisions/ADR-001-stack-flutter-fastapi.md`.

## Arquitectura

Modelo cliente-servidor. Resumen en `docs/architecture.md`.

## Estructura del repositorio

```
TDL/
├── README.md
├── AGENTS.md
├── MEMORY.md
├── tasks.md
├── docs/
│   ├── constitution.md
│   ├── architecture.md
│   ├── workflow.md
│   ├── agent-context/
│   ├── decisions/
│   └── specs/
└── skills/
    └── spec-generator/
        ├── SKILL.md
        ├── spec-template.md
        └── technical-plan-template.md
```

Esta estructura describe solo lo existente. El código se añadirá cuando exista un plan técnico aprobado.

## Requisitos, instalación, configuración y ejecución

Pendientes. Se documentarán cuando existan los proyectos ejecutables y sus comandos hayan sido verificados.

## Testing

Pendiente. Se utilizarán Pytest para el backend y Flutter Test para el cliente. Las pruebas de privacidad, permisos, sincronización, offline, conflictos y vinculación de dispositivos tendrán prioridad.

## Documentación

- `docs/workflow.md`: proceso de desarrollo, niveles de trabajo, estados y aprobaciones.
- `docs/constitution.md`: principios del proyecto.
- `docs/architecture.md`: arquitectura de alto nivel.
- `docs/decisions/`: decisiones técnicas registradas.
- `docs/specs/`: especificaciones funcionales y sus planes.
- `docs/agent-context/`: contexto y plantillas para agentes.
- `skills/spec-generator/`: procedimiento y plantillas de especificaciones y planes.
- `AGENTS.md`: reglas operativas para agentes.
- `MEMORY.md`: memoria persistente del proyecto.
- `tasks.md`: seguimiento macro del proyecto.

## Metodología

Desarrollo guiado por especificaciones (Spec-Driven Development). El proceso completo está en `docs/workflow.md`.

## Privacidad y seguridad

- Los datos personales son privados por defecto.
- Compartir un recurso no expone otros recursos del usuario.
- El backend valida permisos en cada operación.
- Comunicación mediante HTTPS.
- Credenciales y tokens nunca se almacenan en texto plano.

## Licencia

Pendiente de decidir.
