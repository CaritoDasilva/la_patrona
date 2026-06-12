---
description: Armar el Contract Handshake producer/consumer antes de implementar en paralelo.
argument-hint: <PRODUCER-KEY> <CONSUMER-KEY>
---

Cargá la skill `la-patrona` y armá el Contract Handshake producer/consumer para estas
historias. **Contrato primero**: nadie implementa producto hasta que el contrato esté aprobado.

Producer (backend / servicio):
- Ticket: <BE-KEY>
- Repo: <repo backend>

Consumer (frontend / UI):
- Ticket: <FE-KEY>
- Repo: <repo frontend>

Necesito:
- `.la-patrona/specs/CONTRACT_<id>.md` (o sección equivalente en `INITIATIVE_CONTRACT.md`).
- endpoint/evento, request, response, errores, auth, locale/tenant, flags, compatibilidad y
  fixture/mock compartido.
- orden de merge/deploy y checkpoints: contract approved → mock aligned → producer contract
  test → consumer mock test → integración producer/consumer.

No arranques producto hasta que el contrato esté aprobado por el Owner.
