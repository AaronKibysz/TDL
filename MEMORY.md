# MEMORY.md — TDL

## Decisiones confirmadas

- Aplicación de organización personal y colaborativa; nombre de trabajo «TDL».
- Cliente Flutter/Dart para Android, Windows y macOS.
- Backend Python/FastAPI con PostgreSQL y SQLAlchemy; migraciones con Alembic.
- Base local con SQLite mediante Drift; funcionamiento offline-first.
- Gestión de estado con Riverpod, navegación con GoRouter, HTTP con Dio, modelos con Freezed.
- REST para operaciones convencionales; WebSockets solo cuando exista necesidad real.
- Notificaciones locales con Flutter Local Notifications y remotas con Firebase Cloud Messaging.
- Infraestructura en VPS o cloud con Docker y reverse proxy con HTTPS.
- Pruebas con Pytest, Flutter Test y Ruff.
- Privacidad por defecto; el backend valida permisos en cada operación.
- Desarrollo con SDD: ninguna funcionalidad se implementa sin especificación aprobada.
- Documentación en español; código en inglés.
- Sin operaciones Git sin autorización explícita.

## Estado actual

Fase 0: base documental y metodológica creada. No existe código de aplicación ni especificaciones aprobadas.

## Pendiente de decidir

- Alcance del primer incremento (MVP) y orden de las funcionalidades.
- Entidades de organización (listas, agendas, proyectos, categorías, etiquetas) y sus diferencias.
- Profundidad y comportamiento de las subtareas.
- Representación de fechas, horarios y zonas horarias.
- Estrategia de sincronización y política de conflictos.
- Niveles de permisos y flujo de invitaciones.
- Método de vinculación de dispositivos (código, QR, enlace o correo).
- Soporte de iOS y tablets.
- Nombre definitivo del producto y licencia.

## Próximos pasos

1. Elegir la primera funcionalidad a especificar.
2. Redactar su especificación con `skills/spec-generator/SKILL.md`.
3. Aprobar explícitamente la especificación antes de planificar su implementación.

## Problemas conocidos

- El repositorio no tiene commits todavía.
- Los documentos de referencia se adaptaron desde DEVPulse; su contenido específico (monitorización de OpenCode) se ha eliminado. Revisar la constitución y las plantillas tras las primeras especificaciones.

## Referencias

- `AGENTS.md`
- `docs/constitution.md`
- `docs/architecture.md`
- `docs/decisions/ADR-001-stack-flutter-fastapi.md`
- `docs/specs/README.md`
- `tasks.md`

## Última actualización

2026-11-22: documentación inicial creada en Fase 0.
