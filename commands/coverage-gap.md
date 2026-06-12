---
description: Cerrar un gap de tests/coverage sin tocar producto salvo bug real.
argument-hint: <repo> <archivos objetivo>
---

Cargá la skill `la-patrona` y cerremos este gap de tests/coverage.

Repo: <repo>
Archivos objetivo:
- <path>

Objetivo:
- descubrir el comando real de unit/coverage del repo (de `la-patrona.config`)
- agregar tests faltantes hasta cumplir la `coverage_policy` en archivos nuevos/modificados
- si toca flujo UI/API, agregar o ajustar e2e con tags @smoke, @critical o @regression

No cambies comportamiento de producto salvo bug real detectado por el test.
Reportá coverage por archivo, comando ejecutado, resultado y evidencia funcional si aplica.
