---
description: Revisar un PR con las reglas del equipo, ordenando hallazgos por severidad.
argument-hint: <PR-link> <repo>
---

Cargá la skill `la-patrona` y revisá este PR con las reglas del equipo.

PR: <link>
Repo: <repo>

Aplicar:
- reglas del equipo y guidelines de PR review
- `coverage_policy` del config en archivos nuevos/modificados
- estados UI (loading/error/empty/success/auth/falla) cuando aplique
- patrones de cliente/BFF del repo
- auth, i18n, accesibilidad y seguridad según scope

Salida:
- hallazgos primero, ordenados por severidad
- archivo y línea
- impacto concreto
- test faltante o evidencia faltante
- preguntas abiertas
- recomendación: approve, comment o request changes
