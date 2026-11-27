# Constitución — TDL

Principios innegociables que toda especificación, plan, tarea e implementación del proyecto debe cumplir.

## 1. Simplicidad y complejidad justificada

Utilizar el stack aprobado y evitar dependencias, abstracciones, servicios y capas que no aporten valor real en la etapa actual.

No introducir microservicios, sistemas distribuidos ni infraestructura adicional sin una necesidad demostrada.

No agregar una dependencia sin justificar su necesidad técnica, su impacto en el tamaño de la aplicación, en el mantenimiento y en la seguridad.

No aplicar patrones arquitectónicos por popularidad. La arquitectura debe resolver problemas reales del proyecto.

## 2. La especificación aprobada es el contrato

Ningún comportamiento nuevo debe implementarse si no está contemplado en una especificación aprobada explícitamente por el usuario. Las excepciones y el proceso completo están en `docs/workflow.md`.

Si falta una decisión que pueda cambiar el comportamiento esperado, el alcance, la privacidad o la arquitectura, detener el trabajo y consultar al usuario. No convertir suposiciones en requisitos.

Las especificaciones describen qué debe hacer el sistema y por qué. Los planes técnicos describen cómo implementarlo.

No implementar funcionalidades por el simple hecho de ser habituales en aplicaciones de productividad.

## 3. Separación de responsabilidades

La arquitectura debe distinguir, al menos conceptualmente:

- Interfaz de usuario.
- Estado de la aplicación.
- Lógica de negocio.
- Dominio y modelos.
- Repositorios y acceso a datos.
- Persistencia local.
- Sincronización.
- Comunicación con el backend.
- Autenticación y autorización.
- Notificaciones.
- Configuración.
- Registro de eventos y errores.
- Pruebas.

La lógica de negocio no debe residir en los widgets. La interfaz no debe acceder directamente a la red ni a la base de datos local.

Los módulos del backend se organizan por dominio. Evitar dependencias circulares entre dominios.

## 4. Backend como autoridad

El backend es la autoridad sobre la autenticación, la autorización, la persistencia central y la resolución de sincronización.

Cada operación sobre un recurso debe verificar en el backend los permisos del solicitante. El cliente nunca es la única fuente para decidir si un usuario puede ver, editar o administrar un recurso.

La ocultación de elementos en la interfaz no constituye una medida de privacidad.

## 5. Offline-first y protección de datos del usuario

La aplicación debe permitir las operaciones básicas de organización personal sin conexión.

Ningún cambio local pendiente de sincronización puede perderse por un error de red, una interrupción, un cierre inesperado o una sincronización fallida.

Las eliminaciones y modificaciones locales deben quedar registradas hasta que se confirme su sincronización o se resuelvan explícitamente.

No tratar la base de datos local como una caché descartable.

## 6. Sincronización y conflictos explícitos

No asumir que el último cambio recibido debe sobrescribir automáticamente los cambios anteriores.

Los conflictos deben tratarse de forma explícita, predecible y segura. La política concreta de resolución debe definirse en una especificación aprobada antes de implementarse.

Toda operación de sincronización debe evitar duplicación de datos y pérdida silenciosa de información.

## 7. Privacidad por diseño

Los recursos personales permanecen privados salvo que el usuario los comparta explícitamente o exista una regla de acceso autorizada.

Compartir un recurso no debe exponer otros recursos del usuario que no formen parte de lo compartido.

Los registros de la aplicación no deben contener credenciales, tokens, contraseñas ni contenido privado de tareas, salvo que una especificación lo justifique de forma expresa y con un tratamiento seguro.

## 8. Seguridad desde el diseño

La seguridad forma parte de la arquitectura desde el inicio.

- Comunicación cifrada mediante HTTPS en todos los entornos que lo permitan.
- Credenciales y tokens nunca almacenados en texto plano.
- Validación explícita de todos los datos recibidos por el backend y por el cliente.
- Manejo de errores que no revele información sensible.
- Control de dispositivos, sesiones y revocaciones.
- No desactivar mecanismos de autenticación o autorización para facilitar pruebas o desarrollo.

## 9. Pruebas como puerta de entrada

Cada tarea debe contar con las pruebas pertinentes a su alcance desde el inicio, no al final del desarrollo.

Las pruebas prioritarias son las relacionadas con privacidad, acceso a datos, permisos, sincronización, funcionamiento offline, conflictos, vinculación de dispositivos, compartición selectiva y recuperación ante errores.

No declarar una tarea terminada si las pruebas relevantes fallan. No ocultar fallos ni desactivar pruebas para lograr una ejecución satisfactoria.

Si una prueba no puede ejecutarse, documentar el motivo y distinguirla de una prueba aprobada.

Backend: Pytest. Cliente: Flutter Test.

## 10. Integridad temporal

Las fechas y horarios deben interpretarse de forma consistente entre plataformas.

La representación temporal, el tratamiento de zonas horarias y la diferencia entre tareas pendientes, programadas y con fecha límite deben definirse en especificaciones o decisiones documentadas antes de implementarse.

## 11. Migraciones versionadas

Toda modificación estructural del esquema de base de datos central se realiza mediante migraciones versionadas con Alembic.

No modificar manualmente estructuras de base de datos de forma que se pierda la trazabilidad del esquema.

## 12. Documentación y decisiones

Toda decisión arquitectónica importante debe justificarse y documentarse en `docs/decisions/`.

Actualizar la documentación cuando una tarea cambie la arquitectura, las instrucciones de desarrollo, el modelo de datos o el comportamiento especificado.

Distinguir explícitamente entre:

1. Requisitos confirmados.
2. Propuestas.
3. Recomendaciones.
4. Decisiones pendientes.

## 13. Idioma y convenciones

- Código, identificadores, clases, métodos, variables, rutas de API y nombres de módulos en inglés.
- Documentación, especificaciones y textos visibles para el usuario en español, salvo que exista una razón concreta para otro idioma.
- Tipado adecuado en Python y Dart.
- Nombres descriptivos y convenciones coherentes en todo el repositorio.
- Calidad de Python verificada con Ruff.

## 14. Cambios controlados

Trabajar únicamente sobre el alcance de la tarea asignada.

No eliminar archivos, sobrescribir datos, ejecutar operaciones destructivas ni introducir cambios de arquitectura no autorizados.

Antes de finalizar, revisar los cambios y comprobar que no se hayan incorporado funcionalidades fuera de la especificación activa.

## 15. Control del usuario sobre el repositorio

El usuario decide cuándo se modifican el historial, las ramas o el remoto del repositorio. Las reglas operativas están en `AGENTS.md`, sección 4.
