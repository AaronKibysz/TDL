# Brief de tarea — nivel A

Para cambios pequeños y localizados: un fix, una función, una validación, un ajuste visual, un test o un cambio de texto. No se guarda como archivo; se usa en la conversación. Si la tarea crece, detenerse y proponer elevarla a nivel B o C (`docs/workflow.md`, sección 1).

```
Tarea: [descripción breve]
Nivel: A
Objetivo: [qué se busca]
Comportamiento actual: [qué ocurre hoy]
Comportamiento esperado: [qué debe ocurrir]
Alcance: [qué se puede modificar]
Exclusiones: [qué no se debe modificar]
Archivos conocidos: [rutas, si se conocen; si no, "a descubrir"]
Restricciones: [reglas que aplican]
Tests: [tests existentes a ejecutar o test nuevo a añadir]
Criterio de finalización: [condición verificable]
Riesgos: [o "ninguno identificado"]
```

Comprobaciones antes de implementar:

- ¿Cambia comportamiento aprobado en alguna spec? Si sí, no es nivel A.
- ¿Toca modelos de datos, API, persistencia, autenticación, sincronización, permisos o migraciones? Si sí, no es nivel A.
- ¿Requiere leer más de un área? Si sí, justificarlo antes de ampliar.
