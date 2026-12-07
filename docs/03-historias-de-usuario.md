# 03 · Historias de usuario

> **Estado:** vigente · **Versión:** 1.0 · **Fecha:** 2026-12-06
> Las historias siguen el formato **Connextra** ("Como… quiero… para…"), cumplen **INVEST** y llevan criterios de aceptación en **Gherkin** (Dado / Cuando / Entonces) para que un agente pueda convertirlos directamente en pruebas automáticas.

## 1. Convenciones

| Campo | Significado |
|---|---|
| **ID** | `HU-<épica>-<nn>`. Épicas: `F` (fundación técnica), `M0`…`M9`, `SD`, `LV`. |
| **Puntos** | Fibonacci (1, 2, 3, 5, 8, 13). 1 punto ≈ media sesión de trabajo de un agente con revisión humana. Nada > 8 entra a un sprint: se parte. |
| **Prioridad** | MoSCoW: **M**ust, **S**hould, **C**ould, **W**on't (esta versión). |
| **Issue** | Épica o tarea en GitHub. Cada historia se convierte en un issue hijo enlazado a su épica cuando entra a "Refinado". |
| **CU** | Caso de uso relacionado ([02](02-casos-de-uso.md)). |
| **Pantalla** | Frame en Figma ([06](06-sistema-de-diseno.md)). |

### Definición de Listo (DoR) de una historia
Una historia puede pasar a "En progreso" solo si:
- [ ] Tiene "Como / quiero / para" con un beneficio real para el estudiante.
- [ ] Tiene al menos 2 escenarios Gherkin (camino feliz + un borde o error).
- [ ] Está estimada (≤ 8 puntos) y tiene prioridad.
- [ ] Sus dependencias están en "Hecho" o explícitamente simuladas.
- [ ] Si tiene interfaz, enlaza al frame de Figma o indica "sin diseño, usar sistema de diseño".
- [ ] Si toca IA, indica el criterio de evaluación (dataset y umbral).

La **Definición de Hecho (DoD)** está en [04 · Metodología ágil](04-metodologia-agil.md#6-definición-de-hecho-dod) y en [`AGENTS.md`](../AGENTS.md).

## 2. Mapa de historias (story map)

```
Actividad →  Entrar        | Planear        | Practicar hoy                                   | Medir         | Ampliar
             --------------+----------------+-------------------------------------------------+---------------+-------------------
v0.2.0 MVP   HU-M0-01..03  | HU-M0-04       | HU-SD-01..04 · HU-M2-01..05                     | HU-M9-01..04  |
v0.3.0                     |                | HU-M4-01..03 · HU-M5-01..02 · HU-LV-01          |               |
v0.4.0                     |                | HU-M6-01..03 · HU-M8-01                         |               | HU-M3-01..03
v1.0.0       HU-M0-05      | HU-M1-01..02   | HU-M7-01..03                                    |               |
```

## 3. Resumen del backlog

| Épica | Historias | Puntos | Versión | Issues (épica · historias) |
|---|---|---|---|---|
| F · Fundación técnica | 5 | 18 | v0.1.0 | #1, #2-#6 (sin épica) |
| M0 · Cuentas y perfil | 5 | 15 | v0.2.0 / v1.0.0 | #9 · #29-#33 |
| M2 · Repaso FSRS | 5 | 26 | v0.2.0 | #10 · #11, #12, #34-#36 |
| SD · Sesión diaria | 4 | 16 | v0.2.0 | #13 · #37-#40 |
| M9 · Progreso | 4 | 13 | v0.2.0 | #14 · #41-#44 |
| M4 · Escucha y dictado | 3 | 16 | v0.3.0 | #16 · #15, #45, #46 |
| M5 · Pronunciación | 2 | 10 | v0.3.0 | #17 · #47, #48 |
| LV · Lectura en voz alta | 1 | 5 | v0.3.0 | #18 · #49 |
| M6 · Corrector L1 | 3 | 18 | v0.4.0 | #19 · #50-#52 (+ #8 catálogo L1) |
| M8 · Gramática a demanda | 1 | 5 | v0.4.0 | #20 · #53 |
| M3 · Biblioteca y cobertura | 3 | 15 | v0.4.0 | #21 · #54-#56 |
| M7 · Roleplay | 3 | 18 | v1.0.0 | #22 · #57-#59 |
| M1 · Diagnóstico | 2 | 8 | v1.0.0 | #23 · #60, #61 |
| **Total** | **41** | **183** | | |

---

## 4. Épica F · Fundación técnica (habilitadores)

> Historias técnicas: el "usuario" es el desarrollador o el administrador local. Se mantienen en formato historia para que el valor quede explícito.

### HU-F-01 · Levantar todo con un comando
**Como** administrador local **quiero** levantar base de datos, API y frontend con `docker compose up` **para** empezar a usar la app sin configurar nada a mano.
- **Puntos:** 5 · **Prioridad:** M · **Issue:** #2 · **CU:** CU-19

```gherkin
Escenario: Arranque desde cero
  Dado una máquina con Docker y el repo recién clonado
  Y un archivo .env copiado de .env.example
  Cuando ejecuto "docker compose up"
  Entonces los servicios db, api y web quedan "healthy" en menos de 3 minutos
  Y la base de datos persiste en un volumen con nombre

Escenario: Secreto ausente
  Dado un .env sin JWT_SECRET
  Cuando ejecuto "docker compose up"
  Entonces la api no arranca y el log dice "Falta JWT_SECRET"
```

### HU-F-02 · Salud del sistema
**Como** administrador **quiero** un endpoint de salud **para** saber si la base de datos y la IA están disponibles.
- **Puntos:** 2 · **Prioridad:** M · **Issue:** #3

```gherkin
Escenario: Todo disponible
  Cuando hago GET /health
  Entonces recibo 200 con {"db": "ok", "ollama": "ok"}

Escenario: IA caída
  Dado que Ollama no responde
  Cuando hago GET /health
  Entonces recibo 200 con {"db": "ok", "ollama": "down"} y la app sigue usable sin IA
```

### HU-F-03 · Frontend conectado
**Como** estudiante **quiero** que la interfaz me diga si la API está conectada **para** entender por qué algo no carga.
- **Puntos:** 3 · **Prioridad:** M · **Issue:** #4

```gherkin
Escenario: API disponible
  Dado que la API responde en VITE_API_URL
  Cuando abro la app
  Entonces veo el indicador "API conectada"

Escenario: API caída
  Dado que la API no responde
  Cuando abro la app
  Entonces veo un aviso no bloqueante "No hay conexión con el servidor local" con botón "Reintentar"
```

### HU-F-04 · Integración continua
**Como** revisor **quiero** que cada PR ejecute lint, pruebas y build **para** no fusionar código roto.
- **Puntos:** 3 · **Prioridad:** M · **Issue:** #5

```gherkin
Escenario: PR con prueba fallando
  Dado un PR hacia develop con una prueba en rojo
  Cuando corre GitHub Actions
  Entonces el check queda en rojo y la protección de rama impide fusionar
```

### HU-F-05 · IA local con GPU
**Como** administrador **quiero** que Ollama use la GPU NVIDIA **para** que las respuestas del tutor tarden menos de 3 s.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #6

```gherkin
Escenario: GPU visible
  Dado Docker Desktop con WSL2 y drivers NVIDIA
  Cuando ejecuto nvidia-smi dentro del contenedor ollama
  Entonces veo la RTX 4070
  Y el script de benchmark reporta respuesta a una frase corta en < 3 s
```

---

## 5. Épica M0 · Cuentas y perfil

### HU-M0-01 · Crear cuenta
**Como** visitante **quiero** registrarme con correo y contraseña **para** guardar mi progreso en mi propia cuenta.
- **Puntos:** 3 · **Prioridad:** M · **Issue:** #29 (épica #9) · **CU:** CU-01 · **Pantalla:** 01 · Login

```gherkin
Escenario: Registro válido
  Dado que estoy en la pantalla de registro
  Cuando ingreso nombre "herrera", un correo nuevo y una contraseña de 12 caracteres
  Entonces se crea mi cuenta con la contraseña hasheada con argon2id
  Y quedo con sesión iniciada y veo el asistente de perfil

Escenario: Correo repetido
  Dado que ya existe una cuenta con mi correo
  Cuando intento registrarme con ese correo
  Entonces veo "No pudimos crear la cuenta con esos datos" sin revelar que el correo existe

Escenario: Contraseña corta
  Cuando ingreso una contraseña de 6 caracteres
  Entonces veo junto al campo "Mínimo 10 caracteres" y no se envía el formulario
```

### HU-M0-02 · Iniciar sesión
**Como** estudiante **quiero** iniciar sesión **para** seguir con mi racha y mis tarjetas.
- **Puntos:** 3 · **Prioridad:** M · **Issue:** #30 (épica #9) · **CU:** CU-02 · **Pantalla:** 01 · Login

```gherkin
Escenario: Credenciales correctas
  Cuando ingreso correo y contraseña válidos
  Entonces recibo un JWT con expiración y voy al Inicio

Escenario: Fuerza bruta
  Dado 5 intentos fallidos en 15 minutos
  Cuando intento de nuevo
  Entonces debo esperar antes de poder reintentar y veo cuánto falta
```

### HU-M0-03 · Aislamiento de datos
**Como** estudiante **quiero** que nadie más vea mis datos **para** usar la app con confianza aunque otra persona use el mismo PC.
- **Puntos:** 3 · **Prioridad:** M · **Issue:** #31 (épica #9) · **Reglas:** RN-09

```gherkin
Escenario: Acceso a recurso ajeno
  Dado dos usuarios A y B con tarjetas propias
  Cuando A pide GET /api/v1/cards/{id de una tarjeta de B}
  Entonces recibe 404 (no 403, para no revelar existencia)

Escenario: Listados filtrados
  Cuando A lista sus tarjetas, sesiones o grabaciones
  Entonces ningún elemento pertenece a B
```

### HU-M0-04 · Configurar mi plan diario
**Como** estudiante **quiero** indicar mi nivel, objetivo, minutos diarios y la serie que veo **para** que la sesión se adapte a mí.
- **Puntos:** 3 · **Prioridad:** M · **Issue:** #32 (épica #9) · **CU:** CU-03 · **Pantalla:** 02 · Inicio ("Ajustar plan")

```gherkin
Escenario: Plan por defecto
  Dado que es mi primer inicio
  Cuando acepto los valores sugeridos
  Entonces mi plan queda en 35 min/día con bloques 12/10/6/7 y tope FSRS de 20 min

Escenario: Cambiar minutos
  Cuando cambio mis minutos diarios a 45
  Entonces la distribución de bloques se recalcula proporcionalmente
  Y el tope FSRS nunca supera el 50 % del tiempo diario
```

### HU-M0-05 · Exportar y eliminar mis datos
**Como** estudiante **quiero** exportar o borrar todos mis datos **para** tener control total sobre ellos.
- **Puntos:** 3 · **Prioridad:** C · **Issue:** #33 (épica #9) · **CU:** CU-18 · **Versión:** v1.0.0

```gherkin
Escenario: Exportar
  Cuando pido "Exportar mis datos"
  Entonces descargo un ZIP con perfil, tarjetas, repasos, sesiones en JSON y mis grabaciones

Escenario: Eliminar con confirmación
  Cuando pido eliminar mi cuenta y escribo mi correo para confirmar
  Entonces se borran mis registros y mis archivos en data/
  Y no puedo volver a iniciar sesión con esa cuenta
```

---

## 6. Épica M2 · Repaso espaciado (FSRS)

### HU-M2-01 · Repasar una tarjeta
**Como** estudiante **quiero** ver una frase en inglés con su audio, recordar su significado y calificarme **para** fijar vocabulario en contexto.
- **Puntos:** 8 · **Prioridad:** M · **Issue:** #34 (épica #10) · **CU:** CU-06 · **Pantalla:** 04 · Repaso FSRS

```gherkin
Escenario: Ciclo completo de una tarjeta
  Dado una tarjeta vencida "I've been working here for two years."
  Cuando la abro
  Entonces se reproduce su audio con voz americana
  Cuando pulso Enter
  Entonces veo "Llevo dos años trabajando aquí."
  Cuando pulso la tecla 3 (Bien)
  Entonces la tarjeta se reprograma según FSRS y aparece la siguiente

Escenario: Intervalos visibles
  Cuando veo los botones de calificación
  Entonces cada uno muestra su próximo intervalo (p. ej. "< 1 min", "6 min", "2 días", "5 días")
```

### HU-M2-02 · Tope diario de minutos
**Como** estudiante **quiero** que el repaso no pase de mi tope diario **para** no abandonar por saturación.
- **Puntos:** 5 · **Prioridad:** M · **Issue:** #35 (épica #10) · **Reglas:** RN-01

```gherkin
Escenario: Ajuste automático de nuevas
  Dado un tope de 20 minutos y 28 repasos vencidos que toman ~16 minutos
  Cuando se arma la cola del día
  Entonces se incluyen como máximo las tarjetas nuevas que caben en 4 minutos
  Y veo "8 de 10 (ajustado al tope de 20 min)"

Escenario: Vencidas superan el tope
  Dado que solo las vencidas ya superan el tope
  Cuando se arma la cola
  Entonces no hay tarjetas nuevas hoy y se me avisa sin ocultar vencidas
```

### HU-M2-03 · Mazo inicial de 1000 frases
**Como** estudiante A1-A2 **quiero** empezar con un mazo de frases de las 1000 palabras más frecuentes **para** no tener que crear tarjetas desde cero.
- **Puntos:** 5 · **Prioridad:** M · **Issue:** #11 (épica #10)

```gherkin
Escenario: Semilla cargada
  Cuando se ejecuta la semilla del mazo inicial
  Entonces existen 1000 tarjetas con frase, traducción al español y audio
  Y el README de data/ documenta la fuente de frecuencias y su licencia
```

### HU-M2-04 · Audio de tarjetas con Piper
**Como** estudiante **quiero** escuchar cada tarjeta con acento americano **para** entrenar el oído desde el primer día.
- **Puntos:** 5 · **Prioridad:** M · **Issue:** #12 (épica #10) · **Reglas:** RN-10

```gherkin
Escenario: Generación y caché
  Dado una tarjeta sin audio
  Cuando se solicita su audio
  Entonces Piper genera el archivo con la voz en_US-lessac-medium y lo guarda en data/audio/
  Y la segunda solicitud se sirve desde caché sin regenerar

Escenario: Piper no disponible
  Cuando Piper falla
  Entonces la tarjeta se muestra sin audio, con aviso, y la generación queda en cola
```

### HU-M2-05 · Atajos de teclado en el repaso
**Como** estudiante **quiero** repasar solo con el teclado **para** ir más rápido y sin ratón.
- **Puntos:** 3 · **Prioridad:** S · **Issue:** #36 (épica #10) · **Pantalla:** 04 · Repaso FSRS

```gherkin
Escenario: Atajos
  Cuando estoy en una tarjeta
  Entonces Espacio reproduce el audio, Enter muestra el significado, 1-4 califican y R graba
  Y el foco es visible y la tarjeta es navegable con lector de pantalla
```

---

## 7. Épica SD · Sesión diaria guiada

### HU-SD-01 · Empezar la sesión de hoy
**Como** estudiante **quiero** un botón que arme mi sesión del día **para** no perder tiempo decidiendo qué estudiar.
- **Puntos:** 5 · **Prioridad:** M · **Issue:** #37 (épica #13) · **CU:** CU-05 · **Pantallas:** 02 · Inicio, 03 · Sesión diaria

```gherkin
Escenario: Sesión armada
  Dado mi plan de 35 minutos
  Cuando pulso "Empezar sesión de hoy"
  Entonces veo 4 bloques con duración y un "¿Por qué este bloque?" para cada uno
  Y el bloque 1 empieza con su temporizador
```

### HU-SD-02 · Pausar y retomar
**Como** estudiante **quiero** pausar la sesión y retomarla luego **para** adaptarme a interrupciones sin perder tiempo registrado.
- **Puntos:** 5 · **Prioridad:** M · **Issue:** #38 (épica #13) · **Reglas:** RN-14

```gherkin
Escenario: Retomar tras cerrar el navegador
  Dado que pausé en el bloque 2 con 8:42 restantes
  Cuando cierro el navegador y vuelvo más tarde
  Entonces la sesión continúa en el bloque 2 con 8:42 restantes

Escenario: Inactividad
  Dado que no interactúo durante 2 minutos
  Entonces el temporizador se pausa solo y no suma ese tiempo
```

### HU-SD-03 · Tiempo por módulo
**Como** estudiante **quiero** ver cuánto tiempo llevo en cada bloque **para** saber en qué invertí mi práctica.
- **Puntos:** 3 · **Prioridad:** S · **Issue:** #39 (épica #13)

```gherkin
Escenario: Registro por bloque
  Cuando completo un bloque
  Entonces su tiempo activo queda registrado y se muestra en "Tiempo de hoy por módulo"
```

### HU-SD-04 · Saltar un bloque
**Como** estudiante **quiero** saltar un bloque cuando no puedo hacerlo (p. ej. sin micrófono) **para** completar el resto de la sesión.
- **Puntos:** 3 · **Prioridad:** S · **Issue:** #40 (épica #13)

```gherkin
Escenario: Saltar
  Cuando pulso "Saltar por hoy" en el bloque de pronunciación
  Entonces el bloque queda como omitido, no suma tiempo y pasa al siguiente
  Y la sesión cuenta para la racha si completo al menos el 60 % del tiempo planificado
```

---

## 8. Épica M9 · Progreso

### HU-M9-01 · Ver mis horas reales
**Como** estudiante **quiero** ver mis horas acumuladas hacia 250 h **para** medir mi avance con un número honesto.
- **Puntos:** 3 · **Prioridad:** M · **Issue:** #41 (épica #14) · **CU:** CU-16 · **Pantallas:** 02 · Inicio, 08 · Progreso

```gherkin
Escenario: Horas cuadran
  Dado sesiones registradas por 42,5 horas activas
  Cuando abro Progreso
  Entonces veo "42,5 h" y "17 % de 250 h"
  Y una prueba automática verifica que el total = suma de sesiones
```

### HU-M9-02 · Panel de progreso
**Como** estudiante **quiero** ver horas por semana, tiempo por habilidad, vocabulario y errores superados **para** ajustar mi plan.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #42 (épica #14) · **Pantalla:** 08 · Progreso

```gherkin
Escenario: Gráfico semanal
  Cuando abro Progreso
  Entonces veo las últimas 12 semanas con su valor en texto (no solo color)

Escenario: Exportar CSV
  Cuando pulso "Exportar CSV"
  Entonces descargo mis sesiones con fecha, módulo y minutos
```

### HU-M9-03 · Registrar inmersión
**Como** estudiante **quiero** registrar el tiempo que veo mi serie en inglés **para** que cuente en mi progreso.
- **Puntos:** 2 · **Prioridad:** S · **Issue:** #43 (épica #14) · **CU:** CU-15

```gherkin
Escenario: Registro rápido
  Cuando registro "1 episodio · 22 min" de The Big Bang Theory
  Entonces suma 22 min a "Inmersión" y no a "Práctica activa"
```

### HU-M9-04 · Aviso de racha
**Como** estudiante **quiero** un aviso si no he practicado hoy **para** no fallar dos días seguidos.
- **Puntos:** 3 · **Prioridad:** S · **Issue:** #44 (épica #14) · **CU:** CU-17 · **Reglas:** RN-08

```gherkin
Escenario: Aviso del día
  Dado que hoy no he practicado y son las 20:00
  Cuando abro la app
  Entonces veo un aviso destacado en el Inicio

Escenario: Segundo día
  Dado que ayer no practiqué
  Entonces el aviso dice "No falles dos días seguidos"
```

---

## 9. Épica M4 · Escucha intensiva y dictado

### HU-M4-01 · Transcribir voz localmente
**Como** sistema **quiero** transcribir audio del navegador con faster-whisper **para** evaluar lo que dice el estudiante.
- **Puntos:** 5 · **Prioridad:** M · **Issue:** #15 (épica #16) · **RNF:** RNF-01

```gherkin
Escenario: Rendimiento
  Dado un audio de 10 segundos en inglés
  Cuando lo envío al endpoint de transcripción
  Entonces recibo el texto en menos de 2 segundos usando GPU
```

### HU-M4-02 · Dictado frase a frase
**Como** estudiante **quiero** escuchar una frase, escribirla y ver qué palabras fallé **para** entrenar mi oído con contenido real.
- **Puntos:** 8 · **Prioridad:** M · **Issue:** #45 (épica #16) · **CU:** CU-07 · **Pantalla:** 05 · Escucha y dictado

```gherkin
Escenario: Comparación
  Dado la frase "I was thinking we could go to the movies tonight."
  Cuando escribo "I thinking we could go to the movies tonight"
  Entonces veo 8 de 9 palabras correctas y "was" marcada como fallada
  Y una nota explica la reducción de "was" a schwa

Escenario: Contracciones equivalentes
  Cuando escribo "I am" y el original dice "I'm"
  Entonces se considera correcto

Escenario: Velocidad
  Cuando elijo 0.75x
  Entonces el audio se reproduce más lento sin cambiar el tono
```

### HU-M4-03 · Enviar fallos al repaso
**Como** estudiante **quiero** mandar la frase fallada al repaso **para** volver a practicarla con FSRS.
- **Puntos:** 3 · **Prioridad:** S · **Issue:** #46 (épica #16)

```gherkin
Escenario: Crear tarjeta desde dictado
  Cuando pulso "Enviar al repaso"
  Entonces se crea una tarjeta nueva con la frase, su traducción y el audio de la escena (o Piper)
```

---

## 10. Épica M5 · Pronunciación

### HU-M5-01 · Practicar un par mínimo
**Como** estudiante **quiero** practicar pares como ship / sheep y saber si me entienden **para** corregir los sonidos que confundo.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #47 (épica #17) · **CU:** CU-08 · **Pantalla:** 06 · Pronunciación

```gherkin
Escenario: Acierto
  Dado el par ship / sheep con objetivo "ship"
  Cuando grabo y Whisper transcribe "ship"
  Entonces se marca acierto

Escenario: Palabra contraria
  Cuando Whisper transcribe "sheep"
  Entonces se marca fallo, veo la explicación articulatoria y se repite el par

Escenario: Sin voz
  Cuando la grabación está vacía o es solo ruido
  Entonces veo "No te escuché bien" y no cuenta como intento
```

### HU-M5-02 · Mis sonidos difíciles
**Como** estudiante **quiero** ver mi porcentaje por sonido **para** practicar primero lo más débil.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #48 (épica #17)

```gherkin
Escenario: Priorización
  Dado aciertos de 45 % en th y 80 % en -ed
  Cuando empiezo un bloque de pronunciación
  Entonces el sistema elige primero pares de th
```

---

## 11. Épica LV · Lectura en voz alta y shadowing

### HU-LV-01 · Shadowing con comparación
**Como** estudiante **quiero** leer en voz alta junto al audio y ver las diferencias **para** mejorar fluidez y pronunciación.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #49 (épica #18) · **CU:** CU-09

```gherkin
Escenario: Comparación lado a lado
  Cuando grabo la lectura de una frase
  Entonces veo mi transcripción junto al original con las diferencias resaltadas
  Y puedo reproducir mi grabación y el original

Escenario: Borrar grabación
  Cuando borro una grabación
  Entonces el archivo desaparece de data/recordings/
```

---

## 12. Épica M6 · Corrector de errores L1

### HU-M6-01 · Corregir un texto
**Como** estudiante **quiero** que la app corrija lo que escribo indicando el tipo de error **para** entender por qué me equivoco.
- **Puntos:** 8 · **Prioridad:** M · **Issue:** #50 (épica #19) · **CU:** CU-10 · **Pantalla:** 07 · Roleplay y Corrector

```gherkin
Escenario: Error del catálogo
  Cuando envío "Yesterday I have fixed the login bug."
  Entonces veo "Yesterday I fixed the login bug." con la etiqueta T02 y una explicación en español

Escenario: Error fuera del catálogo
  Cuando envío "It take me three hours."
  Entonces veo "It took me three hours." con la etiqueta "Nuevo · tiempos"

Escenario: Texto correcto
  Cuando envío una frase sin errores
  Entonces veo "¡Bien! No encontré errores" y ninguna corrección inventada
```

### HU-M6-02 · Evaluación del corrector
**Como** dueño del producto **quiero** un conjunto de 20 frases con errores conocidos **para** medir la calidad del corrector antes de cada release.
- **Puntos:** 5 · **Prioridad:** M · **Issue:** #51 (épica #19) · **Reglas:** puerta de la fase 3

```gherkin
Escenario: Umbral de calidad
  Dado el dataset tests/evals/corrector_l1.jsonl con 20 frases etiquetadas
  Cuando ejecuto la evaluación con el modelo configurado
  Entonces al menos 16 frases tienen la categoría correcta
  Y el reporte queda guardado con modelo, versión de prompt y fecha
```

### HU-M6-03 · Enviar correcciones al repaso
**Como** estudiante **quiero** enviar las frases corregidas al repaso **para** automatizar la forma correcta.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #52 (épica #19)

```gherkin
Escenario: Envío múltiple
  Dado 4 correcciones
  Cuando pulso "Enviar las 4 frases al repaso"
  Entonces se crean 4 tarjetas nuevas etiquetadas con su id de error
  Y no se duplican si ya existían
```

---

## 13. Épica M8 · Gramática a demanda

### HU-M8-01 · Explicación al tercer error
**Como** estudiante **quiero** recibir una explicación breve cuando repito el mismo tipo de error **para** aprender la regla solo cuando la necesito.
- **Puntos:** 5 · **Prioridad:** C · **Issue:** #53 (épica #20) · **CU:** CU-12 · **Reglas:** RN-05

```gherkin
Escenario: Activación
  Dado que acumulé 3 errores de la categoría "tiempos"
  Cuando termina el bloque actual
  Entonces veo una tarjeta no bloqueante ofreciendo una explicación de 2 minutos

Escenario: Descartar
  Cuando la descarto
  Entonces no vuelve a aparecer hasta sumar 3 errores más de esa categoría
```

---

## 14. Épica M3 · Biblioteca y cobertura léxica

### HU-M3-01 · Cargar subtítulos
**Como** estudiante **quiero** cargar el `.srt` de un episodio que veo **para** practicar con mi propio contenido.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #54 (épica #21) · **CU:** CU-13

```gherkin
Escenario: Carga válida
  Cuando subo un .srt de 40 KB en UTF-8
  Entonces queda guardado en data/user-content/ asociado a mi usuario

Escenario: Archivo grande
  Cuando subo un archivo de 3 MB
  Entonces veo "El archivo supera 2 MB"
```

### HU-M3-02 · Calcular cobertura
**Como** estudiante **quiero** saber qué porcentaje de palabras conozco de un contenido **para** elegir material que entienda.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #55 (épica #21) · **Reglas:** RN-03

```gherkin
Esquema del escenario: Clasificación
  Dado un contenido con cobertura <cobertura>
  Entonces se clasifica como <clase>
  Ejemplos:
    | cobertura | clase   |
    | 99 %      | fácil   |
    | 96 %      | ideal   |
    | 90 %      | difícil |
```

### HU-M3-03 · Minar frases de un episodio
**Como** estudiante **quiero** convertir en tarjetas las frases que no entendí de mi serie **para** que ver TV también sea práctica.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #56 (épica #21) · **CU:** CU-14 · **Pantalla:** 02 · Inicio (tarjeta "Tu serie")

```gherkin
Escenario: Minado
  Dado el episodio S01E03 cargado
  Cuando marco 5 frases y pulso "Crear tarjetas"
  Entonces se crean 5 tarjetas con traducción sugerida y audio
```

---

## 15. Épica M7 · Roleplay

### HU-M7-01 · Conversar en un escenario
**Como** estudiante **quiero** practicar conversaciones de trabajo (daily, entrevista, code review) **para** perder el miedo a hablar.
- **Puntos:** 8 · **Prioridad:** S · **Issue:** #57 (épica #22) · **CU:** CU-11 · **Pantalla:** 07 · Roleplay y Corrector

```gherkin
Escenario: Daily stand-up
  Dado el escenario "Daily stand-up"
  Cuando empiezo
  Entonces el tutor pregunta "What did you work on yesterday?" con audio americano
  Cuando respondo por voz
  Entonces veo mi transcripción y el tutor continúa sin corregirme
```

### HU-M7-02 · Correcciones al final
**Como** estudiante **quiero** ver las correcciones solo al terminar **para** mantener la fluidez durante la conversación.
- **Puntos:** 5 · **Prioridad:** M · **Issue:** #58 (épica #22) · **Reglas:** RN-04

```gherkin
Escenario: Panel final
  Cuando pulso "Terminar y ver correcciones"
  Entonces veo todas mis frases con error, su corrección y su id L1
  Y durante la conversación nunca aparecieron correcciones
```

### HU-M7-03 · Vocabulario a mi nivel
**Como** estudiante A2 **quiero** que el tutor use palabras de mi nivel **para** entenderlo sin traducir.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #59 (épica #22)

```gherkin
Escenario: Restricción de nivel
  Dado mi nivel A2
  Cuando el tutor responde
  Entonces al menos el 95 % de sus palabras están en las 2000 más frecuentes o en mi vocabulario
  Y si no se cumple, la respuesta se regenera
```

---

## 16. Épica M1 · Diagnóstico de nivel

### HU-M1-01 · Test de vocabulario
**Como** estudiante nuevo **quiero** un test rápido de vocabulario **para** empezar en el nivel correcto.
- **Puntos:** 5 · **Prioridad:** S · **Issue:** #60 (épica #23) · **CU:** CU-04

```gherkin
Escenario: Estimación
  Cuando completo el test por bandas de frecuencia
  Entonces veo mi tamaño de vocabulario estimado y el mazo recomendado

Escenario: Sobreestimación
  Cuando marco más de 3 pseudopalabras
  Entonces el resultado se descarta y se me pide repetirlo
```

### HU-M1-02 · Recordatorio trimestral
**Como** estudiante **quiero** que la app me recuerde repetir el diagnóstico y hacer el EF SET cada 3 meses **para** comparar mi avance.
- **Puntos:** 3 · **Prioridad:** C · **Issue:** #61 (épica #23)

```gherkin
Escenario: Recordatorio
  Dado que hice el diagnóstico hace 90 días
  Cuando abro Progreso
  Entonces veo "Toca diagnóstico" con enlace al test y recordatorio del EF SET
```
