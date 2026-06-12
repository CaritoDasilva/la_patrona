---
description: Resolver un bug fix de scope acotado sin refactors fuera del bug.
argument-hint: <repo> [descripción + pasos para reproducir]
---

Cargá la skill `la-patrona` y resolvé este bug fix de scope acotado (ruta rápida:
FASE 0 → 1 → 3 → 4.1 → 5 → 6 → 8, sumando functional si toca UI/API/flujo).

Repo: <repo>
Bug:
<descripción y pasos para reproducir>

Restricciones:
- No hagas refactors fuera del bug.
- Si el fix toca UI, BFF, auth, data fetching o flujo funcional, agregá/actualizá tests e2e
  (el e2e runner del `la-patrona.config`).
- Respetá la `coverage_policy` del config en archivos nuevos o modificados.
- Reportá comandos ejecutados, resultado, archivos tocados, riesgo residual y si queda algún
  follow-up para backlog.
