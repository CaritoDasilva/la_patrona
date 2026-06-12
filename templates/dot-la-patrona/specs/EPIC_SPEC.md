# EPIC_SPEC — <EPIC-KEY>

## 1. Gate de trazabilidad
Status / link a traceability.md / patch / Owner approval.

## 2. Historias y ownership
| Historia | Resumen | Profile | Owner técnico | depends-on |
|----------|---------|---------|---------------|------------|

## 3. Governance de decisiones
Quién aprueba qué. Owner Decision Cards pendientes/aprobadas.

## 4. Arquitectura del swarm (FASE 2.5)
- PL (manager), specialists, canales permitidos y prohibidos.
- Agent Architecture Check por agente: why agent, input, output, owns, reads, Verification
  Command, riesgo, Stop Condition.

## 5. Memory slicing
Política de MEMORY_PACKET (≤10 facts) y Allowed Global References.

## 6. Matriz de paralelización
- MAX_PARALLEL: <config>
- Tiers:
  - tier_0: <historias>
  - tier_1: <historias>

## 7. Territory map
Link/resumen del mapa owns/reads por historia (FASE 3).

## 8. Plan de integración
Orden producer↔consumer, contratos, tests globales, orden de merge/deploy.

## 9. Tags operativos y evidence package
Tags esperados y qué evidencia se exige por historia.
