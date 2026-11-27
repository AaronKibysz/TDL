# Especificaciones — TDL

Convenciones de las especificaciones. El proceso completo (fases, aprobaciones y estados) está en `docs/workflow.md`.

## Organización

```
docs/specs/
├── README.md
└── NNN-nombre-funcionalidad/
    ├── spec.md              # Obligatorio. Comportamiento y criterios de aceptación.
    ├── technical-plan.md    # Tras aprobar la spec. Cómo se implementará.
    ├── tasks.md             # Tras aprobar el plan. Checklist técnico.
    └── context.md           # Opcional. Solo nivel C o trabajo en varias sesiones.
```

Responsabilidad de cada archivo:

- **spec.md:** qué debe hacer el sistema y por qué. Sin detalles de implementación.
- **technical-plan.md:** cómo se implementará. Referencia la spec y no repite sus requisitos.
- **tasks.md:** fuente de verdad del checklist de esta spec. El `tasks.md` raíz solo enlaza el estado.
- **context.md:** resumen compacto para retomar el trabajo. Enlaza a las fuentes; no las copia.

Plantillas: `skills/spec-generator/spec-template.md`, `skills/spec-generator/technical-plan-template.md`, `docs/agent-context/task-context-template.md`.

## Convenciones

- Identificador de tres dígitos: `001`, `002`… Usar el siguiente número libre y revisar esta carpeta antes.
- El nombre de carpeta es `NNN-nombre-en-kebab-case`.
- Requisitos funcionales: `RF-1`, `RF-2`…
- Requisitos no funcionales: `RNF-1`, `RNF-2`…
- Criterios de aceptación en EARS cuando aporte claridad.
- Dudas abiertas: `[NECESITA ACLARACIÓN: pregunta concreta]`.
- Idioma: español.
- Toda spec declara su estado en la cabecera (`docs/workflow.md`, sección 3).
- Una spec no duplica requisitos de otra. Se referencia.

## Índice

| ID | Nombre | Nivel | Estado |
|---|---|---|---|
| 001 | [Núcleo de tareas y persistencia local](001-task-core-local-persistence/spec.md) | C | Plan Approved |
