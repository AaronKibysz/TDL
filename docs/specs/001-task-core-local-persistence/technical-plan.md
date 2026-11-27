# Plan técnico 001 — Núcleo de tareas y persistencia local

## Metadata

- Spec: `docs/specs/001-task-core-local-persistence/spec.md` (Plan Approved)
- Nivel: C
- Estado: Plan Approved (con la opción B de RNF-2 y las decisiones 1 a 8 aceptadas por el usuario)
- Fecha de aprobación del plan: aprobado por el usuario; implementación pausada antes de crear el proyecto

## Resumen de la solución

Aplicación Flutter sin backend. Las tareas se guardan en una base SQLite local gestionada con Drift. La lógica de negocio (validación, transiciones de estado, orden y filtro) vive en código Dart puro, sin dependencias de Flutter, y se prueba de forma aislada. Riverpod expone el estado a la interfaz. La interfaz no accede directamente a la base de datos.

Como esta funcionalidad no tiene red, no se introduce Dio ni ningún otro cliente HTTP.

## Alternativas consideradas

- **Guardar en archivos JSON en vez de SQLite:** descartada. Las operaciones atómicas por tarea, las consultas por estado y la futura sincronización se resuelven mejor con una base de datos. Además, Drift es el stack aprobado.
- **Modelar eliminaciones con marcas de borrado (tombstones) desde ahora:** descartada. La spec exige eliminación definitiva y no hay sincronización. Añadirlas ahora sería complejidad prematura. La spec de sincronización decidirá si hace falta una migración.

## Arquitectura involucrada

Solo cliente. Se sigue la separación de `docs/architecture.md` y de la constitución (sección 3):

- **Presentación:** pantallas y widgets. No contienen reglas de negocio.
- **Aplicación:** controladores de Riverpod que coordinan las operaciones y el estado de la vista.
- **Dominio:** modelo de tarea, validaciones, reglas de transición y criterios de orden y filtro. Sin dependencias de Flutter ni de la base de datos.
- **Datos:** implementación del repositorio sobre Drift. Es la única parte que conoce SQLite.

## Ubicación del código

Se propone un proyecto Flutter en `client/`, dentro del repositorio. Esto deja espacio para `backend/` en fases posteriores. **Requiere confirmación** (ver decisiones pendientes).

## Componentes afectados

| Componente | Capa | Cambio | Responsabilidad |
|---|---|---|---|
| `Task` | Dominio | Nuevo | Modelo inmutable de tarea (campos de la spec). |
| `TaskValidation` | Dominio | Nuevo | Recorte de espacios, límites de longitud (RF-3 a RF-5). |
| `TaskRepository` | Dominio | Nuevo | Contrato de acceso a tareas. |
| `TaskListCriteria` | Dominio | Nuevo | Orden (RF-10) y filtro (RF-11) como valores. |
| `TaskStorage` | Datos | Nuevo | Base Drift: tabla, apertura y migraciones. |
| `DriftTaskRepository` | Datos | Nuevo | Implementa `TaskRepository` sobre Drift. |
| `TaskListController` | Aplicación | Nuevo | Estado de la lista, orden, filtro, carga y errores. |
| `TaskEditorController` | Aplicación | Nuevo | Creación y edición con validación y confirmación. |
| `Clock` e `IdGenerator` | Aplicación | Nuevo | Fuentes de fecha e identificador inyectables para pruebas. |
| Pantallas de lista, detalle, edición y creación | Presentación | Nuevo | Interfaz de la spec. |
| Router | Presentación | Nuevo | Navegación con GoRouter. |

## Archivos

Estructura propuesta bajo `client/`. Solo se crearán tras la aprobación del plan.

- **Crear (configuración):** `client/pubspec.yaml`, `client/analysis_options.yaml`, y los archivos generados por Flutter para cada plataforma objetivo.
- **Crear (dominio):** `client/lib/features/tasks/domain/task.dart`, `task_validation.dart`, `task_repository.dart`, `task_list_criteria.dart`.
- **Crear (datos):** `client/lib/features/tasks/data/task_database.dart`, `drift_task_repository.dart`.
- **Crear (aplicación):** `client/lib/features/tasks/application/task_list_controller.dart`, `task_editor_controller.dart`, `task_providers.dart`.
- **Crear (núcleo compartido):** `client/lib/core/clock.dart`, `client/lib/core/id_generator.dart`.
- **Crear (presentación):** `client/lib/features/tasks/presentation/task_list_screen.dart`, `task_detail_screen.dart`, `task_form_screen.dart`, y widgets necesarios.
- **Crear (aplicación general):** `client/lib/app/router.dart`, `client/lib/main.dart`.
- **Crear (pruebas):** `client/test/` con pruebas de dominio, datos, aplicación y widgets (ver plan de pruebas).
- **Modificar:** `README.md` (comandos reales una vez verificados), `tasks.md` de la spec, `MEMORY.md` al cerrar.
- **No modificar:** `docs/`, salvo estados y `README.md` según el workflow.

## Interfaces y contratos

- `TaskRepository` expone operaciones para listar, obtener, crear, actualizar, eliminar y observar cambios. La observación permite que la lista se actualice sin recargar manualmente.
- `TaskValidation` devuelve un resultado de validación con el motivo del rechazo: título vacío, título demasiado largo o descripción demasiado larga. La interfaz traduce el motivo a un mensaje en español.
- Las fuentes de fecha e identificador se inyectan para que las pruebas sean deterministas.

No hay contratos de red ni de API en esta spec.

## Modelos y persistencia

Modelo de tarea según la spec: identificador, título, descripción opcional, estado (pendiente o completada), fecha de creación y fecha de modificación.

Decisiones:

- **Identificador:** UUID v4 generado en el dispositivo (RF-30). Se usa el paquete `uuid`, una dependencia nueva (ver dependencias).
- **Fechas:** se guardan como instantes UTC (RF-33). Se convierten a la zona horaria del dispositivo solo al mostrarlas.
- **Estado:** booleano de completada. Con dos estados, no hace falta una enumeración.
- **Descripción:** se guarda como nulo cuando está vacía, para distinguir «sin descripción» (RF-18).
- **Esquema:** una sola tabla de tareas, versión de esquema 1. Los cambios futuros se hacen con migraciones de Drift, versionadas y probadas. La constitución exige migraciones versionadas; aquí se aplican a la base local.
- **Índices:** ninguno en esta fase. La cantidad de tareas no tiene límite definido y no se optimiza sin evidencia.
- **Ubicación del archivo:** directorio de datos de la aplicación del sistema operativo, nunca un directorio temporal ni una ruta visible al usuario.

Eliminación: `DELETE` dentro de una transacción. No hay copia ni marca de borrado (RF-25).

Creación, edición, completar y reabrir: cada operación es una transacción de una sola fila (RNF-4).

## Sincronización y funcionamiento sin conexión

No aplica sincronización. Todas las operaciones son locales (RF-28). La sincronización futura usará los identificadores (RF-30) y las fechas de modificación. Si necesita registrar eliminaciones, lo hará con su propia migración.

## Seguridad y privacidad

- Ningún dato de tarea sale del dispositivo (RF-29). La aplicación no incluye ningún paquete de red en esta fase.
- El cifrado local no se implementa (decisión 5 de la spec). Riesgo aceptado y registrado.
- Los datos no se escriben en registros. No se incluye ningún sistema de registro de eventos en esta fase; si se añade, no deberá incluir títulos ni descripciones.
- La interfaz no muestra detalles técnicos de errores de almacenamiento al usuario. Los mensajes son comprensibles y los detalles técnicos no se registran con contenido de tareas.

## Dependencias

Nuevas, propuestas. Versiones a fijar al instalar; no se han verificado todavía.

| Paquete | Uso | Justificación |
|---|---|---|
| `flutter_riverpod` | Estado | Stack aprobado. |
| `go_router` | Navegación | Stack aprobado. |
| `drift` y `drift_flutter` | Base local SQLite | Stack aprobado. `drift_flutter` simplifica la apertura en las tres plataformas. |
| `freezed_annotation` | Modelo `Task` inmutable | Stack aprobado, usado para un modelo de valor con `copyWith`. |
| `uuid` | Identificadores | Generación de UUID v4 en el dispositivo. Sin esta dependencia habría que implementar un generador de identificadores. |
| `build_runner`, `drift_dev`, `freezed` (dev) | Generación de código | Requeridos por Drift y Freezed. |
| `flutter_lints` (dev) | Análisis estático | Reglas base de Dart. |

No se incluyen `dio`, `firebase_*` ni `flutter_local_notifications`: pertenecen a fases posteriores.

## Manejo de errores

- **Validación** (título vacío, límites): errores de dominio. El controlador no guarda y la interfaz muestra el mensaje (RF-3, RF-5, RF-16).
- **Escritura fallida** (RF-31): la transacción se revierte. El controlador vuelve al estado anterior y muestra un aviso. La lista no muestra la operación como realizada.
- **Lectura fallida al iniciar** (RF-32): la aplicación muestra un error con opción de reintentar. No se borra ni se recrea el archivo de la base de datos. Esto es importante: una base dañada no se sobrescribe automáticamente.
- **Errores inesperados:** se capturan en el límite de la aplicación, se muestran de forma comprensible y no imprimen contenido de tareas.

## Compatibilidad

- Plataformas: Android, Windows y macOS (RNF-2).
- Primera versión: no hay datos previos que migrar.
- No se mantiene compatibilidad con versiones anteriores de la aplicación, porque no existen.

## Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Flutter no está instalado en el equipo. | Confirmada | Bloquea la implementación. | Requiere autorización para instalarlo. |
| Diferencias de Drift o SQLite entre plataformas. | Media | Alto | Pruebas de persistencia en cada plataforma antes de cerrar. |
| Verificar «pruebas en las tres plataformas» con `flutter test`, que se ejecuta en el equipo anfitrión. | Alta | Medio | Ver decisión pendiente 2. |
| Recuento de caracteres: Dart cuenta unidades UTF-16, no caracteres visibles. | Alta | Medio | El límite se cuenta en puntos de código Unicode (`runes`). Los caracteres compuestos por varios puntos de código cuentan como varios. Documentado en la decisión 4. |
| Archivo de base de datos dañado. | Baja | Alto | Mensaje de error sin borrar el archivo (RF-32). Prueba específica. |
| Interrupción durante una escritura. | Baja | Alto | Transacciones (RNF-4). Prueba de fallo simulado. |
| La futura sincronización necesite marcas de borrado. | Media | Medio | Fuera de alcance. Se resolverá con migración en su spec. |

## Decisiones técnicas

Propuestas de este plan que necesitan aprobación. Si se aprueban, cada una queda registrada aquí.

1. **Stack local:** Drift sobre SQLite, sin otra capa de persistencia.
2. **Identificadores:** UUID v4 generados en el dispositivo.
3. **Fechas:** instantes UTC almacenados; visualización en zona local.
4. **Límites de longitud:** se cuentan en puntos de código Unicode, con 200 caracteres para el título y 2.000 para la descripción.
5. **Eliminación:** borrado definitivo sin marcas de borrado.
6. **Orden y filtro:** valores en memoria, sin persistencia entre reinicios (RF-13).
7. **Sin cliente HTTP ni red:** no se incluye Dio en esta fase.
8. **Ubicación:** proyecto Flutter en `client/`.

Decisiones pendientes del usuario (resueltas):

1. **Ubicación del proyecto:** confirmado `client/`.
2. **Alcance de las pruebas automatizadas en las tres plataformas (RNF-2):** aprobada la opción B (enmienda a la spec).
3. **Instalación de Flutter:** autorizada; no compatible con el equipo actual (macOS 12.7.6). Se retoma en un equipo nuevo.
4. **Ruta de los datos:** confirmado el directorio de datos de la aplicación del sistema.

## Plan de pruebas

Pruebas y su correspondencia con los criterios de aceptación.

- **Dominio (pruebas unitarias):** validación de título y descripción, recorte, límites exactos (200 y 2.000 puntos de código), caracteres compuestos. Transiciones de estado y que completar o reabrir sin cambio no modifica la fecha (CA-3, CA-5, CA-7, CA-23). Orden por los tres criterios, desempate y orden predeterminado (CA-19), filtros (CA-20).
- **Datos (pruebas de integración con base temporal):** creación, lectura, edición, cambio de estado y eliminación definitiva (CA-1, CA-4, CA-8). Persistencia tras cerrar y reabrir la base (CA-13). Fallo simulado de escritura sin cambios parciales (CA-16, CA-11). Archivo dañado: error y archivo sin modificar (CA-17). Identificadores únicos y generados sin red (CA-25).
- **Aplicación (pruebas unitarias con sustitutos):** controladores para validación, errores de escritura, orden y filtro restablecidos al reiniciar la aplicación (CA-21), mensaje de filtro vacío (CA-22).
- **Widgets:** estado vacío (CA-18), mensaje de límite (CA-3), eliminación con confirmación y cancelación (CA-8, CA-9), descarte de edición (CA-6), visualización de fechas (CA-24), etiquetas accesibles (RNF-3). Eliminar una tarea abierta para edición (CA-12).
- **Sin conexión (CA-14):** las pruebas se ejecutan sin red. Además, se verifica manualmente con la red desactivada en macOS.
- **Sin tráfico de datos (CA-15):** verificación estática (no hay paquetes de red en `pubspec.yaml`) y prueba manual con monitorización de red en macOS. Limitación: no hay una prueba automatizada de tráfico en todas las plataformas.
- **Calidad:** `dart analyze` sin errores y `dart format` aplicado.
- **Build:** compilación en las plataformas objetivo.

Las pruebas que no pueden ejecutarse en este equipo se marcan como pendientes y no se dan por aprobadas.

## Orden de implementación

Solo tras aprobar el plan y resolver las decisiones pendientes.

1. Instalar y verificar el toolchain en un equipo compatible (autorizado) y crear el proyecto en `client/`.
2. Dominio: modelo, validación, contrato del repositorio y criterios. Pruebas unitarias.
3. Datos: base Drift, repositorio, transacciones. Pruebas de persistencia, fallo y archivo dañado.
4. Aplicación: controladores de lista y editor. Pruebas de estado.
5. Presentación: router, lista, detalle, creación, edición, confirmación de eliminación, estados vacío y de filtro. Pruebas de widgets.
6. Verificación completa: análisis, pruebas, compilación, prueba manual sin red y registro de resultados en la trazabilidad de la spec.

Cada paso termina cuando sus pruebas pasan. No se avanza con pruebas fallando.

## Condiciones de finalización

- Plan aprobado, con las decisiones pendientes resueltas.
- Los criterios de aceptación tienen una prueba o una verificación manual registradas en la trazabilidad de la spec.
- `dart analyze` y las pruebas pasan. Las que no se ejecutan se documentan como pendientes.
- La spec pasa a Verified solo con evidencia.
