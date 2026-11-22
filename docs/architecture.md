# Arquitectura — TDL

Arquitectura de alto nivel aprobada en el documento de requisitos inicial. Los detalles de cada componente se definirán en especificaciones y planes técnicos.

## Modelo general

Cliente-servidor.

- **Cliente Flutter** (Android, Windows, macOS): interfaz, interacción con el usuario, almacenamiento local, operaciones sin conexión, registro de cambios pendientes y notificaciones locales.
- **Backend FastAPI**: lógica central, autenticación, autorización, sincronización, persistencia central, colaboración y envío de notificaciones remotas.
- **PostgreSQL**: almacenamiento central persistente.

## Componentes del cliente

- Interfaz de usuario.
- Estado de la aplicación (Riverpod).
- Navegación (GoRouter).
- Repositorios y lógica de negocio fuera de los widgets.
- Persistencia local (Drift sobre SQLite), que conserva cambios pendientes de sincronización.
- Sincronización con el backend (componente independiente).
- Comunicación HTTP (Dio).
- Notificaciones locales.

## Componentes del backend

Organizado por dominios, sin una estructura monolítica desordenada:

- Autenticación.
- Usuarios.
- Dispositivos.
- Tareas y subtareas.
- Agendas y proyectos.
- Compartición y permisos.
- Sincronización.
- Notificaciones.
- Configuración.

Los dominios pueden crecer mediante especificaciones aprobadas. La estructura definitiva se decidirá en el plan técnico, evitando capas que no aporten valor.

## Persistencia

- PostgreSQL es la fuente central persistente.
- SQLAlchemy separa la persistencia de la lógica de negocio y de los endpoints.
- Alembic gestiona todas las migraciones versionadas.
- Drift gestiona la base local del cliente.

## Comunicación

- REST para operaciones convencionales: recursos, autenticación, dispositivos, permisos y sincronización.
- WebSockets solo para necesidades reales de tiempo real, como cambios en recursos compartidos. No se utilizarán para operaciones que puedan resolverse con REST.

## Notificaciones

- Locales: generadas por el dispositivo para recordatorios y actividades programadas, sin depender de envíos continuos del backend.
- Remotas: generadas por el backend mediante Firebase Cloud Messaging. El backend decide los destinatarios de los eventos colaborativos; el cliente no decide arbitrariamente.

## Infraestructura

- VPS o servidor cloud.
- Docker para entornos reproducibles de los servicios.
- Reverse proxy con HTTPS.
- Backup y recuperación con validación de restauración. Frecuencia, retención y ubicación pendientes.

## Pendiente de definir

- Estrategia de sincronización y contratos.
- Política de resolución de conflictos.
- Modelo de permisos.
- Representación de fechas y zonas horarias.
- Entidades de organización y sus relaciones.
- Método de vinculación de dispositivos.
