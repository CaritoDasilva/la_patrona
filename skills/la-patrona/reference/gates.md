# gates — Reglas de bloqueo y monitoreo por tags

## Matriz de tags (FASE 5)

| Tag | Significado | Acción del PL |
|---|---|---|
| `[DONE]` | Historia cerrada con evidencia | Registrar PR/branch/tests y continuar |
| `[FAILED]` | Falló sin recuperación del subagente | Pausar dependientes y pedir decisión del Owner |
| `[BLOCKER]` | Falta dato, permiso, contrato o decisión | Pausar dependientes |
| `[CONTRACT-CHANGE]` | Hay que cambiar el contrato compartido | Actualizar `INITIATIVE_CONTRACT.md` y re-notificar consumidores |
| `[MEMORY-REQUEST]` | El subagente necesita más contexto | Generar `MEMORY_PATCH` o bloquear si no hay fuente confiable |
| `[LOCKFILE-CHANGE]` | El PR toca lock files | Mergear ese PR al final y coordinar conflictos |

- Sin tag, sin Agent Run Card, sin Implementation/Verification result → tratar como `[FAILED]`.
- Loop Guard activado → tratar como `[BLOCKER]`.

## Reglas de bloqueo (resumen)

Bloquear implementación si falta cualquiera de:

- Aprobación del Owner ante `missing`/`contradiction` en trazabilidad.
- `STORY_<id>.md`.
- `Agent Architecture Check` antes de paralelizar.
- `Agent I/O Contract` / `Implementation Intent` / `Verification Commands` / `Stop Condition`.
- `MEMORY_PACKET_<id>.md`.
- `TASK_STATE` / `RUN_STATE` / `HANDOFF` / `CHECKPOINT_<id>.md` para una historia activa.
- `BEHAVIOR_DELTA_<id>.md` (o `not-applicable` con razón).
- ADR requerido (decisión cross-módulo / difícil de revertir / alto riesgo).
- Contrato producer↔consumer aprobado + mock + orden de deploy.
- Functional Test Matrix.

También bloquear si:

- Dos historias comparten `owns`.
- Una historia supera `max_files_per_story` (default 15).
- Hay `[FAILED]` / `[BLOCKER]` / `[CONTRACT-CHANGE]` sin resolver.
- El Loop Guard se activó sin decisión del PL.

## Gates humanos (Owner approval) por plataforma

| Gate | Cuándo | Claude Code | Cowork |
|---|---|---|---|
| Trazabilidad | tras FASE -1 | pausar y pedir aprobación | `AskUserQuestion` + `ExitPlanMode` |
| Corte de historias | tras FASE 1 | pausar | `AskUserQuestion` |
| Crear branches/subagentes | inicio FASE 4 | confirmar antes de actuar | `ExitPlanMode` antes de abrir |
| PR readiness | por historia | reportar evidencia y esperar | reportar + `AskUserQuestion` |
| Deploy / cierre | FASE 7-8 | go/no-go del Owner | `AskUserQuestion` go/no-go |

Regla de oro: **cuando dudes, bloqueá con evidencia.** Nunca inventes shape de contrato,
defaults, ni evidencia de deploy.
