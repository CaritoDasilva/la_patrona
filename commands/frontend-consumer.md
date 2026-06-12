---
description: Ejecutar una historia como Frontend Consumer (UI que consume un contrato).
argument-hint: <ISSUE-KEY> <repo frontend>
---

Cargá la skill `la-patrona` y ejecutá esta historia como **Frontend Consumer**.

Ticket: <ISSUE-KEY>
Repo: <repo frontend / UI>
Contrato consumido: <INITIATIVE_CONTRACT.md o CONTRACT_<id>.md>
Diseño: <link o selección si aplica>

Checklist obligatorio:
- contrato consumido sin inventar campos
- estados UI: loading, error, empty, success, auth, falla de API
- tipos sin `any` innecesario
- i18n, locale/tenant y accesibilidad
- mock/stub alineado al contrato
- tests component/hook/client y e2e desde la Functional Test Matrix
- evidencia visual/funcional (screenshots o trace) cuando aplique
