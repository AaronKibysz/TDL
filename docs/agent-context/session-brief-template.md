# Brief de sesión

Se genera al cerrar una sesión, al interrumpir una tarea compleja, al cambiar de agente o al delegar. Es breve y no copia el historial de la conversación. Se entrega en la respuesta final del agente.

Si la tarea tiene `context.md`, actualizar en ese archivo los campos **Estado**, **Último avance** y **Próximo paso** en lugar de crear otro documento.

```
Proyecto: TDL
Tarea: [nombre o identificador: spec NNN, o descripción del nivel A]
Nivel: [A / B / C]
Objetivo: [una frase]
Estado: [estado de la spec o de la tarea, según docs/workflow.md]

Contexto mínimo para retomar:
- Leer: AGENTS.md, MEMORY.md, [spec.md / technical-plan.md / tasks.md / context.md según corresponda]
- Decisiones aprobadas relevantes: [lista corta con referencias]

Archivos analizados o modificados: [rutas]
Última acción completada: [una frase]
Tests ejecutados: [comando y resultado, o "ninguno"]
Problemas encontrados: [o "ninguno"]
Bloqueos: [motivo y condición de desbloqueo, o "ninguno"]
Próximo paso: [acción concreta y limitada]
Preguntas pendientes para el usuario: [o "ninguna"]
```
