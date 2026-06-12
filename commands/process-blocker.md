---
description: Procesar un [BLOCKER] / [CONTRACT-CHANGE] / [MEMORY-REQUEST] reportado por un subagente.
argument-hint: <ISSUE-KEY> [reporte del subagente]
---

Cargá la skill `la-patrona` y procesá este bloqueo como PL.

Story: <ISSUE-KEY>
Tag reportado: [BLOCKER] | [CONTRACT-CHANGE] | [MEMORY-REQUEST]
Detalle:
<pegar reporte del subagente>

Como PL:
- identificá las stories impactadas
- actualizá `INITIATIVE_CONTRACT.md`, generá `MEMORY_PATCH` o mandá al backlog según corresponda
- pausá los tiers dependientes si hay riesgo
- definí la decisión requerida del Owner (si la hay) con una Owner Decision Card
- devolvé un patch/prompts de reanudación para las stories afectadas

No reanudes ninguna story dependiente hasta resolver el contrato o conseguir la decisión.
