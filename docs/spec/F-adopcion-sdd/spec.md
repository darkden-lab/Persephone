# Spec — F-adopcion-sdd

**Estado:** 🔨 en implementación  
**Fecha:** 2026-08-08  
**Deriva de:** [`docs/product/`](../../product/README.md)  
**GitHub:** [#30](https://github.com/darkden-lab/Persephone/issues/30)

## Problema

Persephone carece de una cadena única que conecte decisiones, implementación,
calidad y seguimiento externo.

## Objetivos

- Adoptar el SDD maduro de Eros/Nekopitsu adaptado al dominio MCP.
- Crear contrato canónico, diseño, inventario, plantillas y bootstrap trazable.
- Preservar el contexto técnico anterior.
- Preparar sincronización obligatoria con GitHub.

## No-objetivos

No cambiar herramientas, plataformas, audio, packaging ni runtime.

## Diseño

`AGENTS.md` gobierna; `CLAUDE.md` lo importa; `docs/product/` precede a
`docs/spec/`; `INVENTORY.md` indexa; GitHub proyecta estados. El contexto
heredado se mueve sin modificación a `docs/agents/`.

## Criterios de aceptación

- [x] Contrato, puente, diseño, inventario y plantillas creados.
- [x] Spec, roadmap, cuatro tasks y prompts creados.
- [x] Issues #30–#34 creadas.
- [ ] Sub-issues nativas y Project V2 operativos.
- [ ] Auditoría adversarial y revisión de PR completadas.

## Riesgos

| Riesgo | Mitigación |
|--------|------------|
| doble fuente de reglas | `AGENTS.md` único |
| inferencias tratadas como aprobadas | diseño en 📝 |
| contexto de Claude perdido | blob original preservado |
| tablero falso | cierre bloqueado por `PENDIENTE` |
