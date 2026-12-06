# Documentación · Learning English Zone

> Punto de entrada a la documentación del producto, del proceso y del diseño. Todo en español.
> **Para agentes de IA:** empieza por [`AGENTS.md`](../AGENTS.md).

| # | Documento | Para qué sirve | Lectores |
|---|---|---|---|
| 01 | [Visión y alcance](01-vision-y-alcance.md) | Qué es la app, para quién, objetivos, alcance, requisitos no funcionales, arquitectura y glosario | Todos |
| 02 | [Casos de uso](02-casos-de-uso.md) | Actores, diagrama, 19 casos de uso detallados, reglas de negocio (RN) y trazabilidad | PO, agentes |
| 03 | [Historias de usuario](03-historias-de-usuario.md) | 41 historias INVEST con criterios Gherkin, puntos, prioridad y mapa por versión | PO, agentes |
| 04 | [Metodología ágil](04-metodologia-agil.md) | Scrumban + XP: roles, tablero, ceremonias, DoR, DoD, estimación, ramas, commits, versiones, métricas | PO, agentes |
| 05 | [Metodología agéntica](05-metodologia-agentica.md) | Cómo trabajan los agentes que construyen la app y cómo se diseñan los agentes de IA dentro de la app | Agentes, PO |
| 06 | [Sistema de diseño y Figma](06-sistema-de-diseno.md) | Paletas (con contraste WCAG), tipografía, tokens, componentes, pantallas y capturas | Agentes de frontend, PO |
| — | [ADRs](adr/) | Registro de decisiones de arquitectura | Todos |
| — | [`AGENTS.md`](../AGENTS.md) · [`CLAUDE.md`](../CLAUDE.md) | Contrato operativo para agentes de IA | Agentes |

## Enlaces rápidos
- **Figma:** <https://www.figma.com/design/UQ1Erl6oUHXB219Y3UKKKe>
- **Issues y épicas:** <https://github.com/junior-0731/learning-english-zone/issues>
- **Milestones (versiones):** <https://github.com/junior-0731/learning-english-zone/milestones>

## Cómo se mantiene esta documentación
- Cada PR que cambia comportamiento actualiza el documento afectado (parte de la DoD).
- Las reglas de negocio solo cambian con decisión del PO registrada en un ADR.
- Los cambios a `AGENTS.md` van en PRs `chore(agents): …`.
