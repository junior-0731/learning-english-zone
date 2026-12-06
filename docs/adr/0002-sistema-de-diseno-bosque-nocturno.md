# ADR-0002 · Adoptar la paleta Bosque Nocturno y tokens semánticos

- **Estado:** Aceptado
- **Fecha:** 2026-12-06
- **Decide:** PO (`@junior-0731`) · **Propone:** agente de diseño

## Contexto
La app necesita una identidad visual coherente, accesible (WCAG 2.2 AA) y cómoda para sesiones diarias de 30-45 minutos frente al PC. El estudio suele ser de noche, después de ver un capítulo de la serie.

## Opciones consideradas
1. **Aurora Índigo (claro):** índigo `#4338CA` + coral `#FF7A59` sobre neutros azulados. Concentración y calidez; 7.9:1 del primario sobre blanco.
2. **Bosque Nocturno (oscuro):** menta `#3DDC97` + ámbar `#FFB547` sobre verde casi negro `#0E1513`. Calma y bajo brillo; 9.35:1 del primario sobre superficie.

## Decisión
El PO eligió **Bosque Nocturno** como tema por defecto. **Aurora Índigo** queda como tema claro alternativo. Ambos usan el **mismo conjunto de tokens semánticos** (`bg/*`, `text/*`, `border/*`, `brand/*`, `status/*`). Tipografía Plus Jakarta Sans + JetBrains Mono. Iconos Lucide.

## Consecuencias
- `:root` define los valores de Bosque Nocturno; `[data-theme="aurora"]` el tema claro.
- El código nunca usa HEX directamente: solo variables CSS/Tailwind (`AGENTS.md` §9).
- Las 8 pantallas de Figma usan Bosque Nocturno. Todas las combinaciones están verificadas en `docs/06-sistema-de-diseno.md`.
- Un selector de tema es opcional y barato; si se quiere, se agrega como historia nueva.

## Verificación
Auditoría de accesibilidad (axe) sin errores de contraste en las pantallas del MVP.
