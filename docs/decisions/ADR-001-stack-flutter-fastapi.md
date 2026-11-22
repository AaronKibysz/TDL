# ADR-001 — Stack tecnológico base

## Estado

Aceptada, según el documento de requisitos iniciales aprobado por el usuario.

## Contexto

TDL necesita clientes para Android, Windows y macOS con funcionamiento sin conexión, un backend central para sincronización y colaboración, y una base de código mantenible por una sola persona en fases iniciales.

## Decisión

- **Cliente:** Flutter con Dart, Riverpod, GoRouter, Dio, Freezed y Drift (SQLite).
- **Backend:** Python con FastAPI, SQLAlchemy y Alembic.
- **Base central:** PostgreSQL.
- **Pruebas:** Pytest (backend), Flutter Test (cliente) y Ruff (calidad de Python).
- **Notificaciones:** Flutter Local Notifications y Firebase Cloud Messaging.
- **Infraestructura:** VPS o cloud con Docker y reverse proxy con HTTPS.

## Motivos

- Flutter permite una base de código compartida para las plataformas objetivo.
- Drift proporciona persistencia local tipada con SQLite para el funcionamiento sin conexión.
- FastAPI y Python permiten un backend tipado, documentado y fácil de probar.
- PostgreSQL ofrece integridad referencial para datos relacionales y colaborativos.
- SQLAlchemy y Alembic permiten migraciones versionadas.

## Consecuencias

- Dos ecosistemas de lenguaje (Dart y Python) que deben mantener consistentes los contratos de la API.
- Los modelos Freezed del cliente deben alinearse con los contratos del backend.
- Cualquier sustitución de una tecnología aprobada requiere un análisis documentado y autorización previa, según la sección 16 del documento de requisitos.

## Alternativas no adoptadas

No se evaluaron alternativas formalmente en esta fase. Cualquier cambio posterior se documentará en un nuevo ADR.
