# Plan técnico NNN — [nombre de la funcionalidad]

Plantilla para `docs/specs/NNN-nombre/technical-plan.md`. Se redacta solo después de aprobar la spec. Proporcional al nivel de trabajo: las secciones no aplicables se marcan como «No aplica» con una frase de motivo. No eliminarlas en silencio.

## Metadata

- Spec: `docs/specs/NNN-nombre/spec.md`
- Nivel: A / B / C
- Estado: Draft / In Review / Approved
- Fecha de aprobación: [pendiente]

## Resumen de la solución

[Enfoque elegido en pocas líneas y por qué.]

## Alternativas consideradas

[Solo si existen alternativas significativas. Para cada una: ventajas, desventajas y motivo de descarte.]

## Arquitectura involucrada

[Áreas y capas afectadas, referenciando `docs/architecture.md`. No repetir la arquitectura.]

## Componentes afectados

| Componente | Lado (cliente/backend) | Cambio | Responsabilidad |
|---|---|---|---|

## Archivos

- **Crear:** [ruta y propósito]
- **Modificar:** [ruta y cambio]

## Interfaces y contratos

[Contratos de API, eventos o interfaces internas que cambian. Indicar versión o compatibilidad.]

## Modelos y persistencia

[Entidades afectadas, cambios de esquema, migraciones necesarias, datos locales y datos centrales.]

## Sincronización y funcionamiento sin conexión

[Cuando la spec afecta a datos del usuario. Si no aplica, indicarlo.]

## Seguridad y privacidad

[Autorización, datos sensibles, validación y registros. Si no aplica, indicarlo.]

## Dependencias

[Nuevas dependencias, con justificación. O «Ninguna nueva».]

## Manejo de errores

[Errores esperados y comportamiento ante cada uno.]

## Trazabilidad

| Criterio de aceptación | Componente | Prueba prevista |
|---|---|---|
| RF-1 | | |

## Plan de pruebas

[Tipos de prueba, casos prioritarios y pruebas que requieren instalación real o red.]

## Orden de implementación

1. [Paso y su criterio de salida.]

El desglose detallado va en `docs/specs/NNN-nombre/tasks.md`, no aquí.

## Compatibilidad

[Compatibilidad con funcionalidades existentes, plataformas objetivo y datos previos.]

## Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|

## Decisiones técnicas

[Decisiones tomadas en este plan. Si son significativas, crear ADR en `docs/decisions/`.]

## Condiciones de finalización

- [Criterios verificables para considerar el plan ejecutado.]
