# Spec 001 — Núcleo de tareas y persistencia local

## Estado

Plan Approved.

Nivel de trabajo: C. Justificación: introduce la persistencia local de datos del usuario, que el workflow (`docs/workflow.md`, sección 1) clasifica como nivel C.

Fecha de aprobación: aprobada explícitamente por el usuario tras la revisión de la versión In Review.

Estados y transiciones: `docs/workflow.md`, sección 3.

## Contexto y objetivo

TDL necesita un núcleo funcional mínimo: que el usuario pueda registrar sus tareas, consultarlas, ordenarlas, filtrarlas, corregirlas, completarlas y eliminarlas, y que esa información permanezca en el dispositivo aunque la aplicación se cierre o no haya conexión a Internet.

Esta spec es la base sobre la que se construirán proyectos, prioridades, fechas, subtareas, recurrencias y sincronización. Por eso debe definir un modelo de tarea y una persistencia local que no obliguen a rehacerlos después. Sin embargo, esta spec no implementa ninguna de esas funcionalidades.

Resultado esperado: el usuario gestiona sus tareas sin conexión y las encuentra tal como las dejó al reabrir la aplicación.

## Usuarios / actores

- **Usuario:** persona que gestiona sus tareas en un único dispositivo. No hay cuentas en esta spec.

## Historias de usuario

- H1: Como usuario, quiero crear una tarea escribiendo solo su título, para registrarla en segundos.
- H2: Como usuario, quiero ver mis tareas y su estado, para saber qué tengo pendiente.
- H3: Como usuario, quiero ordenar y filtrar mis tareas, para encontrar rápidamente lo que necesito.
- H4: Como usuario, quiero editar el título y la descripción de una tarea, para corregirla o ampliarla.
- H5: Como usuario, quiero marcar una tarea como completada y reabrirla después, para reflejar cambios reales en mi trabajo.
- H6: Como usuario, quiero eliminar una tarea que ya no necesito, tras confirmarlo, para mantener la lista limpia.
- H7: Como usuario, quiero que mis tareas sigan disponibles al reiniciar la aplicación y sin conexión, para no depender de Internet.

## Decisiones registradas

Respuestas del usuario a las dudas de la revisión:

1. Los estados de una tarea son **pendiente** y **completada**.
2. La eliminación es **definitiva** tras una confirmación. No hay opción de deshacer ni papelera. (El usuario cambió su respuesta inicial, que incluía la opción de deshacer.)
3. La lista se ordena por **fecha de modificación**, de la más reciente a la más antigua, y el usuario puede elegir el tipo de orden y **filtrar** la lista (RF-10 a RF-14).
4. La longitud máxima del título y de la descripción es la propuesta de RF-5.
5. El **cifrado** de los datos locales se tratará en una spec futura. El usuario acepta el riesgo de que los datos no estén cifrados en esta fase.
6. Se acepta la propuesta de plataformas y formato de fechas (RNF-2 y RF-33).
7. Si se elimina una tarea que está abierta para edición, se descartan los cambios de la edición y la tarea se elimina (CA-12).
8. El criterio de orden y el filtro se mantienen solo mientras la aplicación está abierta. Al reiniciar vuelven a los valores predeterminados (RF-13).
9. El desempate del orden por título se hace por fecha de creación, de la más reciente a la más antigua (casos límite).

## Modelo de tarea (conceptual)

Cada tarea tiene como mínimo:

- Identificador único.
- Título (obligatorio).
- Descripción (opcional).
- Estado: pendiente o completada.
- Fecha de creación.
- Fecha de modificación.

No se definen en esta spec otros campos.

## Requisitos funcionales

### Creación

- RF-1: [Evento] CUANDO el usuario confirma la creación de una tarea con un título válido, EL SISTEMA guardará una tarea nueva en estado pendiente, con un identificador único y con la fecha de creación y la fecha de modificación iguales.
- RF-2: [Ubicuo] EL SISTEMA exigirá únicamente el título para crear una tarea. La descripción será opcional y el usuario podrá omitirla.
- RF-3: [Error] SI el título está vacío o contiene solo espacios en blanco, ENTONCES EL SISTEMA no creará la tarea y mostrará un mensaje que indique que el título es obligatorio.
- RF-4: [Ubicuo] EL SISTEMA eliminará los espacios en blanco al principio y al final del título antes de validarlo y guardarlo.
- RF-5: [Error] SI el título supera 200 caracteres o la descripción supera 2.000 caracteres, ENTONCES EL SISTEMA no guardará los cambios, mostrará el límite correspondiente y no truncará el texto en silencio.

### Visualización

- RF-6: [Ubicuo] EL SISTEMA mostrará en la lista de tareas el título y el estado de cada tarea.
- RF-7: [Evento] CUANDO el usuario abre una tarea, EL SISTEMA mostrará su título, su descripción si existe, su estado, su fecha de creación y su fecha de modificación.
- RF-8: [Estado] MIENTRAS no exista ninguna tarea, EL SISTEMA mostrará un estado vacío que invite a crear la primera tarea.
- RF-9: [Ubicuo] EL SISTEMA distinguirá visualmente las tareas pendientes de las completadas.

### Orden y filtro

- RF-10: [Ubicuo] EL SISTEMA ordenará la lista según uno de los siguientes criterios, elegido por el usuario:
  - Fecha de modificación, de la más reciente a la más antigua. Es el criterio predeterminado.
  - Fecha de creación, de la más reciente a la más antigua.
  - Título, de la A a la Z, sin distinguir mayúsculas de minúsculas.
- RF-11: [Ubicuo] EL SISTEMA permitirá filtrar la lista por **Todas**, **Pendientes** o **Completadas**. El filtro predeterminado es **Todas**.
- RF-12: [Evento] CUANDO el usuario cambia el criterio de orden o el filtro, EL SISTEMA aplicará el cambio de inmediato. El orden y el filtro pueden combinarse.
- RF-13: [Estado] MIENTRAS la aplicación esté abierta, EL SISTEMA mantendrá el criterio de orden y el filtro seleccionados. Al reiniciar la aplicación, volverán a los valores predeterminados.
- RF-14: [Estado] MIENTRAS el filtro activo no tenga tareas, EL SISTEMA mostrará un mensaje distinto del estado vacío de RF-8 que indique que no hay tareas con ese filtro y ofrezca mostrar todas.

### Edición

- RF-15: [Evento] CUANDO el usuario confirma cambios en el título o en la descripción de una tarea, EL SISTEMA guardará los cambios y actualizará la fecha de modificación.
- RF-16: [Error] SI el usuario confirma una edición con el título vacío o con solo espacios, ENTONCES EL SISTEMA conservará el título anterior y mostrará un mensaje que indique que el título es obligatorio.
- RF-17: [Evento] CUANDO el usuario cancela una edición, EL SISTEMA descartará los cambios no confirmados y conservará los valores anteriores.
- RF-18: [Ubicuo] EL SISTEMA permitirá eliminar la descripción de una tarea, dejándola sin descripción.
- RF-19: [Ubicuo] EL SISTEMA no modificará la fecha de modificación de una tarea cuando la acción no cambie ningún dato.

### Estado de la tarea

- RF-20: [Evento] CUANDO el usuario marca una tarea pendiente como completada, EL SISTEMA cambiará su estado a completada y actualizará su fecha de modificación.
- RF-21: [Evento] CUANDO el usuario reabre una tarea completada, EL SISTEMA cambiará su estado a pendiente y actualizará su fecha de modificación.

### Eliminación

- RF-22: [Evento] CUANDO el usuario solicita eliminar una tarea, EL SISTEMA pedirá una confirmación antes de eliminarla.
- RF-23: [Evento] CUANDO el usuario confirma la eliminación de una tarea, EL SISTEMA eliminará la tarea de forma definitiva del almacenamiento local y dejará de mostrarla en la lista.
- RF-24: [Evento] CUANDO el usuario cancela la confirmación de eliminación, EL SISTEMA conservará la tarea sin cambios.
- RF-25: [Ubicuo] EL SISTEMA no ofrecerá opción de deshacer ni conservará copias de las tareas eliminadas. Una tarea eliminada no puede recuperarse desde la aplicación.

### Persistencia local y funcionamiento sin conexión

- RF-26: [Ubicuo] EL SISTEMA guardará las tareas en el almacenamiento local del dispositivo.
- RF-27: [Evento] CUANDO la aplicación se reinicia, EL SISTEMA mostrará las mismas tareas, con el mismo título, descripción, estado y fechas que tenían al cerrarse, sin incluir las tareas eliminadas.
- RF-28: [Estado] MIENTRAS el dispositivo no tenga conexión a Internet, EL SISTEMA permitirá todas las operaciones definidas en RF-1 a RF-25.
- RF-29: [Ubicuo] EL SISTEMA no enviará el contenido de las tareas a ningún servicio externo.
- RF-30: [Ubicuo] EL SISTEMA generará los identificadores de las tareas en el propio dispositivo, sin depender de la conexión ni de ningún servicio.
- RF-31: [Error] SI una operación de escritura local no puede completarse, ENTONCES EL SISTEMA no mostrará la operación como realizada, mantendrá el estado anterior de la tarea afectada e informará al usuario del fallo.
- RF-32: [Error] SI el almacenamiento local no puede leerse al iniciar la aplicación, ENTONCES EL SISTEMA informará del error al usuario y no sobrescribirá ni eliminará los datos existentes.
- RF-33: [Ubicuo] EL SISTEMA registrará las fechas de creación y de modificación como instantes absolutos y las mostrará con fecha y hora en la zona horaria del dispositivo.

## Requisitos no funcionales

- RNF-1: [Privacidad] Las tareas y sus datos no deben transmitirse fuera del dispositivo en esta spec. Verificación: ninguna operación de RF-1 a RF-25 genera tráfico de red que contenga datos de tareas.
- RNF-2: [Plataformas] La funcionalidad debe estar disponible en Android, Windows y macOS. Las pruebas automatizadas (dominio, datos, aplicación y widgets) se ejecutan en el equipo de desarrollo. La compilación se verifica en las tres plataformas. Las pruebas de integración se ejecutan en al menos una plataforma y la verificación manual se realiza en al menos una plataforma. (Enmienda aprobada por el usuario, opción B del plan técnico.)
- RNF-3: [Accesibilidad] Los controles de creación, edición, completar, reabrir, eliminar, confirmar, ordenar y filtrar deben tener una etiqueta accesible que describa su acción. Verificación: revisión mediante lector de pantalla en al menos una plataforma.
- RNF-4: [Consistencia] Un fallo de la aplicación durante una operación de escritura no debe dejar una tarea en un estado intermedio o parcialmente guardado. Verificación: prueba de interrupción simulada en la persistencia.

Las cifras de rendimiento no se incluyen porque no han sido aprobadas.

## Sin conexión y sincronización

- **Comportamiento sin conexión:** completo para todas las operaciones de esta spec (RF-28).
- **Cambios pendientes de sincronización:** no existen en esta spec, porque no hay sincronización. Los identificadores (RF-30) y las fechas de modificación (RF-15, RF-20, RF-21) se definen para que la sincronización futura pueda usarlos.
- **Conflictos entre dispositivos:** no aplica. Las tareas solo existen en un dispositivo.
- **Eliminaciones:** la eliminación definitiva (RF-23) solo afecta al almacenamiento local. Una futura sincronización deberá registrar las eliminaciones para propagarlas; eso se definirá en su propia spec.
- **Pérdida de datos en esta fase:** los datos se conservan en el dispositivo, pero no existe copia de seguridad ni recuperación si la aplicación se desinstala o si se borra el almacenamiento del dispositivo. Una eliminación confirmada tampoco puede revertirse. Esta limitación debe comunicarse al usuario de forma comprensible. Su tratamiento se definirá en una spec posterior.

## Privacidad, permisos y compartición

- No hay cuentas ni permisos en esta spec.
- No hay compartición. Ninguna tarea es visible para otra persona.
- Los datos están en el almacenamiento local del dispositivo. El usuario ha decidido que el cifrado local se trate en una spec futura y acepta el riesgo para esta fase.

## Casos límite

- **Título con espacios al principio y al final:** se eliminan antes de guardar (RF-4).
- **Título vacío o solo espacios:** se rechaza en creación y edición (RF-3, RF-16).
- **Título o descripción por encima del límite:** no se guarda y no se trunca (RF-5).
- **Descripción con saltos de línea:** se admite. Cuenta dentro del límite de 2.000 caracteres.
- **Completar una tarea ya completada, o reabrir una tarea ya pendiente:** la acción no cambia el estado. No modifica la fecha de modificación (RF-19).
- **Confirmar una edición sin cambios:** no modifica la fecha de modificación (RF-19).
- **Cancelar una edición o una confirmación de eliminación:** no modifica la tarea (RF-17, RF-24).
- **Eliminar una tarea que está abierta para edición:** se descartan los cambios no confirmados de la edición y la tarea se elimina tras la confirmación (decisión 7).
- **Interrupción durante una eliminación confirmada** (cierre forzado o fallo del almacenamiento): la tarea queda eliminada por completo o conservada por completo, nunca a medias (RNF-4, RF-31).
- **Interrupción durante una escritura** de creación, edición o cambio de estado: la tarea conserva su estado anterior o queda en su nuevo estado completo (RNF-4, RF-31).
- **Orden por título con títulos idénticos:** se desempata por fecha de creación, de la más reciente a la más antigua.
- **Orden por título con mayúsculas y minúsculas:** no se distingue entre ellas.
- **Filtro activo sin tareas:** se muestra el mensaje de RF-14, no el estado vacío de RF-8.
- **Almacenamiento local no disponible o dañado al iniciar:** se informa del error y no se sobrescriben los datos (RF-32). Qué ofrecer al usuario en ese caso queda pendiente para el plan técnico.
- **Almacenamiento lleno:** la escritura falla y se informa (RF-31).
- **Cambio de fecha u hora del dispositivo o de zona horaria:** las fechas se guardan como instantes absolutos (RF-33) y se muestran en la zona horaria vigente.
- **Cantidad de tareas:** la spec no fija límite de cantidad y no debe asumirse uno.

## Fuera de alcance

- Proyectos, listas, agendas, categorías y etiquetas.
- Prioridades.
- Fechas de vencimiento, fechas de inicio, horarios y duración.
- Subtareas.
- Recurrencias.
- Recordatorios y notificaciones.
- Autenticación, cuentas y dispositivos vinculados.
- Backend, API y sincronización.
- Compartición y permisos.
- Búsqueda por texto.
- Ordenación personalizada o manual por el usuario.
- Filtros distintos de Todas, Pendientes y Completadas.
- Deshacer eliminaciones, papelera y restauración de tareas eliminadas.
- Adjuntos, comentarios, historial de actividad y exportación.
- Copia de seguridad y recuperación de datos.
- Cifrado del almacenamiento local (tratado en una spec futura).
- Migración de datos entre versiones de la aplicación, salvo que se requiera en el plan técnico para mantener la persistencia.

## Criterios de aceptación

Formulados en EARS. Cada uno debe poder asociarse a una prueba en el plan técnico.

- CA-1 [Evento] CUANDO el usuario crea una tarea con solo un título, EL SISTEMA la muestra en la lista con estado pendiente, sin haber pedido ningún otro campo. (RF-1, RF-2, RF-6)
- CA-2 [Error] SI el usuario intenta crear una tarea con un título vacío o con solo espacios, ENTONCES EL SISTEMA no crea la tarea y muestra el mensaje de título obligatorio. (RF-3)
- CA-3 [Error] SI el usuario intenta guardar un título de más de 200 caracteres o una descripción de más de 2.000 caracteres, ENTONCES EL SISTEMA no guarda los cambios y muestra el límite correspondiente. (RF-5)
- CA-4 [Evento] CUANDO el usuario edita el título y la descripción de una tarea y confirma, EL SISTEMA muestra los nuevos valores y actualiza la fecha de modificación. (RF-15)
- CA-5 [Error] SI el usuario confirma una edición con el título vacío, ENTONCES EL SISTEMA conserva el título anterior. (RF-16)
- CA-6 [Evento] CUANDO el usuario cancela una edición, EL SISTEMA muestra los valores anteriores. (RF-17)
- CA-7 [Evento] CUANDO el usuario completa una tarea y después la reabre, EL SISTEMA muestra cada cambio de estado y actualiza la fecha de modificación en ambos casos. (RF-20, RF-21)
- CA-8 [Evento] CUANDO el usuario solicita eliminar una tarea y confirma, EL SISTEMA la elimina de forma definitiva y deja de mostrarla, también después de reiniciar la aplicación. (RF-22, RF-23, RF-27)
- CA-9 [Evento] CUANDO el usuario cancela la confirmación de eliminación, EL SISTEMA mantiene la tarea sin cambios. (RF-24)
- CA-10 [Ubicuo] EL SISTEMA no muestra opción de deshacer tras una eliminación ni conserva copias de la tarea eliminada. (RF-25)
- CA-11 [Error] SI la aplicación termina de forma inesperada durante una eliminación confirmada, ENTONCES EL SISTEMA muestra la tarea eliminada o conservada por completo al reiniciarse, nunca a medias. (RNF-4, RF-31)
- CA-12 [Evento] CUANDO el usuario confirma la eliminación de una tarea abierta para edición, EL SISTEMA descarta la edición y elimina la tarea. (casos límite)
- CA-13 [Evento] CUANDO la aplicación se cierra y se vuelve a abrir, EL SISTEMA muestra las mismas tareas con el mismo contenido y estado. (RF-27)
- CA-14 [Estado] MIENTRAS el dispositivo no tenga conexión, EL SISTEMA permite crear, editar, completar, reabrir y eliminar tareas. (RF-28)
- CA-15 [Ubicuo] EL SISTEMA no envía datos de tareas fuera del dispositivo durante las operaciones de esta spec. (RF-29, RNF-1)
- CA-16 [Error] SI una escritura local falla, ENTONCES EL SISTEMA muestra el fallo y la tarea conserva su estado anterior. (RF-31, RNF-4)
- CA-17 [Error] SI el almacenamiento local no puede leerse al iniciar, ENTONCES EL SISTEMA informa del error y no sobrescribe los datos. (RF-32)
- CA-18 [Estado] MIENTRAS no existan tareas, EL SISTEMA muestra un estado vacío que invita a crear una tarea. (RF-8)
- CA-19 [Ubicuo] EL SISTEMA muestra la lista ordenada por fecha de modificación, de la más reciente a la más antigua, cuando el usuario no ha elegido otro criterio. (RF-10)
- CA-20 [Evento] CUANDO el usuario cambia el criterio de orden o el filtro, EL SISTEMA aplica el cambio de inmediato y permite combinar ambos. (RF-11, RF-12)
- CA-21 [Estado] MIENTRAS la aplicación esté abierta, EL SISTEMA mantiene el orden y el filtro elegidos, y al reiniciar los restablece a sus valores predeterminados. (RF-13)
- CA-22 [Estado] MIENTRAS el filtro activo no tenga tareas, EL SISTEMA muestra un mensaje que indica que no hay tareas con ese filtro y ofrece mostrar todas. (RF-14)
- CA-23 [Evento] CUANDO el usuario completa una tarea ya completada o confirma una edición sin cambios, EL SISTEMA no modifica la fecha de modificación. (RF-19)
- CA-24 [Ubicuo] EL SISTEMA muestra las fechas de creación y de modificación con fecha y hora en la zona horaria del dispositivo. (RF-7, RF-33)
- CA-25 [Ubicuo] EL SISTEMA asigna un identificador único a cada tarea sin requerir conexión. (RF-30)

## Criterios de finalización

- Todos los criterios de aceptación cumplen su prueba prevista y el resultado queda registrado.
- Las pruebas de operaciones principales, persistencia, interrupción, lectura fallida y eliminación definitiva se ejecutan y pasan en Android, Windows y macOS, o su omisión está documentada y aprobada.
- Se verifica el funcionamiento sin conexión (CA-14).
- Se verifica que no hay tráfico de datos de tareas (CA-15).
- La trazabilidad de la sección correspondiente queda completa.
- `tasks.md` de la spec y el `tasks.md` raíz reflejan el estado final.

## Trazabilidad

Se completa durante la verificación. No se rellena en esta versión.

## Dependencias y referencias

- `docs/constitution.md`: secciones 3 (separación de responsabilidades), 5 (offline-first), 6 (privacidad), 7 (privacidad por diseño), 8 (seguridad), 9 (pruebas) y 10 (integridad temporal).
- `docs/architecture.md`: arquitectura de cliente con persistencia local.
- `docs/decisions/ADR-001-stack-flutter-fastapi.md`: stack aprobado.
- Esta spec no depende de otra spec.
- Las specs de proyectos, fechas, subtareas, sincronización y cifrado dependerán de esta cuando existan.

## Dudas abiertas

Ninguna. Las propuestas pendientes fueron confirmadas por el usuario y están registradas en «Decisiones registradas» (puntos 7 a 9).
