# core-protocol — FASE -1 → 8 (vendor-neutral)

Flujo completo del orquestador. La IA ejecuta; el **Owner** autoriza los gates. Todo el
estado se escribe bajo `.la-patrona/` (ver `artifacts.md`).

---

## FASE -1 — Gate de Trazabilidad (Requisitos ↔ Diseño)

Antes de discovery técnico o de crear ramas:

1. Cargar requisitos (qué) y diseño/decisión técnica (cómo).
2. Generar `specs/traceability.md` mapeando cada fila:
   `Requisito | Decisión de diseño | Historia | Criterio de aceptación | Test | Estado`
3. Estados válidos: `covered`, `missing`, `contradiction`, `needs-owner-decision`.
4. Si hay `missing`/`contradiction`, generar `specs/patch_proposal.md` y **bloquear** hasta
   aprobación del Owner.

Salida:
```
## Gate de Trazabilidad
Status: approved | blocked
Traceability: .la-patrona/specs/traceability.md
Patch: .la-patrona/specs/patch_proposal.md | not required
Owner approval: yes | no
```

## FASE 0 — Resume Check

Buscar ejecución previa (marca `initiative-running` en `run/RUN_STATE.md`). Si existe,
preguntar si continuar o reiniciar. Saltar historias ya `Done`.

## FASE 1 — Discovery

1. **Cargar historias.** Por cada una: id, resumen, descripción, estado y dependencias
   declaradas (`depends-on:<id>`).
2. **Detectar alcance.** Agrupar por componente/repo. Si hay productor + consumidor en
   módulos distintos, mapear: quién produce, quién consume, el contrato
   (API/evento/interfaz), el mock/fixture compartido y el orden de integración.
3. **Grafo de dependencias → tiers:**
   ```
   tier_0 = historias sin dependencias
   tier_1 = historias que dependen de tier_0
   ...
   ```
   - `MAX_PARALLEL = 4` (config). Si un tier supera 4, dividir en lotes.
   - Nunca ejecutar tier N+1 hasta cerrar tier N.
   - Si hay <2 historias activas o no hay valor real en paralelizar → ejecutar directo,
     sin subagentes.

## FASE 2 — Specs AI-ready

Crear/actualizar bajo `.la-patrona/` (ver `artifacts.md` para el detalle de cada archivo):

- `specs/INITIATIVE_CONTRACT.md` — contrato compartido readonly (tipos, API/evento/interfaz,
  reglas). Si una historia necesita cambiarlo → `[CONTRACT-CHANGE]` y se pausan los
  consumidores dependientes.
- `specs/EPIC_SPEC.md` — gate de trazabilidad, historias y ownership, governance, swarm
  architecture, Agent Architecture Check, Owner Decision Cards, memory slicing, índice de
  TASK_STATE, checkpoint & loop guard, behavior delta, matriz de paralelización, territory
  map, plan de integración, tags y evidence package.
- `specs/STORY_<id>.md` por historia. Incluye:
  - **Execution profile**: `Producer | Consumer | Fullstack | QA | none`.
  - Branch `feature/<id>-<slug>` (+ worktree si hay paralelismo).
  - Scope permitido y fuera de scope. **Territory** `owns` / `reads`.
  - **Agent I/O Contract**: `input`, `output`, `owns`, `reads`, `Verification Command`,
    `Risk`, `Stop Condition`.
  - **Implementation Intent** (antes de editar). Criterios de aceptación.
  - **Functional Test Matrix** (obligatoria — sin ella no se abre subagente):
    ```
    | AC     | Estado   | Riesgo   | Escenario | Evidencia        |
    |--------|----------|----------|-----------|------------------|
    | AC-001 | success  | critical | FT-001    | screenshot/video |
    | AC-001 | loading  | medium   | FT-002    | screenshot       |
    | AC-001 | error    | critical | FT-003    | trace/log        |
    | AC-001 | empty    | medium   | FT-004    | screenshot       |
    | AC-001 | auth     | critical | FT-005    | trace            |
    | AC-001 | falla de dependencia | critical | FT-006 | trace |
    ```
  - Loop Guard: máx. 2 intentos sin avance. Behavior Delta o `not-applicable` con razón.
- `specs/BEHAVIOR_DELTA_<id>.md` por historia con cambio observable: operación
  (`ADDED/MODIFIED/REMOVED`), requisito observable, fuente del comportamiento actual si es
  MODIFIED/REMOVED, escenarios Given/When/Then, mapeo requisito→historia→AC→test y Verify
  Gate (`Completeness/Correctness/Coherence`).

### Memory Slicing
El PL genera `memory/MEMORY_PACKET_<id>.md` por historia con **máx. 10 facts accionables**.
Por fact: `type`, `source`, `scope`, `confidence`, `expires`, `action required`. Marcar
memoria vieja/conflictiva/fuera de scope en `Do Not Apply`. `Allowed Global References` por
defecto: solo `INITIATIVE_CONTRACT.md`, `BEHAVIOR_DELTA_<id>.md` y `STORY_<id>.md`. Sin
Memory Packet derivado de fuentes confiables (≤10 facts) → no se abre subagente.

### Contract Handshake (producer ↔ consumer)
Si hay producer y consumer en módulos distintos: definir endpoint/evento/interfaz,
request/response, errores, auth, fixture/mock compartido, backward-compat, checkpoints
(contract approved → consumer mock aligned → producer contract test → integración) y orden
de merge/deploy. **Sin contrato aprobado no se abren subagentes de implementación**: primero
una mini-fase de contrato que produce `specs/CONTRACT_<id>.md`; luego producer y consumer
implementan en paralelo desde el mismo contrato.

### ADR
Crear `specs/ADR_<decision>.md` solo si la decisión afecta más de un módulo, es difícil de
revertir, o tiene costo/riesgo alto. Requiere: opciones, consecuencias, reversibilidad/
migration path y sign-off del Owner. Sin eso, no crear ramas para las historias afectadas.

## FASE 2.5 — Swarm Readiness & Agent Architecture Check

Antes de paralelizar, declarar en `EPIC_SPEC.md`:
- **Swarm Architecture**: PL manager, specialists, canales permitidos y prohibidos.
- **Agent Architecture Check**: por agente → why agent, input, output, owns, reads,
  Verification Command, riesgo y Stop Condition.
- **Owner Decision Cards**: decisiones humanas pendientes/aprobadas con evidencia.

Regla: si hay <2 historias activas, sin valor claro de paralelismo, u ownership compartido
sin resolver → ejecución directa sin subagentes.

## FASE 3 — Territory Map

Por historia:
```json
{
  "ST-101": {
    "owns": ["src/components/Nuevo/**"],
    "reads": ["src/types/shared.ts"],
    "produces": ["Nuevo props interface"],
    "consumes": ["API-001"]
  }
}
```
- Un archivo solo puede estar en `owns` de **una** historia.
- Si dos historias necesitan el mismo archivo → crear historia "shared" o moverlo al contrato.

## FASE 4 — Branches, Worktrees y Subagentes

### 4.1 Precrear branch (desde la rama base, p.ej. `main`/`develop`)
```bash
git checkout <base> && git pull
git checkout -b feature/<id-lowercase>-<slug>
git push -u origin feature/<id-lowercase>-<slug>
git checkout <base>
```
- Branch + worktree aislado por historia si hay paralelismo. No mezclar historias en un PR.
- Si el PR supera 15 archivos, dividir la historia antes de seguir.

### 4.2 Abrir el subagente
Usá el subagente `story-specialist` (ver `agents/story-specialist.md`) con contexto fresco.
- **Claude Code**: `Task` con `subagent_type: story-specialist`.
- **Cowork**: `Agent` con `subagent_type: claude` e `isolation: "worktree"`.

Entregale SOLO: Story Brief, `STORY_<id>.md`, `MEMORY_PACKET_<id>.md` y contratos readonly.
Nunca el chat completo ni la memoria global.

## FASE 5 — Monitoreo activo

Ver la matriz de tags en `gates.md`. Sin tag, sin Agent Run Card, sin
Implementation/Verification result → tratar como `[FAILED]`. Loop Guard activado → tratar
como `[BLOCKER]`: pausar dependientes, actualizar RUN_STATE/HANDOFF y decidir relanzar con
más contexto, dividir scope o escalar al Owner.

## FASE 6 — Integración Global (al cerrar cada tier)

- Validar cada PR de historia aislado.
- Actualizar TASK_STATE / RUN_STATE / HANDOFF antes de avanzar de tier.
- Tests globales de los módulos tocados + integración producer↔consumer si aplica.
- Behavior Delta Verify (completeness/correctness/coherence) por historia.
- Procesar `[MEMORY-REQUEST]` → `MEMORY_PATCH` → broadcast solo a historias impactadas.
- Verificar que todo ADR requerido esté aceptado y linkeado.
- Pausar si hay contratos rotos, tests globales fallidos o evidencia incompleta.

## FASE 7 — Deploy Ready

Generar `specs/DEPLOY_SOURCE.md` solo con: PRs reales, evidencia funcional real, resultado
de regresión, quality gates, rollout, rollback, orden de deploy + integración validada,
SPEC_ARCHIVE actualizado, métricas, criticidad y readiness del Owner. Toda evidencia visual
debe ser revisable y **sin secretos/PII/datos sensibles**.

## FASE 8 — Reporte Final y Cleanup

```markdown
## la_patrona — <EPIC> — Reporte
### Tiers ejecutados
### Estado por historia
| Historia | Tag | Estado | PR | Branch | Files | Notas |
### Orden de merge recomendado
### Contract changes / Lock file conflicts
### Memory / Task State / Handoff
### Deploy
### Spec Archive
```
```bash
git worktree list
git worktree remove ../worktree-<id> --force
git worktree prune
```
El cleanup elimina worktrees físicos, no branches remotos ni PRs.
