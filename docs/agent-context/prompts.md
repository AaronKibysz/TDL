# Prompts reutilizables — TDL

Instrucciones para iniciar, retomar y delegar trabajo. Copiar y completar los campos entre corchetes.

## 1. Iniciar una tarea

```
Trabajemos en TDL. Tarea: [descripción: función, bug, componente o spec NNN].

Sigue docs/agent-context/README.md:
1. Lee AGENTS.md y MEMORY.md.
2. Identifica el nivel de trabajo (docs/workflow.md, sección 1).
3. Consulta docs/agent-context/project-map.md.
4. Lee solo los artefactos de la tarea: [spec / plan / tasks / context, o brief de nivel A].
5. Localiza los archivos con búsqueda y lee únicamente lo pertinente.

No realices una lectura global del repositorio. Amplía el contexto solo cuando la tarea lo requiera técnicamente y explica por qué.

Antes de modificar nada, presenta: alcance, estado, archivos que probablemente cambiarán, riesgos y si necesito aprobación antes de continuar.
```

## 2. Retomar una sesión

```
Retomemos TDL. Trabaja exclusivamente en [tarea / spec NNN].

Lee AGENTS.md y MEMORY.md. Después lee únicamente el contexto de la tarea: [context.md o brief de sesión anterior].
No recorras el repositorio. Verifica el estado actual con los archivos relevantes y el historial de Git en modo lectura.

Antes de modificar nada, resume: estado, último avance, próximo paso, archivos implicados, riesgos y restricciones.
Mantén el trabajo limitado a esta tarea. Amplía el contexto solo con una dependencia real.
```

## 3. Delegar a un subagente

```
Objetivo: [una frase concreta].
Nivel de trabajo: [A / B / C].
Alcance: puedes modificar únicamente [rutas]. No modifiques MEMORY.md, AGENTS.md, la arquitectura ni las decisiones.
Contexto necesario: [referencias a spec, plan, context o archivos concretos].
Restricciones: [...].
Dependencias conocidas: [...].
Tests a ejecutar: [...].
Criterio de finalización: [...].

Al terminar, entrega: qué investigaste, qué modificaste, archivos involucrados, decisiones tomadas, tests ejecutados y resultados, problemas detectados y dependencias que el agente principal debe conocer.
```

## 4. Revisar una spec

```
Revisa la spec [NNN] sin modificarla. Presenta los hallazgos en cuatro bloques: ambigüedades, contradicciones, casos límite no cubiertos y conflictos con la constitución.
Para cada hallazgo indica: ubicación, texto original, problema, propuesta y justificación.
Termina con el veredicto de docs/workflow.md, sección 5.
```
