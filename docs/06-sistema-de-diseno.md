# 06 · Sistema de diseño y pantallas (Figma)

> **Estado:** vigente · **Versión:** 1.0 · **Fecha:** 2026-12-06
> **Archivo de Figma:** [Learning English Zone — App y Sistema de diseño](https://www.figma.com/design/UQ1Erl6oUHXB219Y3UKKKe)
> Figma es la referencia visual; **este documento y los tokens del código son la fuente de verdad** para implementar. Si Figma y el código difieren, se abre un issue y el PO decide.

## 1. Estructura del archivo de Figma

| Página | Contenido |
|---|---|
| **00 · Portada** | Resumen del proyecto, índice de pantallas y decisiones de diseño. |
| **01 · Sistema de diseño** | Variables de color (dos colecciones, una por paleta), variables de dimensión, estilos de texto, sombra, iconos y componentes: Button, Tag, NavItem, Sidebar, StatCard, Input, ProgressBar, RatingButton. Tableros de paletas y tipografía. |
| **02 · Pantallas** | 8 pantallas de escritorio 1440 × 900 construidas con los componentes y variables. |

## 2. Pantallas

| # | Pantalla | Casos de uso | Enlace directo |
|---|---|---|---|
| 01 | Login | CU-01, CU-02 | [Abrir en Figma](https://www.figma.com/design/UQ1Erl6oUHXB219Y3UKKKe?node-id=5-2) |
| 02 | Inicio (panel) | CU-03, CU-05, CU-14, CU-17 | [Abrir en Figma](https://www.figma.com/design/UQ1Erl6oUHXB219Y3UKKKe?node-id=5-55) |
| 03 | Sesión diaria guiada | CU-05 | [Abrir en Figma](https://www.figma.com/design/UQ1Erl6oUHXB219Y3UKKKe?node-id=8-184) |
| 04 | Repaso espaciado (FSRS) | CU-06 | [Abrir en Figma](https://www.figma.com/design/UQ1Erl6oUHXB219Y3UKKKe?node-id=8-337) |
| 05 | Escucha y dictado | CU-07, CU-13 | [Abrir en Figma](https://www.figma.com/design/UQ1Erl6oUHXB219Y3UKKKe?node-id=10-313) |
| 06 | Pronunciación (pares mínimos) | CU-08, CU-09 | [Abrir en Figma](https://www.figma.com/design/UQ1Erl6oUHXB219Y3UKKKe?node-id=10-524) |
| 07 | Roleplay y Corrector L1 | CU-10, CU-11 | [Abrir en Figma](https://www.figma.com/design/UQ1Erl6oUHXB219Y3UKKKe?node-id=11-473) |
| 08 | Progreso | CU-15, CU-16 | [Abrir en Figma](https://www.figma.com/design/UQ1Erl6oUHXB219Y3UKKKe?node-id=11-647) |

### Capturas

| | |
|---|---|
| **01 · Login**<br>![Login](assets/figma/01-login.png) | **02 · Inicio**<br>![Inicio](assets/figma/02-inicio.png) |
| **03 · Sesión diaria**<br>![Sesión diaria](assets/figma/03-sesion-diaria.png) | **04 · Repaso FSRS**<br>![Repaso](assets/figma/04-repaso-fsrs.png) |
| **05 · Escucha y dictado**<br>![Dictado](assets/figma/05-escucha-dictado.png) | **06 · Pronunciación**<br>![Pronunciación](assets/figma/06-pronunciacion.png) |
| **07 · Roleplay y Corrector L1**<br>![Roleplay](assets/figma/07-roleplay-corrector.png) | **08 · Progreso**<br>![Progreso](assets/figma/08-progreso.png) |

### Decisiones de UX por pantalla

- **Login:** panel de marca con la promesa honesta del método ("con método, no con suerte") y beneficios concretos; formulario corto con etiquetas siempre visibles.
- **Inicio:** una sola acción primaria ("Empezar sesión de hoy"). Métricas que importan: racha, horas hacia 250 h, repasos pendientes en minutos, vocabulario. La tarjeta "Tu serie" conecta la inmersión real (p. ej. The Big Bang Theory) con el repaso.
- **Sesión diaria:** pasos visibles, temporizador por bloque y "¿Por qué este bloque?" para que el método sea comprensible y motive.
- **Repaso:** la frase en inglés es la protagonista (estilo *Card EN* 36 px). Los botones de calificación muestran el próximo intervalo. Atajos de teclado siempre visibles.
- **Escucha y dictado:** reproductor con velocidades 0.75x/1.0x, comparación palabra a palabra con la palabra fallada marcada por **borde y color** (no solo color) y explicación de habla conectada.
- **Pronunciación:** el par mínimo en grande con IPA, botón de grabar de 88 px y retroalimentación que dice **qué entendió Whisper**.
- **Roleplay y Corrector:** conversación limpia sin correcciones; el panel de correcciones aparece al final (RN-04), con texto original tachado, versión correcta y la etiqueta del catálogo L1.
- **Progreso:** horas reales por semana con su valor en texto sobre cada barra, tiempo por habilidad y "errores que ya no cometes" como refuerzo positivo.

## 3. Paletas de color

Se diseñaron dos paletas completas con los mismos **roles semánticos**, de modo que cambiar de una a otra es solo cambiar el valor de las variables.

> **Decisión del PO (2026-12-06):** la paleta principal es **Bosque Nocturno (tema oscuro)**. Aurora Índigo queda como tema claro alternativo. Las 8 pantallas de Figma usan Bosque Nocturno. Ver [ADR-0002](adr/0002-sistema-de-diseno-bosque-nocturno.md).

![Paletas](assets/figma/ds-paletas.png)

### Paleta principal · **Bosque Nocturno** (elegida, tema oscuro)

Verde bosque casi negro con menta luminosa para la acción y ámbar para logros. Inspirada en estudiar de noche después de un capítulo de la serie: **calma, bajo brillo y foco**. Es el tema por defecto de la app.

| Token | HEX | Rol |
|---|---|---|
| `bg/canvas` | `#0E1513` | Fondo |
| `bg/surface` | `#16211E` | Tarjetas |
| `bg/surface-2` | `#1F2D29` | Filas y bloques secundarios |
| `border/subtle` | `#2C3D38` | Divisores |
| `border/strong` | `#5A6E67` | Bordes de controles (≥ 3:1) |
| `text/primary` | `#E8F1EE` | Texto principal |
| `text/secondary` | `#9FB3AC` | Texto de apoyo |
| `brand/primary` | `#3DDC97` | Acción principal, foco, activo |
| `brand/on-primary` | `#0E1513` | Texto sobre menta |
| `brand/primary-subtle` | `#17352A` | Fondo de activo |
| `brand/accent` | `#FFB547` | Logros, CTA de práctica |
| `brand/on-accent` | `#0E1513` | Texto sobre ámbar |
| `brand/accent-subtle` | `#3A2E17` | Consejos y notas |
| `status/success` | `#4ADE80` | Acierto |
| `status/warning` | `#FFB547` | Aviso |
| `status/danger` | `#FF7B7B` | Error |
| `status/info` | `#6CB6FF` | Información |

| Combinación | Ratio | Resultado |
|---|---|---|
| `text/primary` sobre `bg/canvas` | 16.07:1 | AAA |
| `text/primary` sobre `bg/surface-2` | 12.45:1 | AAA |
| `text/secondary` sobre `bg/surface` | 7.49:1 | AAA |
| `text/secondary` sobre `bg/surface-2` | 6.49:1 | AA |
| `brand/primary` sobre `bg/surface` | 9.35:1 | AAA |
| `brand/on-primary` sobre `brand/primary` | 10.47:1 | AAA |
| `brand/primary` sobre `brand/primary-subtle` | 7.52:1 | AAA |
| `brand/accent` sobre `bg/surface` | 9.41:1 | AAA |
| `status/success` sobre `bg/surface` | 9.49:1 | AAA |
| `status/danger` sobre `bg/surface` | 6.59:1 | AA |
| `status/info` sobre `bg/surface` | 7.69:1 | AAA |
| `border/strong` sobre `bg/surface` | 3.04:1 | AA (≥ 3:1) |

### Paleta alternativa · **Aurora Índigo** (tema claro)

Índigo profundo para la acción y el foco, coral cálido para logros y práctica activa, neutros con un leve tinte azul que descansan la vista en sesiones largas. Transmite **concentración y calidez** a la vez, y el índigo es el color que más contraste ofrece sobre blanco sin volverse agresivo.

| Token | HEX | Rol |
|---|---|---|
| `bg/canvas` | `#F6F7FB` | Fondo de la aplicación |
| `bg/surface` | `#FFFFFF` | Tarjetas, paneles, formularios |
| `bg/surface-2` | `#F0F2F8` | Filas, bloques secundarios, chips neutros |
| `border/subtle` | `#DDE0EE` | Bordes decorativos y divisores |
| `border/strong` | `#8A90AD` | Bordes de campos y controles (≥ 3:1) |
| `text/primary` | `#131735` | Texto principal |
| `text/secondary` | `#4A5072` | Texto de apoyo, metadatos |
| `brand/primary` | `#4338CA` | Botón primario, enlaces, foco, elemento activo, barras de progreso |
| `brand/on-primary` | `#FFFFFF` | Texto e iconos sobre primario |
| `brand/primary-subtle` | `#EEF0FF` | Fondo de elemento activo o seleccionado |
| `brand/accent` | `#FF7A59` | CTA de práctica, celebración, semana actual (solo como fondo) |
| `brand/on-accent` | `#131735` | Texto sobre acento |
| `brand/accent-subtle` | `#FFF0EB` | Consejos, notas del error L1, temporizador |
| `status/success` | `#15803D` | Acierto, completado |
| `status/warning` | `#B45309` | Calificación "Difícil", avisos |
| `status/danger` | `#B91C1C` | Error, palabra fallada, "Otra vez" |
| `status/info` | `#0369A1` | Información neutra |

**Contraste (WCAG 2.2)**

| Combinación | Ratio | Resultado |
|---|---|---|
| `text/primary` sobre `bg/surface` | 17.48:1 | AAA |
| `text/primary` sobre `bg/canvas` | 16.32:1 | AAA |
| `text/secondary` sobre `bg/surface` | 7.83:1 | AAA |
| `text/secondary` sobre `bg/surface-2` | 7.00:1 | AAA |
| `brand/primary` sobre `bg/surface` | 7.90:1 | AAA |
| `brand/on-primary` sobre `brand/primary` | 7.90:1 | AAA |
| `brand/primary` sobre `brand/primary-subtle` | 6.98:1 | AA |
| `brand/on-accent` sobre `brand/accent` | 6.81:1 | AA |
| `text/primary` sobre `brand/accent-subtle` | 15.74:1 | AAA |
| `status/success` sobre `bg/surface` | 5.02:1 | AA |
| `status/warning` sobre `bg/surface` | 5.02:1 | AA |
| `status/danger` sobre `bg/surface` | 6.47:1 | AA |
| `status/info` sobre `bg/surface` | 5.93:1 | AA |
| `border/strong` sobre `bg/surface` (componente UI) | 3.15:1 | AA (≥ 3:1) |

> ⚠️ Blanco sobre coral da solo 2.57:1: **nunca** poner texto blanco sobre `brand/accent`. Usar siempre `brand/on-accent`. En Bosque Nocturno pasa lo mismo con menta y ámbar: el texto sobre ellos es siempre `brand/on-primary` / `brand/on-accent` (oscuro).

> Los ratios se calcularon con la fórmula de luminancia relativa de WCAG 2.x. En Figma, cada paleta es una colección de variables (`Color · Bosque Nocturno (principal)` y `Color · Aurora Índigo (alternativa)`) con los mismos nombres de token.

## 4. Tipografía

![Tipografía](assets/figma/ds-tipografia.png)

| Estilo | Fuente | Peso | Tamaño / interlineado | Uso |
|---|---|---|---|---|
| Display | Plus Jakarta Sans | ExtraBold | 40 / 48 | Portada, login, palabras de pares mínimos |
| H1 | Plus Jakarta Sans | Bold | 32 / 40 | Título de pantalla |
| H2 | Plus Jakarta Sans | Bold | 24 / 32 | Título de tarjeta principal |
| H3 | Plus Jakarta Sans | SemiBold | 18 / 26 | Título de tarjeta secundaria |
| Card EN | Plus Jakarta Sans | SemiBold | 36 / 44 | Frase en inglés del repaso |
| Body / Body strong | Plus Jakarta Sans | Regular / SemiBold | 16 / 24 | Texto general, botones |
| Small / Small strong | Plus Jakarta Sans | Regular / SemiBold | 14 / 20 | Metadatos, navegación |
| Caption | Plus Jakarta Sans | Medium | 12 / 16 | Etiquetas, ejes |
| Mono | JetBrains Mono | Regular | 14 / 20 | Tiempos, atajos, IPA técnica, código |

**Por qué Plus Jakarta Sans:** geométrica y amable, excelente legibilidad en pantalla, buena diferenciación de `I`, `l` y `1` (importante para leer inglés), soporte completo de tildes y de los símbolos IPA más usados. Licencia OFL (Google Fonts).

## 5. Espaciado, radios y elevación

| Token | Valor | Uso |
|---|---|---|
| `space/4` … `space/48` | 4, 8, 12, 16, 24, 32, 48 | Rejilla de 4 px; 24 entre tarjetas, 32-40 de margen de página |
| `radius/sm` | 8 | Chips de palabras, teclas |
| `radius/md` | 12 | Botones, campos, bloques |
| `radius/lg` | 20 | Tableros |
| Tarjetas | 16 | Contenedores principales |
| `radius/full` | 999 | Tags, avatar, botón de grabar |
| `Elevation/1` | `0 4 16 rgba(19,23,53,0.08)` | Tarjeta de login y de repaso |

**Layout de escritorio:** barra lateral de 256 px + contenido con padding 32 × 40; columna lateral de 340-440 px cuando aplica. Ancho mínimo soportado: 1280 px.

## 6. Componentes

| Componente | Variantes / propiedades | Reglas de uso |
|---|---|---|
| **Button** | `Variante`: Primario, Secundario, Fantasma, Acento · `Label` | 1 primario por vista. Altura 48. Foco: anillo 2 px `brand/primary` con separación de 2 px. |
| **Tag** | `Tono`: Primario, Acento, Neutro, Éxito, Peligro · `Label` | Estados y categorías (id de error L1, nivel). Siempre con texto, nunca solo color. |
| **NavItem** | `Estado`: Normal, Activo · `Label` · `Icon` (instancia) | Activo = fondo `brand/primary-subtle` + texto e icono `brand/primary` + `aria-current="page"`. |
| **Sidebar** | — | Marca, 9 destinos, tarjeta de usuario. |
| **StatCard** | `Etiqueta`, `Valor`, `Detalle`, `Icon` | Métricas del panel. El valor siempre con unidad. |
| **Input** | `Etiqueta`, `Valor`, `Icon` | Etiqueta visible siempre; error debajo del campo con `status/danger` + icono. |
| **ProgressBar** | Ancho de `Fill` = porcentaje | Acompañar siempre con el número en texto. |
| **RatingButton** | `Calificación`: Otra vez, Difícil, Bien, Fácil · `Intervalo` | Atajos 1-4; borde de 2 px con color de estado. |
| **Iconos** | Lucide (licencia ISC), trazo 2 px, 20-24 px | En código usar `lucide-react` con los mismos nombres. |

## 7. Implementación en código

### Tokens como variables CSS (`frontend/src/styles/tokens.css`)

```css
[data-theme="aurora"] {
  --bg-canvas: #F6F7FB;
  --bg-surface: #FFFFFF;
  --bg-surface-2: #F0F2F8;
  --border-subtle: #DDE0EE;
  --border-strong: #8A90AD;
  --text-primary: #131735;
  --text-secondary: #4A5072;
  --brand-primary: #4338CA;
  --brand-on-primary: #FFFFFF;
  --brand-primary-subtle: #EEF0FF;
  --brand-accent: #FF7A59;
  --brand-on-accent: #131735;
  --brand-accent-subtle: #FFF0EB;
  --status-success: #15803D;
  --status-warning: #B45309;
  --status-danger: #B91C1C;
  --status-info: #0369A1;
}

:root,
[data-theme="bosque"] {
  --bg-canvas: #0E1513;
  --bg-surface: #16211E;
  --bg-surface-2: #1F2D29;
  --border-subtle: #2C3D38;
  --border-strong: #5A6E67;
  --text-primary: #E8F1EE;
  --text-secondary: #9FB3AC;
  --brand-primary: #3DDC97;
  --brand-on-primary: #0E1513;
  --brand-primary-subtle: #17352A;
  --brand-accent: #FFB547;
  --brand-on-accent: #0E1513;
  --brand-accent-subtle: #3A2E17;
  --status-success: #4ADE80;
  --status-warning: #FFB547;
  --status-danger: #FF7B7B;
  --status-info: #6CB6FF;
}
```

### Tailwind (`tailwind.config.ts`, extracto)

```ts
export default {
  theme: {
    extend: {
      colors: {
        canvas: "var(--bg-canvas)",
        surface: { DEFAULT: "var(--bg-surface)", 2: "var(--bg-surface-2)" },
        border: { subtle: "var(--border-subtle)", strong: "var(--border-strong)" },
        fg: { DEFAULT: "var(--text-primary)", muted: "var(--text-secondary)" },
        primary: { DEFAULT: "var(--brand-primary)", on: "var(--brand-on-primary)", subtle: "var(--brand-primary-subtle)" },
        accent: { DEFAULT: "var(--brand-accent)", on: "var(--brand-on-accent)", subtle: "var(--brand-accent-subtle)" },
        success: "var(--status-success)",
        warning: "var(--status-warning)",
        danger: "var(--status-danger)",
        info: "var(--status-info)",
      },
      fontFamily: {
        sans: ['"Plus Jakarta Sans"', "system-ui", "sans-serif"],
        mono: ['"JetBrains Mono"', "ui-monospace", "monospace"],
      },
      borderRadius: { sm: "8px", md: "12px", card: "16px", lg: "20px" },
      boxShadow: { e1: "0 4px 16px rgba(19, 23, 53, 0.08)" },
    },
  },
};
```

Las fuentes se sirven **localmente** (paquetes `@fontsource/plus-jakarta-sans` y `@fontsource/jetbrains-mono`) para respetar el funcionamiento sin internet.

## 8. Accesibilidad (checklist de diseño)

- [ ] Contraste AA en todo texto (≥ 4.5:1) y en bordes de controles e iconos informativos (≥ 3:1).
- [ ] Foco visible en todos los elementos interactivos; orden de tabulación lógico.
- [ ] Toda la app usable solo con teclado; atajos visibles en pantalla.
- [ ] Estado nunca transmitido solo por color (palabra fallada: color + borde; aciertos: ✓ + texto).
- [ ] Objetivos táctiles/clic ≥ 24 × 24 px (botones de 48 px de alto).
- [ ] Resultados dinámicos (dictado, correcciones, temporizador) anunciados con `aria-live="polite"`.
- [ ] Respeto a `prefers-reduced-motion`.
- [ ] Textos de interfaz en español claro; IPA y ejemplos en inglés marcados con `lang="en"`.

## 9. Mantenimiento

- Cambios de diseño: primero en Figma (página 01 o 02), luego issue `area:frontend` con el enlace al frame y la actualización de este documento y de `tokens.css` en el mismo PR.
- Un componente nuevo se crea en Figma como componente con propiedades y en `src/components/ui/` con historia de uso; se documenta en la tabla de la sección 6.
- Las capturas de `docs/assets/figma/` se regeneran al cerrar cada versión.
- En Figma, las pantallas están enlazadas a la colección `Color · Bosque Nocturno (principal)`; para ver el tema claro basta con copiar los valores de la colección alternativa.
