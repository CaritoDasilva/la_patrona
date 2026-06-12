---
description: Cerrar la épica y generar DEPLOY_SOURCE solo con evidencia real (FASE 7-8).
argument-hint: <EPIC-KEY>
---

Cargá la skill `la-patrona` y prepará el cierre y `DEPLOY_SOURCE.md` de la épica <EPIC-KEY>.

Antes de generar DEPLOY_SOURCE, verificá:
- PRs reales por story
- Functional Test Matrix ejecutada
- regresión @smoke + @critical cuando aplique
- quality gates y reviews
- Behavior Delta Verify aprobado
- `SPEC_ARCHIVE.md` actualizado solo con comportamiento implementado
- `MEMORY_PROMOTION_LOG.md` cerrado
- rollout, rollback, métricas, criticidad y orden de deploy producer/consumer
- Owner readiness (go/no-go)

Salida:
- reporte final por tier/story
- orden de merge/deploy
- bloqueos o deuda aceptada
- `DEPLOY_SOURCE.md` listo

No inventes evidencia. Si falta cualquier insumo real → bloqueá y reportá qué falta.
