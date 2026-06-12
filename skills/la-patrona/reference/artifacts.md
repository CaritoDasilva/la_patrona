# artifacts — Estructura `.la-patrona/`

Todo el estado de una iniciativa vive acá. Hace el flujo retomable sin el chat y portátil
entre Claude Code y Cowork. Copiá `templates/dot-la-patrona/` como `.la-patrona/` en el repo.

```
.la-patrona/
├── TASK_STATE.md                  índice corto (<80 líneas) que enruta al estado scoped
├── specs/
│   ├── traceability.md            FASE -1: requisito ↔ diseño ↔ historia ↔ AC ↔ test
│   ├── patch_proposal.md          parche al diseño ante missing/contradiction
│   ├── INITIATIVE_CONTRACT.md     contrato compartido readonly
│   ├── CONTRACT_<id>.md           contrato producer↔consumer (si aplica)
│   ├── ADR_<decision>.md          solo decisiones difíciles de revertir / cross-módulo
│   ├── EPIC_SPEC.md               spec maestro de la épica
│   ├── BEHAVIOR_DELTA_<id>.md     cambio observable por historia
│   ├── STORY_<id>.md              spec por historia
│   ├── SPEC_ARCHIVE.md            solo comportamiento ya implementado
│   └── DEPLOY_SOURCE.md           FASE 7: fuente de verdad para deploy
├── memory/
│   ├── CONTEXT_LEDGER.md          ledger general — SOLO lo mantiene el PL
│   ├── MEMORY_PACKET_<id>.md      ≤10 facts accionables por historia
│   ├── MEMORY_PATCH_<id>_<n>.md   parches de memoria autorizados por el PL
│   └── MEMORY_PROMOTION_LOG.md    aprendizajes promovidos al cerrar
└── run/
    ├── RUN_STATE.md               estado global retomable (PL)
    ├── HANDOFF.md                 mínimo para retomar sin el chat (PL)
    └── CHECKPOINT_<id>.md         estado operativo por historia (lo edita el subagente)
```

## Quién escribe qué

- **PL (orquestador)**: `TASK_STATE`, todo `specs/`, `memory/CONTEXT_LEDGER`,
  `MEMORY_PACKET_*`, `MEMORY_PATCH_*`, `run/RUN_STATE`, `run/HANDOFF`.
- **Subagente (story-specialist)**: SOLO `run/CHECKPOINT_<id>.md`. No toca TASK_STATE,
  RUN_STATE, HANDOFF, ni el contrato (readonly).

## Reglas

- `INITIATIVE_CONTRACT.md` es **readonly** para subagentes. Cambio → `[CONTRACT-CHANGE]`.
- `MEMORY_PACKET_<id>.md`: máx. 10 facts. Allowed Global References por defecto:
  `INITIATIVE_CONTRACT.md`, `BEHAVIOR_DELTA_<id>.md`, `STORY_<id>.md`.
- Nunca guardar secretos, tokens, credenciales, PII ni dumps productivos en ningún artifact.
- `TASK_STATE.md` debe quedar <80 líneas: es solo un índice que enruta al estado scoped.
