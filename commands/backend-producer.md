---
description: Ejecutar una historia como Backend Producer (API/servicio/contrato).
argument-hint: <ISSUE-KEY> <repo backend>
---

Cargá la skill `la-patrona` y ejecutá esta historia como **Backend Producer**.

Ticket: <ISSUE-KEY>
Repo: <repo backend / servicio>
Contrato compartido: <INITIATIVE_CONTRACT.md o CONTRACT_<id>.md>

Checklist obligatorio:
- handler/controller delgado
- service / use case con reglas de negocio
- client / repository con timeouts, retries seguros y mapping
- validación de inputs, auth y errores user-safe
- observabilidad: logs/métricas/trazas relevantes
- tests: handler, service, client, contract e integración si aplica

Si falta un campo contractual, reportá `[BLOCKER]` o `[CONTRACT-CHANGE]`. No inventes shape
ni defaults.
