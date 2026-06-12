---
description: Ejecutar una épica completa con el flujo la_patrona AI-run / Owner-gated.
argument-hint: <EPIC-KEY> [links a requisitos y diseño]
---

Cargá la skill `la-patrona` y ejecutá la épica con el flujo AI-run, human-gated.

Inputs:
- Requisitos (qué): <link o path>
- Diseño / decisión técnica (cómo): <link o path>
- Owner: <nombre>

Primero generá `.la-patrona/specs/traceability.md` y, si hay gaps o contradicciones,
`patch_proposal.md`. **No crees branches, worktrees ni subagentes** hasta que el gate de
trazabilidad y el corte de historias queden aprobados por el Owner (FASE -1 y FASE 1).

Salida esperada:
- estado del gate de trazabilidad
- historias detectadas + tiers
- matriz de paralelización (MAX_PARALLEL del config)
- riesgos / bloqueos
- próximo gate que requiere aprobación del Owner
