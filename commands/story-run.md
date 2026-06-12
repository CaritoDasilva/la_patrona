---
description: Trabajar una historia/ticket individual con el flujo completo (FASE 0→8).
argument-hint: <ISSUE-KEY> [descripción]
---

Cargá la skill `la-patrona` y trabajá esta historia con el flujo completo del equipo, sin
abrir runner de épica.

Ticket: <ISSUE-KEY>
Descripción:
<pegar texto completo>

Reglas:
- Cargá el contexto de la historia (ticket + convenciones del repo).
- Clasificá la ruta: feature, bug fix, coverage, PR review o spike.
- Definí plan, riesgos, criterio de done y Paquete de Evidencia.
- Antes de implementar, confirmá branch `feature/<ticket>-<slug>`, scope, comandos reales
  de test (de `la-patrona.config`) y dependencias externas.
- Cerrá con estado de gates, evidencias, pendientes y aprendizaje para `MEMORY_PROMOTION_LOG`.
