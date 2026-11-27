# MEMORY.md — TDL

Memoria persistente del proyecto. Contiene solo información que debe sobrevivir entre sesiones. No es un diario ni un registro de tareas. Reglas de actualización: `docs/workflow.md`, sección 7.

## Decisiones confirmadas

- Aplicación de organización personal y colaborativa; nombre de trabajo «TDL».
- Cliente Flutter/Dart para Android, Windows y macOS.
- Backend Python/FastAPI con PostgreSQL y SQLAlchemy; migraciones con Alembic.
- Base local SQLite mediante Drift; funcionamiento offline-first.
- Riverpod, GoRouter, Dio y Freezed en el cliente.
- REST para operaciones convencionales; WebSockets solo ante una necesidad real de tiempo real.
- Notificaciones locales con Flutter Local Notifications y remotas con Firebase Cloud Messaging.
- Infraestructura en VPS o cloud con Docker y reverse proxy con HTTPS.
- Pruebas con Pytest, Flutter Test y Ruff.
- Privacidad por defecto; el backend valida permisos en cada operación.
- Desarrollo SDD: ninguna funcionalidad se implementa sin spec y plan aprobados (salvo cambios de nivel A).
- Documentación en español; código en inglés.
- Ningún agente ejecuta operaciones Git que modifiquen el repositorio sin autorización explícita.

## Estado actual

- Fase 0: base documental y workflow SDD definidos (`docs/workflow.md`).
- Sistema de contexto para agentes definido (`docs/agent-context/`).
- No existe código de aplicación.
- Spec 001 (Núcleo de tareas y persistencia local): Plan Approved; implementación pausada por entorno.

## Pendiente de decidir

- Entidades de organización (listas, agendas, proyectos, categorías, etiquetas) y sus diferencias.
- Comportamiento de las subtareas.
- Representación de fechas, horarios y zonas horarias.
- Estrategia de sincronización y política de conflictos.
- Niveles de permiso e invitaciones.
- Método de vinculación de dispositivos.
- Soporte de iOS y tablets.
- Nombre definitivo del producto y licencia.

## Próximo paso

Instalar el entorno en un equipo compatible, crear `tasks.md` de la spec 001 y crear el proyecto `client/`.

## Bloqueos

- Entorno de desarrollo: el equipo actual (macOS 12.7.6, Intel) no ejecuta Flutter reciente y no tiene Xcode. La instalación se retoma en un equipo más nuevo. Detalle en `docs/specs/001-task-core-local-persistence/context.md`.
