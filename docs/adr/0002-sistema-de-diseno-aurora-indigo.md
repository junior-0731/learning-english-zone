# ADR-0002 · Adoptar la paleta Aurora Índigo y tokens semánticos

- **Estado:** Propuesto (pendiente de confirmación del PO)
- **Fecha:** 2026-12-06
- **Decide:** PO (`@junior-0731`) · **Propone:** agente de diseño

## Contexto
La app necesita una identidad visual coherente, accesible (WCAG 2.2 AA) y cómoda para sesiones diarias de 30-45 minutos frente al PC, con opción de tema oscuro.

## Opciones consideradas
1. **Aurora Índigo (claro):** índigo `#4338CA` + coral `#FF7A59` sobre neutros azulados. Concentración y calidez; contraste 7.9:1 del primario sobre blanco.
2. **Bosque Nocturno (oscuro):** menta `#3DDC97` + ámbar `#FFB547` sobre verde casi negro. Calma y bajo brillo para estudiar de noche.

## Decisión
Usar **Aurora Índigo** como tema por defecto y **Bosque Nocturno** como tema oscuro alternativo, ambos con el **mismo conjunto de tokens semánticos** (`bg/*`, `text/*`, `border/*`, `brand/*`, `status/*`). Tipografía Plus Jakarta Sans + JetBrains Mono. Iconos Lucide.

## Consecuencias
- El código nunca usa HEX directamente: solo variables CSS/Tailwind (`AGENTS.md` §9).
- El modo oscuro cuesta solo definir `[data-theme="bosque"]`.
- Todas las combinaciones de la paleta están verificadas en `docs/06-sistema-de-diseno.md`.

## Verificación
Auditoría de accesibilidad (axe) sin errores de contraste en las pantallas del MVP.
