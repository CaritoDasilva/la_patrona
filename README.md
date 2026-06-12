# la-patrona

Orquestador de épicas **AI-run / human-gated** (vendor-neutral). Descompone una épica en
historias aisladas, las ejecuta con subagentes de contexto fresco y las integra con
evidencia verificable. La IA ejecuta; un humano (**Owner**) autoriza los gates riesgosos
o irreversibles.

Funciona igual en **Claude Code** y en **Cowork**: el protocolo es el mismo y todo el
estado vive en `.la-patrona/` dentro del repo, así que una sesión puede continuar lo que
otra empezó.

## Qué incluye

- `skills/la-patrona/` — el orquestador (Project Lead). Entrypoint del protocolo.
- `agents/story-specialist.md` — el subagente que ejecuta **una** historia en su territorio.
- `commands/` — 11 escenarios listos (épica, story, bugfix, contrato FE/BE, producer,
  consumer, PR review, coverage, subagente, bloqueo, deploy).
- `templates/dot-la-patrona/` — plantillas de specs, memoria y estado retomable.
- `config/la-patrona.config.json` — política: paralelismo, coverage, base branch, e2e runner.

## Instalación

### Claude Code
```
/plugin marketplace add <ruta-o-repo>/la-patrona
/plugin install la-patrona
```
Luego: la skill `la-patrona` y los comandos `/epic-run`, `/story-run`, etc. quedan disponibles.

### Cowork
Instalá el plugin desde tu marketplace/carpeta. La skill `la-patrona` aparece para invocar
con el Skill tool y los escenarios como skills. Los subagentes usan el Agent tool con
`isolation: "worktree"` para el paralelismo aislado.

## Uso rápido

1. Copiá `templates/dot-la-patrona/` como `.la-patrona/` en el repo objetivo.
2. Completá `config/la-patrona.config.json`.
3. Arrancá con `/epic-run` (épica completa) o `/story-run` (una historia).
4. La IA se detiene en cada gate humano hasta tu aprobación.

## Principios no negociables

- La IA ejecuta; el Owner autoriza los gates irreversibles.
- Sin trazabilidad (requisitos ↔ diseño) no se crean ramas ni subagentes.
- Sin `STORY` + `MEMORY_PACKET` + `Functional Test Matrix` no se abre subagente.
- Una historia: responsabilidad única, branch propia, PR propio, máx. 15 archivos.
- Patrón manager/specialists: todo pasa por el PL. No hay canal libre agente↔agente.
- Loop Guard: 2 intentos sin avance verificable → el subagente se detiene y devuelve control.
