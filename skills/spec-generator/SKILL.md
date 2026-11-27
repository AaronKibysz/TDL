# Spec Generator Skill — TDL

Se activa cuando el usuario pide crear, definir, aclarar o revisar una especificación funcional de TDL.

El proceso global (niveles, fases, aprobaciones y estados) está en `docs/workflow.md`. Esta skill cubre la redacción y revisión de la spec (fases 1 a 3 de ese documento).

## Antes de empezar

Leer solo: `docs/constitution.md`, `AGENTS.md`, `MEMORY.md`, `docs/specs/README.md` y las specs directamente relacionadas. No leer todas las specs ni los ADRs salvo que una dependencia lo requiera.

## Crear una spec

1. **Determinar el nivel** (A, B o C). Un cambio de nivel A no requiere spec.
2. **Identificar decisiones sin resolver** que afecten al comportamiento, alcance, privacidad, sincronización, casos límite o criterios de aceptación.
3. **Entrevistar al usuario:** una pregunta por vez, esperando cada respuesta. Máximo seis preguntas salvo que el usuario pida continuar. Preguntar por decisiones funcionales relevantes, no por detalles con valores predeterminados seguros y compatibles con lo aprobado.
4. **No proponer soluciones técnicas durante la entrevista:** preguntar qué debe hacer el sistema y por qué.
5. **Asignar identificador** de tres dígitos libre (`docs/specs/README.md`).
6. **Redactar** `docs/specs/NNN-nombre/spec.md` con `skills/spec-generator/spec-template.md`. Estado: **Draft**.
7. **Marcar dudas** con `[NECESITA ACLARACIÓN: ...]`.
8. **Presentar** la spec completa, con estado **In Review**, y pedir revisión.
9. **Esperar aprobación explícita.** Mientras tanto, no redactar el plan técnico ni implementar nada. Solo entonces cambiar a **Approved**.

## Revisar una spec

Sin modificarla. Presentar los hallazgos en cuatro bloques:

1. Ambigüedades.
2. Contradicciones entre requisitos.
3. Casos límite no cubiertos.
4. Conflictos con la constitución.

Para cada hallazgo indicar: ubicación, texto original, problema, propuesta y justificación. Terminar con uno de estos veredictos: Aprobada, Aprobada con observaciones menores, Requiere correcciones o Bloqueada por decisiones pendientes (`docs/workflow.md`, sección 5).

Distinguir conflicto funcional de cuestión de implementación. No convertir una preferencia técnica en requisito funcional.

No modificar la spec ni proponer su reescritura completa salvo que el usuario lo pida. Las propuestas se presentan como alternativas concretas.

## Reglas de redacción

- Describir qué debe hacer el sistema y por qué. No incluir clases, archivos, tablas, endpoints, esquemas ni algoritmos.
- Incluir siempre la sección «Fuera de alcance».
- Cada requisito debe ser verificable. Evitar adjetivos no medibles como «rápido», «intuitivo» o «robusto», salvo que se definan con criterios verificables.
- Separar comportamientos independientes en requisitos distintos.
- Numerar RF-n y RNF-n.
- Usar EARS en los criterios de aceptación cuando aporte claridad (`Ubicuo`, `Evento`, `Estado`, `Opcional`, `Error`). No forzar los cinco patrones.
- No inventar decisiones, límites, cifras ni requisitos.
- Distinguir requisito aprobado, propuesta, recomendación y duda abierta.
- Referenciar, no duplicar, requisitos de otras specs.
- Para funcionalidades que afectan a datos del usuario, completar o declarar no aplicables las secciones de sin conexión, sincronización, privacidad y permisos.
- Considerar, cuando correspondan: qué ve el usuario en cada estado (vacío, cargando, error, sin conexión, sincronizando), conflictos entre dispositivos, eliminaciones concurrentes, zonas horarias y permisos al perder el acceso.

## Persistencia tras la aprobación

- Registrar el estado **Approved** en la cabecera de `spec.md`.
- Actualizar el índice de `docs/specs/README.md` y la tabla de `tasks.md` raíz.
- Actualizar `MEMORY.md` solo si la spec cambia una decisión o un hito (`docs/workflow.md`, sección 7).
- La spec aprobada es la fuente autorizada para el plan técnico.
