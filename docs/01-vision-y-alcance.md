# 01 · Visión y alcance del producto

> **Estado:** vigente · **Versión del documento:** 1.0 · **Fecha:** 2026-12-06
> **Dueño del producto:** herrera (`@junior-0731`) · **Implementación:** agentes de IA supervisados (ver [05 · Metodología agéntica](05-metodologia-agentica.md))

## 1. Declaración de visión

**Learning English Zone** es una aplicación web de escritorio, multiusuario y 100 % local, que guía a hispanohablantes (con foco en Colombia y LatAm) desde un nivel **A1-A2** hasta un inglés **funcional B2 para trabajar como desarrollador en equipos remotos**, con **30 a 45 minutos de práctica diaria** organizada según lo que dice la evidencia sobre la adquisición de un segundo idioma:

- **Repetición espaciada** de frases (algoritmo FSRS), con tope de tiempo diario.
- **Input comprensible**: contenido en la franja de 95-98 % de palabras conocidas.
- **Escucha intensiva y dictado**, porque la escucha es la habilidad más débil en Colombia.
- **Shadowing, lectura en voz alta y pronunciación** con pares mínimos.
- **Corrección de los errores típicos del hispanohablante** usando un catálogo propio (53 ítems).
- **Roleplay** con un tutor de IA local para entrevistas, dailies y code reviews.

La aplicación complementa la inmersión real del usuario (por ejemplo, ver *The Big Bang Theory* completa en inglés) convirtiendo lo que no entendió en material de práctica.

## 2. Problema que resuelve

| Problema | Evidencia | Cómo lo aborda la app |
|---|---|---|
| Colombia está por debajo del promedio global de inglés | EF EPI 2025: puesto 76, 480 puntos (promedio global 488) | Plan diario medible en horas reales, no en "días de curso" |
| La escucha es la habilidad más baja | EF EPI 2025 Colombia: escucha 457, lectura 509 | La escucha va primero en la sesión diaria (M4) |
| Los métodos populares prometen resultados irreales | "B2 en 90 días", "método de 7 días" | La app mide horas hacia 250 h (base) y 600-750 h (profesional) |
| Los errores por interferencia del español se fosilizan | Catálogo `errores_l1_es.json` (53 ítems) | Corrector L1 etiqueta cada error con su id y lo manda al repaso |
| El estudio sin sistema se abandona | Rachas y hábito | Racha que avisa **antes** de fallar dos días seguidos |

## 3. Usuarios objetivo (personas)

### Persona principal · "Dev en transición" (el dueño del producto)
- 20-35 años, Colombia, estudia o trabaja en desarrollo de software.
- Nivel actual A1-A2. Meta a 12 meses: entender contenido, conversar, certificarse y pasar entrevistas en inglés.
- Tiene 30-45 minutos al día y un PC potente (32 GB RAM, GPU RTX 4070) que puede correr modelos locales.
- Ve series en inglés (The Big Bang Theory) y quiere que ese tiempo cuente.

### Persona secundaria · "Estudiante autodidacta hispano"
- Cualquier hispanohablante que clone el repositorio y lo use en su PC.
- Usa la app como cuenta independiente (multiusuario con login).

### Fuera de foco
- Niños, hablantes de otras L1, uso móvil, preparación específica de exámenes oficiales (IELTS/TOEFL) más allá de recordar hacer el EF SET.

## 4. Objetivos y métricas de éxito

| Objetivo | Métrica | Meta |
|---|---|---|
| Hábito diario | Días con sesión completada / días del mes | ≥ 80 % |
| Avance real | Horas acumuladas de práctica | 250 h en ~12 meses (≈ 4,4 h/semana) |
| Vocabulario | Familias de palabras en repaso maduro | 3.000 al cierre de la fase 1 de aprendizaje |
| Escucha | % de palabras acertadas en dictado | +20 puntos en 3 meses |
| Errores L1 | Errores del catálogo que no se repiten en 14 días | ≥ 1 nuevo "error superado" por semana |
| Calidad del corrector | Frases de prueba detectadas con la categoría correcta | ≥ 16 de 20 (puerta de la fase 3) |
| Portafolio | README bilingüe + video demo + release v1.0.0 | Publicado al cierre de la fase 4 |

## 5. Alcance

### Dentro del alcance (v1.0.0)
Los módulos del producto y su orden de construcción vienen del issue tracker del repositorio:

| Código | Módulo | Fase / versión | Issue |
|---|---|---|---|
| M0 | Cuentas y perfil | Fase 1 · v0.2.0 | #9 |
| M2 | Repaso espaciado (FSRS) | Fase 1 · v0.2.0 | #10, #11, #12 |
| SD | Sesión diaria guiada | Fase 1 · v0.2.0 | #13 |
| M9 | Progreso (horas, racha, vocabulario) | Fase 1 · v0.2.0 | #14 |
| M4 | Escucha intensiva y dictado | Fase 2 · v0.3.0 | #15, #16 |
| M5 | Pronunciación con pares mínimos | Fase 2 · v0.3.0 | #17 |
| LV | Lectura en voz alta y shadowing | Fase 2 · v0.3.0 | #18 |
| M6 | Corrector de errores L1 | Fase 3 · v0.4.0 | #19 |
| M8 | Gramática a demanda | Fase 3 · v0.4.0 | #20 |
| M3 | Biblioteca y cobertura léxica | Fase 3 · v0.4.0 | #21 |
| M7 | Roleplay con el LLM | Fase 4 · v1.0.0 | #22 |
| M1 | Diagnóstico de nivel | Fase 4 · v1.0.0 | #23 |

### Fuera del alcance (decisión explícita)
- Aplicación móvil o diseño responsive para teléfono (solo PC, viewport mínimo 1280 px).
- Despliegue en la nube o servicios de IA de terceros: todo corre en local (Docker Compose).
- Descarga o distribución de contenido con derechos de autor: el usuario carga **sus propios** subtítulos o textos.
- "Mapeo directo sin traducir", promesas de 7/90 días, juegos y canciones como núcleo del método.

## 6. Restricciones y supuestos

- **Stack decidido** (ver [ADR-0001](adr/0001-stack-local.md)): React + TypeScript + Vite + Tailwind en el frontend; FastAPI + SQLAlchemy 2 + Alembic + PostgreSQL 16 en el backend; Ollama (LLM 7-8B cuantizado), faster-whisper y Piper para IA local; Docker Compose para todo.
- **Audio con acento americano** (voz Piper `en_US-lessac-medium`).
- **Idioma de la interfaz:** español. El contenido de práctica está en inglés.
- **Privacidad:** las grabaciones, transcripciones y textos del usuario nunca salen del equipo.
- **Hardware de referencia:** 32 GB RAM, NVIDIA RTX 4070 Laptop. La app debe funcionar (más lenta) sin GPU.

## 7. Requisitos no funcionales (RNF)

| ID | Categoría | Requisito | Verificación |
|---|---|---|---|
| RNF-01 | Rendimiento | Transcripción de 10 s de audio en < 2 s con GPU | Prueba de rendimiento del issue #15 |
| RNF-02 | Rendimiento | Respuesta del LLM a una frase corta en < 3 s | Script de tokens/s del issue #6 |
| RNF-03 | Rendimiento | Navegación entre pantallas < 300 ms; API p95 < 200 ms sin IA | Medición local |
| RNF-04 | Seguridad | Contraseñas con argon2id (o bcrypt); JWT con expiración; aislamiento total por usuario | Pruebas de autorización |
| RNF-05 | Privacidad | Ningún dato del usuario sale de la máquina; sin telemetría | Revisión de dependencias y red |
| RNF-06 | Accesibilidad | WCAG 2.2 AA: contraste, foco visible, navegación completa por teclado, atajos documentados | Auditoría con axe + revisión manual |
| RNF-07 | Portabilidad | `docker compose up` levanta todo en una máquina limpia | Puerta de la fase 0 |
| RNF-08 | Mantenibilidad | CI en verde (lint + pruebas + build) para fusionar; cobertura ≥ 80 % en dominio | GitHub Actions |
| RNF-09 | Fiabilidad | Una sesión pausada se retoma sin perder tiempo registrado | Pruebas e2e |
| RNF-10 | Observabilidad | Logs estructurados en JSON; `GET /health` reporta DB e IA | Prueba de `/health` |

## 8. Arquitectura de alto nivel

```mermaid
flowchart LR
  subgraph PC["PC del usuario (Docker Compose)"]
    WEB["web · React + Vite<br/>:5173"] -->|REST + JWT| API["api · FastAPI<br/>:8000"]
    API --> DB[("db · PostgreSQL 16")]
    API --> OLL["ollama · LLM 7-8B q4<br/>(GPU)"]
    API --> WSP["faster-whisper<br/>(voz → texto)"]
    API --> PIP["Piper TTS<br/>(texto → voz, en_US)"]
    API --> FS[("data/<br/>audio · recordings · user-content")]
  end
  U(("Estudiante")) --> WEB
```

## 9. Glosario

| Término | Definición |
|---|---|
| **FSRS** | *Free Spaced Repetition Scheduler*: algoritmo moderno de repetición espaciada que calcula la próxima fecha de repaso según la dificultad y estabilidad de cada tarjeta. |
| **Tarjeta** | Unidad de repaso: frase en inglés + significado en español + audio. |
| **Cobertura léxica** | % de palabras de un texto que el usuario ya conoce. 95 % = comprensión mínima; 98 % = lectura cómoda. |
| **Input comprensible** | Contenido que se entiende casi todo, con un pequeño margen de novedad. |
| **Shadowing** | Repetir en voz alta, casi en simultáneo, lo que dice un audio nativo. |
| **Par mínimo** | Dos palabras que solo cambian en un sonido (ship / sheep). |
| **Error L1** | Error causado por la interferencia de la lengua materna (español). Cada uno tiene un id en el catálogo (p. ej. T03, P01). |
| **Minar frases** | Extraer frases de un contenido (subtítulos) para convertirlas en tarjetas. |
| **Sesión diaria (SD)** | Secuencia guiada de bloques (repaso, escucha, pronunciación, roleplay) con temporizador. |
| **Racha** | Días consecutivos con sesión completada. |
| **Puerta de fase** | Condición verificable que debe cumplirse para cerrar una versión (milestone). |
