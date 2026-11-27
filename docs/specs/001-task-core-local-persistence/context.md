# Contexto — Spec 001: Núcleo de tareas y persistencia local

## Objetivo
Permitir crear, ver, ordenar, filtrar, editar, completar, reabrir y eliminar tareas de forma definitiva, guardadas en el dispositivo y disponibles sin conexión.

## Alcance
Incluido: lo descrito en `spec.md` (RF-1 a RF-33, RNF-1 a RNF-4).
Fuera de alcance: lo listado en `spec.md`, sección «Fuera de alcance».

## Estado
- Spec: Plan Approved. RNF-2 enmendado (opción B), aprobado por el usuario.
- Plan: Plan Approved (`technical-plan.md`). Decisiones 1 a 8 aceptadas.
- `tasks.md` de la spec: no creado todavía. Se crea al empezar la implementación.
- Implementación: **pausada**. No se ha creado el proyecto `client/`.
- Último avance: el usuario autorizó instalar Flutter. Se instaló con Homebrew la versión 3.50.1, que no arranca en macOS 12.7.6 (exige macOS 14). La búsqueda de una versión compatible se interrumpió.

## Bloqueo al retomar
- El equipo actual (macOS 12.7.6, Intel x86_64) no puede ejecutar Flutter 3.50.1.
- No hay Xcode instalado. Sin Xcode no se puede compilar ni probar la versión macOS.
- El usuario retomará en una computadora más nueva para instalar todo.
- Al retomar, confirmar: versión de macOS, si hay Xcode, y si se instala Flutter en el nuevo equipo.
- Flutter 3.50.1 instalado por Homebrew en el equipo actual: el usuario decide si lo desinstala (`brew uninstall --cask flutter`).

## Próximo paso
1. En el nuevo equipo, instalar Flutter estable compatible, Xcode (para macOS), Android SDK y Visual Studio con C++ (para Windows), y comprobar con `flutter doctor`.
2. Crear `tasks.md` de la spec con el checklist técnico del plan.
3. Crear el proyecto `client/` y seguir el orden de implementación del plan.

## Fuentes de verdad
- Spec: `docs/specs/001-task-core-local-persistence/spec.md`
- Plan técnico: `docs/specs/001-task-core-local-persistence/technical-plan.md`
- Decisiones: `docs/decisions/ADR-001-stack-flutter-fastapi.md`, `docs/constitution.md`

## Decisiones aprobadas que condicionan la implementación
- Eliminación definitiva con confirmación, sin deshacer (RF-22 a RF-25).
- Orden por fecha de modificación por defecto; orden y filtro no persistentes (RF-10 a RF-13).
- Límites: 200 caracteres en título, 2.000 en descripción (RF-5), contados en puntos de código Unicode.
- Cifrado local diferido. Riesgo aceptado por el usuario.
- Pruebas: automatizadas en el equipo de desarrollo, compilación en las tres plataformas, integración y manual en al menos una (RNF-2, enmendado).
- Proyecto en `client/`. Datos en el directorio de datos de la aplicación del sistema.

## Riesgos conocidos
- Compatibilidad de Flutter con la versión de macOS del equipo.
- Sin Xcode, no hay build de macOS.
- Diferencias de Drift o SQLite entre plataformas.

## Preguntas abiertas
- Ninguna. Pendiente solo la instalación del entorno en el nuevo equipo.
