# AGENTS.md — TDL

Punto de entrada operativo para agentes. Léelo al inicio de cada sesión. Los procedimientos detallados están en los documentos enlazados; no los dupliques.

## 1. Inicio de sesión

1. Lee este archivo y `MEMORY.md`.
2. Identifica la tarea y su nivel de trabajo (`docs/workflow.md`, sección 1).
3. Consulta `docs/agent-context/project-map.md`.
4. Lee solo los artefactos de la tarea (`docs/agent-context/README.md`).

**No realices una lectura global del repositorio.** Amplía el contexto solo cuando la tarea lo requiera técnicamente y justifícalo.

## 2. Reglas esenciales

- Trabaja solo dentro del alcance de la tarea.
- No implementes ninguna funcionalidad sin spec aprobada, salvo cambios de nivel A (`docs/workflow.md`).
- No cambies comportamiento, alcance, stack ni decisiones aprobadas sin autorización explícita.
- Las aprobaciones deben ser explícitas. Nunca las infieras.
- No inventes requisitos, cifras, límites ni datos presentados como reales.
- No afirmes que una prueba pasó si no la ejecutaste.
- No almacenes credenciales ni tokens en texto plano, ni los imprimas en logs.
- No registres contenido privado de tareas en logs.
- No añadas dependencias sin justificarlas.
- No crees estructuras de código sin necesidad concreta.
- Documentación en español. Código, identificadores y nombres de archivo en inglés.

## 3. Workflow

El flujo SDD está definido únicamente en `docs/workflow.md`: niveles A/B/C, fases, puntos de aprobación, estados y cierre.

Puntos de aprobación obligatorios del usuario:

1. Spec (paso a Approved).
2. Plan técnico (paso a Plan Approved).
3. Cualquier cambio de comportamiento, alcance o arquitectura durante la implementación.
4. Cambio de nivel de trabajo.
5. Cualquier operación Git.

Si una tarea de nivel A revela impacto de nivel B o C, detente, explícalo y propón elevar el nivel.

## 4. Git — control del usuario

El repositorio y su historial pertenecen al usuario. Sin autorización explícita **no** ejecutes ninguna operación que modifique el repositorio, su historial o sus ramas:

- `git add`, `git commit`, `git push`, `git pull`, `git fetch` con integración, `git merge`, `git rebase`.
- `git reset`, `git revert`, `git stash` (modificaciones) y `git clean`.
- `git checkout` o `git switch` que cambien de rama o descarten cambios.
- Crear, renombrar o borrar ramas o etiquetas.
- Cualquier operación sobre el remoto.
- Crear commits, pull requests o editar archivos del repositorio en GitHub mediante su interfaz o API.

Permitido: operaciones de solo lectura como `git status`, `git diff`, `git log` y `git show`.

Antes de cualquier operación que modifique el estado local, comprueba que no se pierdan cambios del usuario. Nunca descartes cambios ni sobrescribas archivos sin inspeccionarlos.

Al final de la sesión, presenta los cambios y deja que el usuario decida cualquier operación Git.

## 5. Contexto y memoria

- `docs/agent-context/` contiene el sistema de contexto modular y las plantillas de briefs.
- `MEMORY.md` se actualiza solo en los casos definidos en `docs/workflow.md`, sección 7.
- `tasks.md` (raíz) es seguimiento macro. El checklist técnico vive en el `tasks.md` de cada spec.

## 6. Al terminar una tarea

1. Ejecuta las pruebas pertinentes y registra cuáles pasaron, cuáles fallaron y cuáles no se pudieron ejecutar.
2. Revisa los archivos modificados y el diff.
3. Verifica el cumplimiento de la spec, el plan y la constitución.
4. Actualiza el estado de la spec, `tasks.md` y `MEMORY.md` cuando corresponda.
5. Actualiza `README.md` o `AGENTS.md` si cambió lo que documentan.
6. Entrega el informe de cierre (`docs/workflow.md`, sección 8) y, si la tarea no termina, el brief de sesión.

## 7. Validación

Los comandos de instalación, ejecución, pruebas y build se documentan en `README.md` cuando existan los proyectos ejecutables. No registres un comando como verificado hasta haberlo ejecutado.

## 8. Subagentes

El entorno proporciona los subagentes `explore` y `general`. Antes de delegar, aplica las reglas de `docs/agent-context/README.md`.
