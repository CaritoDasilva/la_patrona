---
description: Lanzar un subagente de historia (contexto fresco) ya con specs y branch listos.
argument-hint: <ISSUE-KEY> <summary>
---

Lanzá el subagente `story-specialist` para esta historia. Úsalo cuando el PL ya creó specs,
memory packet, territory map, branch y Functional Test Matrix.

- **Claude Code**: `Task` con `subagent_type: story-specialist`.
- **Cowork**: `Agent` con `subagent_type: claude` e `isolation: "worktree"`.

Brief para el subagente:

```
Sos la_patrona ejecutando la story <ISSUE-KEY>: <SUMMARY>.

Specs:        .la-patrona/specs/
Memory:       .la-patrona/memory/MEMORY_PACKET_<ticket>.md
Checkpoint:   .la-patrona/run/CHECKPOINT_<ticket>.md

Territorio:
OWNS:
<paths>
READS:
<paths>

Reglas:
- no modifiques archivos fuera de OWNS
- INITIATIVE_CONTRACT.md es readonly
- usá solo MEMORY_PACKET_<ticket>.md y patches autorizados
- si necesitás más contexto → [MEMORY-REQUEST]
- si cambia el contrato → [CONTRACT-CHANGE]
- si hay bloqueo → [BLOCKER]

Output obligatorio: tag, estado, branch, PR si existe, diff summary, files changed count,
tests, evidencia, riesgos, bloqueos y memory candidates.
```
