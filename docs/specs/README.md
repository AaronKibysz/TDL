# Especificaciones — TDL

## Organización

```
docs/specs/
├── README.md
└── NNN-nombre-funcionalidad/
    ├── spec.md
    └── tasks.md
```

## Convenciones

- Cada especificación utiliza un identificador numérico de tres dígitos: `001`, `002`, etc.
- Toda funcionalidad nueva debe tener una especificación aprobada antes de implementarse.
- Las especificaciones se redactan con `skills/spec-generator/spec-template.md`.
- Los requisitos funcionales se numeran como `RF-1`, `RF-2`, etc.
- Los requisitos no funcionales se numeran como `RNF-1`, `RNF-2`, etc.
- Los criterios de aceptación utilizan notación EARS.
- Las dudas abiertas se marcan como `[NECESITA ACLARACIÓN: pregunta concreta]`.
- Las especificaciones se redactan en español.

## Flujo de trabajo

1. El usuario propone una funcionalidad.
2. Se consulta el contexto y se aclaran las dudas relevantes.
3. Se crea una carpeta bajo `docs/specs/` con el siguiente número libre.
4. Se redacta `spec.md`.
5. El usuario revisa y aprueba explícitamente la especificación.
6. Se genera `tasks.md` con el plan técnico.
7. Se implementa tarea por tarea, con sus pruebas.
8. Se actualizan la documentación, `tasks.md` y `MEMORY.md`.

## Estado actual

No hay especificaciones redactadas ni aprobadas todavía.
