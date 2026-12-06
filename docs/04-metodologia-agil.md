# 04 · Metodología ágil

> **Estado:** vigente · **Versión:** 1.0 · **Fecha:** 2026-12-06
> Marco de trabajo: **Scrumban** adaptado a un equipo de **una persona + agentes de IA**, con prácticas de **XP** (TDD, integración continua, refactor, pequeños lotes), **GitHub Flow sobre `develop`**, **Conventional Commits** y **SemVer**. Los detalles de cómo trabajan los agentes están en [05 · Metodología agéntica](05-metodologia-agentica.md) y las reglas operativas en [`AGENTS.md`](../AGENTS.md).

## 1. Por qué Scrumban (y no Scrum puro ni Kanban puro)

| Necesidad del proyecto | Scrum aporta | Kanban aporta | Decisión |
|---|---|---|---|
| Hay una sola persona humana con tiempo variable | — | Flujo continuo sin ceremonias pesadas | Ceremonias mínimas y asíncronas |
| El trabajo lo implementan agentes que pueden ir muy rápido | — | Límites WIP que evitan PRs acumulados sin revisar | **WIP = 2** en "En revisión" |
| Hay versiones con puertas claras (milestones v0.1.0 → v1.0.0) | Iteraciones con objetivo | — | **Sprints de 2 semanas** con objetivo ligado al milestone |
| El método pedagógico debe validarse usándolo | Revisión al final de cada sprint | — | **Dogfooding**: el dueño usa la app a diario y eso alimenta el backlog |
| Calidad sin un QA dedicado | — | — | Prácticas XP: TDD, CI obligatoria, revisión humana de cada PR |

## 2. Roles

| Rol | Quién | Responsabilidades |
|---|---|---|
| **Product Owner (PO)** | herrera | Visión, prioridades, aceptación de historias, decisiones pedagógicas, aprobación y fusión de PRs. Única autoridad para cambiar reglas de negocio (RN). |
| **Revisor técnico** | herrera | Revisa cada PR con la checklist de la DoD; puede pedir cambios. |
| **Equipo de desarrollo** | Agentes de IA (Claude u otros) | Refinar, planear, implementar, probar, documentar y abrir PRs siguiendo `AGENTS.md`. |
| **Facilitador (Scrum Master)** | El agente coordinador | Mantiene el tablero al día, detecta bloqueos, propone mejoras en la retro, vigila WIP y DoR/DoD. |
| **Usuario de validación** | herrera (como estudiante) | Usa la app 30-45 min/día y reporta fricciones como issues `tipo:bug` o `tipo:feature`. |

## 3. Artefactos

| Artefacto | Dónde vive | Dueño |
|---|---|---|
| Visión y alcance | `docs/01-vision-y-alcance.md` | PO |
| Product backlog | Issues de GitHub (épicas + historias) con etiquetas y milestone | PO (prioriza) / agentes (refinan) |
| Sprint backlog | GitHub Projects, vista "Sprint actual" (campo *Iteration*) | Equipo |
| Incremento | Rama `develop` siempre desplegable localmente; tag por versión en `main` | Equipo |
| Definición de Listo / Hecho | Este documento y `AGENTS.md` | PO |
| Registro de decisiones | `docs/adr/` | Quien decide (PO aprueba) |
| Changelog | `CHANGELOG.md` (generado desde commits convencionales) | Equipo |

## 4. Tablero (GitHub Projects)

```
Backlog → Refinado (DoR ✓) → En progreso → En revisión (PR abierto) → Hecho
                               WIP ≤ 3        WIP ≤ 2
```

| Columna | Entra cuando… | Sale cuando… |
|---|---|---|
| **Backlog** | Existe el issue | Cumple la DoR |
| **Refinado** | Tiene criterios Gherkin, estimación, prioridad, diseño enlazado | Un agente lo toma y comenta su plan |
| **En progreso** | El agente publicó el plan en el issue y creó la rama | Abre PR con CI en verde |
| **En revisión** | PR abierto hacia `develop` | El PO aprueba y fusiona, o pide cambios (vuelve a En progreso) |
| **Hecho** | PR fusionado y DoD completa | — |

**Límites WIP:** máximo 3 en progreso y 2 en revisión. Si "En revisión" está lleno, los agentes **no empiezan trabajo nuevo**: atienden comentarios, mejoran pruebas o documentación.

**Clases de servicio:**
- 🔴 **Urgente** (`prioridad:alta` + `tipo:bug` que rompe la sesión diaria): salta la cola, se puede trabajar fuera del sprint.
- 🟠 **Fecha fija**: puertas de fase.
- ⚪ **Estándar**: el resto, en orden de prioridad.

## 5. Cadencia y ceremonias (ligeras y asíncronas)

| Ceremonia | Frecuencia | Duración | Formato | Salida |
|---|---|---|---|---|
| **Planificación de sprint** | Cada 2 semanas (lunes) | 30 min | El agente propone el sprint backlog según capacidad y prioridades; el PO ajusta | Objetivo del sprint + issues en la iteración |
| **Refinamiento** | Continuo, 1 vez por semana revisión | 20 min | El agente convierte épicas en historias con Gherkin; el PO valida | Historias en "Refinado" |
| **Daily asíncrona** | Cada día con trabajo | 2 min de lectura | El agente comenta en el issue activo: hecho / siguiente / bloqueos | Visibilidad sin reunión |
| **Revisión de sprint (demo)** | Cada 2 semanas (viernes) | 20 min | Video corto o capturas de lo terminado + uso real | Feedback → nuevos issues |
| **Retrospectiva** | Cada 2 semanas | 10 min | Plantilla abajo; el agente propone 1-2 mejoras al proceso o a `AGENTS.md` | Acciones con dueño |
| **Puerta de fase** | Al cerrar cada milestone | 30 min | Verificar el criterio de la puerta | Tag de versión o plan de corrección |

### Plantilla de retrospectiva (en un issue `tipo:docs`, etiqueta `retro`)
```markdown
## Retro sprint N (fechas)
**Objetivo del sprint:** … ¿Se cumplió? Sí / Parcial / No
**Métricas:** velocidad X pts · lead time medio Y días · PRs aprobados al primer intento Z %
### Qué funcionó
### Qué no funcionó
### Qué aprendieron los agentes (candidatos a AGENTS.md)
### Acciones (máximo 2)
- [ ] Acción · dueño · fecha
```

## 6. Definición de Hecho (DoD)

Una historia está **Hecha** solo si se cumple **todo**:

**Código y pruebas**
- [ ] Todos los escenarios Gherkin de la historia tienen prueba automática (unitaria, de integración o e2e) y pasan.
- [ ] Cobertura de líneas ≥ 80 % en el código de dominio tocado (servicios, FSRS, cobertura, comparadores).
- [ ] Lint y formato sin errores (`ruff`, `eslint`, `prettier`), tipos estrictos (`mypy`/pyright en backend si se adopta, `tsc --noEmit`).
- [ ] CI en verde en el PR.
- [ ] Sin secretos, sin `print`/`console.log` de depuración, sin código muerto.

**Producto y UX**
- [ ] Cumple las reglas de negocio aplicables (RN-xx) sin excepciones.
- [ ] La interfaz usa los tokens del sistema de diseño (sin HEX sueltos) y coincide con el frame de Figma o con el sistema si no hay frame.
- [ ] Accesible: navegable por teclado, foco visible, contraste AA, textos alternativos, sin depender solo del color.
- [ ] Textos de interfaz en español claro; contenido de práctica en inglés.

**IA (si aplica)**
- [ ] Prompt versionado en el repo y salida validada con esquema.
- [ ] Evaluación ejecutada con su dataset y umbral cumplido; resultado adjunto al PR.
- [ ] Comportamiento definido si el modelo no responde.

**Documentación y trazabilidad**
- [ ] PR enlaza el issue (`Closes #N`) y describe qué, por qué y cómo se probó.
- [ ] Documentación actualizada (README, docs, ADR si hubo decisión, `.env.example` si hay variables nuevas).
- [ ] Migraciones de base de datos reversibles (con `downgrade`).
- [ ] Revisado y fusionado por el PO.

## 7. Estimación y planificación de capacidad

- **Unidad:** puntos de historia Fibonacci. Referencia: *HU-F-02 (endpoint de salud) = 2 puntos*.
- **Capacidad inicial supuesta:** 20 puntos por sprint de 2 semanas. Se recalibra con la velocidad real a partir del sprint 3 (media móvil de 3 sprints).
- **Regla de partición:** nada mayor a 8 puntos entra a un sprint; las historias de 13 se parten por escenario o por capa.
- **Margen:** 20 % de la capacidad se reserva para bugs del uso diario y deuda técnica.

### Plan de versiones (roadmap)
Backlog actual: 41 historias, 183 puntos (ver [03](03-historias-de-usuario.md#3-resumen-del-backlog)).

| Versión | Milestone | Contenido | Puntos | Sprints estimados | Puerta |
|---|---|---|---|---|---|
| v0.1.0 | Fase 0 · Preparación | HU-F-01…05, docs, datos semilla | 18 + docs | 1 | `docker compose up` levanta todo |
| v0.2.0 | Fase 1 · MVP | M0, M2, SD, M9 | 67 | 4 | **7 días de uso real** sin bugs bloqueantes |
| v0.3.0 | Fase 2 · Escucha y voz | M4, M5, LV | 31 | 2 | Marca bien los fallos de dictado y pronunciación |
| v0.4.0 | Fase 3 · Corrector y contenido | M6, M8, M3 | 38 | 2 | Corrector ≥ 16/20 en la evaluación |
| v1.0.0 | Fase 4 · Conversación y portafolio | M7, M1, HU-M0-05, README final, video | 29 + docs | 2 | Publicación en el portafolio |

## 8. Flujo de ramas, commits y versiones

### Ramas (GitHub Flow sobre `develop`)
```mermaid
gitGraph
  commit id: "v0.1.0" tag: "v0.1.0"
  branch develop
  checkout develop
  commit id: "base"
  branch feature-10-fsrs
  checkout feature-10-fsrs
  commit id: "test: escenarios FSRS"
  commit id: "feat(srs): scheduler FSRS"
  checkout develop
  merge feature-10-fsrs
  branch fix-31-timer-pausa
  checkout fix-31-timer-pausa
  commit id: "fix(session): pausa"
  checkout develop
  merge fix-31-timer-pausa
  checkout main
  merge develop tag: "v0.2.0"
```

| Rama | Uso | Nombre |
|---|---|---|
| `main` | Solo versiones publicadas; cada merge lleva tag SemVer | — |
| `develop` | Integración; siempre funcional | — |
| Trabajo | Una por issue, desde `develop` | `feature/<issue>-<slug>`, `fix/<issue>-<slug>`, `docs/<slug>`, `chore/<slug>`, `ci/<slug>`, `data/<slug>` |
| Hotfix | Bug crítico en una versión publicada, desde `main` | `hotfix/<issue>-<slug>` (se fusiona a `main` y `develop`) |

**Protección de ramas:** `main` y `develop` exigen PR, CI en verde y aprobación del PO. Nadie (ni agentes) hace push directo.

### Commits (Conventional Commits 1.0)
```
<tipo>(<ámbito>): <resumen en imperativo, minúsculas, ≤ 72 caracteres>

<cuerpo opcional: qué y por qué>

Refs: #<issue>
```
Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `chore`, `ci`, `build`, `data`, `style`. Ámbitos sugeridos: `auth`, `srs`, `session`, `progress`, `listening`, `pron`, `corrector`, `grammar`, `library`, `roleplay`, `diagnostic`, `ui`, `ai`, `infra`, `agents`.

### Versionado (SemVer 2.0)
- `MAJOR`: cambio incompatible de datos o API pública (después de v1.0.0).
- `MINOR`: cierre de una fase/milestone o funcionalidad nueva.
- `PATCH`: correcciones.
- Proceso de release: PR `develop → main` con notas → tag `vX.Y.Z` → GitHub Release con changelog generado.

## 9. Etiquetas

Ya configuradas con `scripts/setup-github.sh`:

| Grupo | Etiquetas |
|---|---|
| Tipo | `tipo:feature`, `tipo:bug`, `tipo:chore`, `tipo:docs`, `tipo:ci`, `tipo:data`, `tipo:epic` |
| Área | `area:backend`, `area:frontend`, `area:ia`, `area:infra` |
| Fase | `fase:0` … `fase:4` |
| Prioridad | `prioridad:alta`, `prioridad:media`, `prioridad:baja` |

Etiquetas adicionales recomendadas: `historia` (issue hijo de una épica), `bloqueado`, `necesita-decision` (espera al PO), `agente:en-curso` (un agente lo tiene tomado), `retro`.

## 10. Métricas de flujo y calidad

| Métrica | Cómo se mide | Objetivo |
|---|---|---|
| Velocidad | Puntos cerrados por sprint | Estable ± 20 % |
| Lead time | Issue "En progreso" → "Hecho" | ≤ 3 días por historia de ≤ 5 puntos |
| Tiempo en revisión | PR abierto → fusionado | ≤ 24 h |
| Aprobación al primer intento | PRs fusionados sin "Request changes" / total | ≥ 70 % |
| Tasa de defectos escapados | Bugs encontrados en uso diario por sprint | Tendencia a la baja |
| Salud de CI | % de ejecuciones en verde en `develop` | ≥ 95 % |
| Métrica de producto | Días con sesión completada (dogfooding) | ≥ 80 % |

## 11. Gestión de riesgos

| Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|
| El PO no tiene tiempo para revisar | Media | Alto | WIP de revisión = 2; PRs pequeños (< 400 líneas); descripción con capturas |
| Modelos locales lentos o imprecisos | Media | Alto | Benchmarks en fase 0; evaluaciones con umbral; degradación elegante sin IA |
| Alcance creciente | Alta | Medio | Todo cambio de alcance pasa por el backlog y la priorización del PO |
| Agentes introducen deuda técnica | Media | Medio | DoD estricta, 20 % de capacidad para deuda, revisión humana obligatoria |
| Contenido con derechos de autor | Baja | Alto | Solo contenido propio del usuario, nunca en el repo (RN-13) |
| Abandono del hábito de estudio | Media | Alto | La app es el propio antídoto: racha, plan corto, medición honesta |
