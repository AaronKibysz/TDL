# AGENTS.md — TDL

Guía operativa para agentes de programación que trabajen en este repositorio. Debe leerse antes de comenzar cualquier tarea y mantenerse actualizada después de cambios significativos.

## Instrucciones de Git

- No ejecutar `git add`, `git commit`, `git push`, `git pull` ni `git merge` durante las tareas ordinarias.
- Las operaciones de Git se realizarán únicamente cuando el usuario lo autorice explícitamente, al final de una sesión de trabajo.
- No modificar el historial de Git.
- No descartar cambios del usuario.
- No sobrescribir archivos existentes sin inspeccionarlos previamente.

## Proyecto

Ver `README.md` para la descripción general, el alcance confirmado y el estado del proyecto.

Stack aprobado: Flutter/Dart (cliente), Python/FastAPI (backend), PostgreSQL, SQLite mediante Drift en el cliente. Detalles completos en `docs/architecture.md` y `docs/decisions/`.

## Estructura del proyecto

Estado actual: el repositorio contiene únicamente documentación inicial, la constitución, el sistema de especificaciones y el sistema de trabajo. No existe todavía código de aplicación.

La estructura de código se documentará cuando se cree, tras la aprobación del plan técnico correspondiente. No describir directorios previstos como si ya existieran.

## Estilo

- Código e identificadores en inglés.
- Documentación del proyecto y especificaciones en español.
- Nombres descriptivos.
- Tipado adecuado.
- Manejo explícito de errores; no silenciar excepciones.
- Separación de responsabilidades.
- Pruebas automatizadas.
- Dependencias justificadas.
- Configuración externa al código cuando corresponda.

## Reglas de trabajo

- Leer `README.md`, `MEMORY.md` y `docs/constitution.md` antes de tareas relevantes.
- Consultar la especificación aprobada y el plan técnico correspondiente antes de implementar.
- No implementar funcionalidades sin especificación aprobada.
- No modificar funcionalidades fuera del alcance aprobado.
- No modificar decisiones arquitectónicas importantes sin explicar su impacto y obtener autorización.
- No agregar dependencias innecesarias.
- No inventar requisitos, cifras, límites ni datos de prueba presentados como reales.
- No afirmar que una prueba se ejecutó si no se ejecutó.
- No almacenar credenciales ni tokens en texto plano.
- No registrar datos privados ni secretos en logs.
- No realizar operaciones Git sin autorización.
- Trabajar únicamente sobre el alcance de la tarea asignada.

## Trabajo con especificaciones

- Utilizar `skills/spec-generator/SKILL.md` como guía para crear o revisar especificaciones.
- Toda funcionalidad nueva pasa por: especificación, aprobación explícita, plan técnico, implementación, pruebas y revisión.
- Las especificaciones se guardan en `docs/specs/NNN-nombre/spec.md` con un identificador numérico de tres dígitos.
- La aprobación debe ser explícita, nunca inferida.

## Subagentes y coordinación

OpenCode proporciona los subagentes `explore` y `general`. Las responsabilidades de planificación, implementación y pruebas se ejecutan mediante instrucciones especializadas y los subagentes disponibles, sin afirmar capacidades que el entorno no proporcione.

## Validación

Los comandos reales de instalación, desarrollo, pruebas y compilación se documentarán cuando existan los proyectos ejecutables. No registrar comandos como verificados hasta haberlos ejecutado.

## Al terminar cualquier tarea

1. Ejecutar las pruebas pertinentes.
2. Revisar los archivos modificados y el diff.
3. Comprobar el cumplimiento de la especificación y de la constitución.
4. Actualizar `tasks.md` y `MEMORY.md` cuando corresponda.
5. Actualizar `README.md` y `AGENTS.md` si cambió información que documentan.
6. Informar de los cambios, las pruebas ejecutadas, sus resultados y los problemas pendientes.
7. Revisar el estado de Git y presentar los cambios al usuario sin ejecutar operaciones Git que formalicen cambios.

## Desarrollo eficiente con agentes

- Usar `grep` y `glob` antes de leer archivos completos.
- Usar el subagente `explore` para búsquedas acotadas.
- Mantener `MEMORY.md` breve y actualizado.
- Usar referencias en lugar de duplicar contenido.
- Dividir el trabajo en tareas pequeñas y verificables.
