# AGENTS.md

Guía operativa canónica de **Persephone**, el servidor MCP que conecta Claude
Code con Discord y Telegram. Estas reglas son obligatorias para cualquier
trabajo humano o automatizado en este repositorio.

`AGENTS.md` es la única fuente de normas. Claude Code lo carga mediante
`CLAUDE.md`. El contexto técnico anterior se conserva en
[`docs/agents/legacy-claude-context.md`](docs/agents/legacy-claude-context.md),
pero no puede contradecir este contrato.

## 1. Diseño antes que implementación

El diseño maestro vive en [`docs/product/`](docs/product/README.md). Contiene la
promesa de producto, principios, decisiones y mapa de capacidades. Las specs se
derivan de ese diseño. Si una spec lo contradice, se corrige y aprueba primero
el diseño.

Las decisiones reconstruidas desde código o documentación heredada se marcan
**inferidas** hasta recibir aprobación explícita.

## 2. Desarrollo dirigido por specs

Nada nuevo se implementa sin esta cadena:

```text
docs/product/ → spec.md → roadmap.md → tasks/<task-N>/task.md → prompts/<prompt-M>.md
```

| Artefacto | Responde a |
|-----------|-------------|
| `docs/product/*` | qué producto construimos y qué lo gobierna |
| `spec.md` | qué cambia y por qué |
| `roadmap.md` | fases, orden y dependencias |
| `task.md` | unidad concreta, criterios y verificación |
| `prompts/*.md` | ejecución autocontenida de una task |

La secuencia es estricta. Un prompt no sustituye una spec y no amplía el scope
de su task.

## 3. Estructura

```text
docs/spec/F-<slug>/
  spec.md
  roadmap.md
  tasks/task-1-<slug>/
    task.md
    prompts/prompt-1.md
```

Las plantillas viven en `docs/spec/_templates/`. Toda feature nueva nace también
en `INVENTORY.md` y en GitHub.

## 4. Estados y sincronización

| Estado | Significado |
|--------|-------------|
| ⬜ | pendiente |
| 📝 | spec en revisión |
| ✅ | spec aprobada |
| 🔨 | en implementación |
| ✔️ | hecho y verificado |

`spec.md`, `roadmap.md` y cada `task.md` llevan estado en el encabezado. Al
cambiarlo se actualizan en el mismo cambio:

1. el artefacto;
2. `INVENTORY.md`;
3. la issue o sub-issue;
4. los campos del Project descritos en `docs/sdd/github-project.md`.

Una task solo pasa a ✔️ con criterios verificados. Una feature solo pasa a ✔️
cuando todas sus tasks están en ✔️ y la proyección de GitHub coincide.

| Artefacto | GitHub |
|-----------|--------|
| `spec.md` | issue padre `F-nombre — descripción` |
| `task.md` | sub-issue `F-nombre / task-N — descripción` |
| estado SDD | campo `Spec` |
| ejecución | `Status` + issue abierta/cerrada |
| roadmap | fase, fechas y dependencias |

Correspondencia mínima: ✅ = abierta/Aprobada/Todo; 🔨 =
abierta/Implementando/In Progress; ✔️ = cerrada/Hecho/Done. Los cierres y campos
son independientes: se verifican, no se presuponen.

## 5. Inventario único

`INVENTORY.md` es el índice único. Una capacidad heredada permanece ⬜ hasta
reconstruir diseño, spec, roadmap, tasks y evidencia. Que exista código o tests
no la convierte automáticamente en ✔️.

## 6. Ciclo de calidad obligatorio

Ninguna feature se cierra sin completar, en este orden:

1. **Implementar** la spec.
2. **Atacar** sus garantías de forma adversarial.
3. **Revisar** coherencia y mantenibilidad.
4. **Medir** cobertura y métricas acordadas.
5. **Verificar** build, tests y escenarios reales.

La etapa Atacar es distinta de la revisión. En Persephone debe intentar, como
mínimo:

- filtrar tokens, rutas, errores internos o contenido privado;
- confundir Discord y Telegram o sus formatos de identificador;
- romper cancelación, timeouts, límites de tamaño y particionado de mensajes;
- explotar archivos, symlinks, rutas relativas o descargas remotas;
- desbordar o desordenar el buffer de mensajes;
- saltarse límites de botones, contenido o audio;
- bloquear el proceso con transcripción, red o espera persistente;
- romper el contrato MCP o devolver errores sensibles.

No se rebajan tests, límites o reglas de seguridad para hacer pasar CI.

## 7. Contratos y privacidad

- Todas las herramientas programan contra `MessagingClient`, no contra una
  plataforma concreta salvo en sus adaptadores.
- Los errores expuestos por MCP son genéricos; el detalle interno solo va a
  canales seguros de diagnóstico.
- Tokens y secretos nunca se versionan ni aparecen en logs, fixtures o errores.
- Los límites de Discord/Telegram, archivos, audio, espera y buffer son
  invariantes de producto y requieren tests de borde.
- Los cambios de schemas de herramientas, skills o manifest del plugin se
  actualizan juntos con tests y documentación.
- La transcripción local no debe enviar audio a terceros sin una decisión de
  producto y una spec explícita.

## 8. Commits y scope

Conventional Commits: `<type>(<scope>): <descripción>`. Tipos: `feat`, `fix`,
`docs`, `refactor`, `test`, `build`, `ci`, `chore`.

Una ruptura pública requiere `!`, nota `BREAKING CHANGE:`, decisión/ADR y versión
major. No se mezcla trabajo fuera de la task. Toda PR debe poder recorrerse
`prompt → task → roadmap → spec`.

## 9. Layout

| Ruta | Responsabilidad |
|------|-----------------|
| `src/` | servidor MCP, herramientas, plataformas y audio |
| `skills/` | flujos consumidos por Claude Code |
| `tests/` | tests Vitest |
| `docs/product/` | diseño maestro |
| `docs/spec/` | features SDD |
| `docs/sdd/` | operación del método |
| `docs/agents/` | contexto histórico auxiliar |

## 10. Cierre de sesión

Antes de terminar: estados sincronizados, enlaces válidos, issues/Project al
día, build/lint/tests relevantes ejecutados, evidencia adversarial escrita,
secretos ausentes y ningún cambio fuera de scope.
