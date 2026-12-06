# 02 · Casos de uso

> **Estado:** vigente · **Versión:** 1.0 · **Fecha:** 2026-12-06
> Formato inspirado en Cockburn (casos de uso "completamente vestidos") para los críticos y en formato breve para los secundarios. Cada caso de uso se traza a historias de usuario ([03](03-historias-de-usuario.md)), issues de GitHub y pantallas de Figma ([06](06-sistema-de-diseno.md)).

## 1. Actores

| Actor | Tipo | Descripción |
|---|---|---|
| **Visitante** | Primario | Persona sin sesión iniciada. Solo puede registrarse o iniciar sesión. |
| **Estudiante** | Primario | Usuario autenticado. Es el actor de casi todos los casos de uso. |
| **Administrador local** | Primario | Quien instala la app en su PC (normalmente el mismo estudiante). Levanta servicios, carga semillas, hace copias de seguridad. |
| **Motor de IA local** | Secundario (sistema) | Ollama (LLM), faster-whisper (STT) y Piper (TTS). Responde a la API; nunca inicia interacciones. |
| **Planificador** | Secundario (sistema) | Tarea programada del backend que calcula rachas, vencimientos FSRS y avisos. |

## 2. Diagrama de casos de uso

```mermaid
flowchart LR
  V((Visitante))
  E((Estudiante))
  A((Admin local))
  IA[[Motor de IA local]]
  PL[[Planificador]]

  subgraph Sistema["Learning English Zone"]
    CU01([CU-01 Registrarse])
    CU02([CU-02 Iniciar / cerrar sesión])
    CU03([CU-03 Configurar perfil y plan])
    CU04([CU-04 Diagnóstico de nivel])
    CU05([CU-05 Sesión diaria guiada])
    CU06([CU-06 Repasar con FSRS])
    CU07([CU-07 Escucha y dictado])
    CU08([CU-08 Pronunciación · pares mínimos])
    CU09([CU-09 Lectura en voz alta / shadowing])
    CU10([CU-10 Corrector L1])
    CU11([CU-11 Roleplay])
    CU12([CU-12 Gramática a demanda])
    CU13([CU-13 Biblioteca y cobertura])
    CU14([CU-14 Minar frases de un episodio])
    CU15([CU-15 Registrar inmersión externa])
    CU16([CU-16 Consultar progreso])
    CU17([CU-17 Aviso de racha])
    CU18([CU-18 Exportar / eliminar datos])
    CU19([CU-19 Instalar y operar la app])
  end

  V --> CU01 & CU02
  E --> CU02 & CU03 & CU04 & CU05 & CU06 & CU07 & CU08 & CU09 & CU10 & CU11 & CU13 & CU14 & CU15 & CU16 & CU18
  A --> CU19
  CU05 -. incluye .-> CU06 & CU07 & CU08 & CU11
  CU10 -. extiende .-> CU12
  CU11 -. incluye .-> CU10
  CU07 & CU08 & CU09 & CU10 & CU11 --- IA
  PL --> CU17
```

## 3. Catálogo de casos de uso

| ID | Nombre | Actor | Módulo | Prioridad (MoSCoW) | Versión | Issue | Pantalla Figma |
|---|---|---|---|---|---|---|---|
| CU-01 | Registrarse | Visitante | M0 | Must | v0.2.0 | #9 | 01 · Login |
| CU-02 | Iniciar y cerrar sesión | Visitante / Estudiante | M0 | Must | v0.2.0 | #9 | 01 · Login |
| CU-03 | Configurar perfil y plan diario | Estudiante | M0 | Must | v0.2.0 | #9 | 02 · Inicio |
| CU-04 | Realizar diagnóstico de nivel | Estudiante | M1 | Should | v1.0.0 | #23 | — |
| CU-05 | Ejecutar la sesión diaria guiada | Estudiante | SD | Must | v0.2.0 | #13 | 03 · Sesión diaria |
| CU-06 | Repasar tarjetas con FSRS | Estudiante | M2 | Must | v0.2.0 | #10 | 04 · Repaso FSRS |
| CU-07 | Practicar escucha intensiva y dictado | Estudiante | M4 | Must | v0.3.0 | #16 | 05 · Escucha y dictado |
| CU-08 | Practicar pronunciación con pares mínimos | Estudiante | M5 | Should | v0.3.0 | #17 | 06 · Pronunciación |
| CU-09 | Lectura en voz alta y shadowing | Estudiante | LV | Should | v0.3.0 | #18 | 06 · Pronunciación |
| CU-10 | Corregir texto o voz (Corrector L1) | Estudiante | M6 | Must | v0.4.0 | #19 | 07 · Roleplay y Corrector |
| CU-11 | Conversar en roleplay | Estudiante | M7 | Should | v1.0.0 | #22 | 07 · Roleplay y Corrector |
| CU-12 | Recibir gramática a demanda | Estudiante (pasivo) | M8 | Could | v0.4.0 | #20 | — |
| CU-13 | Cargar contenido y calcular cobertura | Estudiante | M3 | Should | v0.4.0 | #21 | 05 · Escucha y dictado |
| CU-14 | Minar frases de un episodio | Estudiante | M3 + M2 | Should | v0.4.0 | #21 | 02 · Inicio |
| CU-15 | Registrar inmersión externa | Estudiante | M9 | Should | v0.2.0 | #14 | 08 · Progreso |
| CU-16 | Consultar progreso | Estudiante | M9 | Must | v0.2.0 | #14 | 08 · Progreso |
| CU-17 | Recibir aviso de racha | Planificador → Estudiante | M9 | Should | v0.2.0 | #14 | 02 · Inicio |
| CU-18 | Exportar o eliminar mis datos | Estudiante | M0 | Could | v1.0.0 | — (nuevo) | — |
| CU-19 | Instalar y operar la app | Admin local | Infra | Must | v0.1.0 | #2, #6 | — |

## 4. Reglas de negocio

Estas reglas son **invariantes del producto**. Ningún agente puede romperlas sin una decisión explícita del dueño del producto registrada como ADR.

| ID | Regla | Origen |
|---|---|---|
| RN-01 | El repaso FSRS diario tiene un **tope de minutos** (por defecto 20). Si el repaso estimado lo supera, la app **reduce automáticamente las tarjetas nuevas** del día; nunca recorta repasos vencidos sin avisar. | Método Mr. Salas; issue #10 |
| RN-02 | Las calificaciones son **Otra vez / Difícil / Bien / Fácil** y actualizan la próxima fecha con FSRS. | Issue #10 |
| RN-03 | La **cobertura léxica** clasifica el contenido: fácil (> 98 %), ideal (95-98 %), difícil (< 95 %). | Hu & Nation 2000; Laufer 2010; issue #21 |
| RN-04 | En el roleplay, las **correcciones se muestran al final** de la conversación, nunca a mitad. El tutor usa vocabulario del nivel del usuario. | Issue #22 |
| RN-05 | La **gramática a demanda** se activa al **tercer error de la misma categoría** y nunca bloquea la sesión. | Issue #20 |
| RN-06 | Cada error detectado se etiqueta con el **id del catálogo L1** si existe; si no existe, se marca como "Nuevo · categoría". La versión corregida puede enviarse al repaso. | Issue #19; `errores_l1_es.json` |
| RN-07 | Las **horas acumuladas** son exactamente la suma del tiempo activo de las sesiones más la inmersión externa registrada (separadas en el reporte). | Issue #14 |
| RN-08 | La racha se mantiene con al menos una sesión completada en el día local del usuario. Si falla un día, la app **avisa para no fallar dos seguidos**. | Issue #14 |
| RN-09 | Ningún usuario puede leer ni modificar datos de otro. Toda consulta se filtra por `user_id` del token. | Issue #9 |
| RN-10 | Todo audio generado usa **acento americano**. | Decisión del dueño |
| RN-11 | En pares mínimos, si Whisper transcribe la palabra contraria del par, se marca como fallo y se repite el par. | Issue #17 |
| RN-12 | El dictado acepta velocidades de **0.75x a 1.0x** y las palabras falladas pueden ir al repaso. | Issue #16 |
| RN-13 | El contenido cargado por el usuario (subtítulos, textos) es privado, se guarda en `data/user-content/` y nunca se sube al repositorio. | `data/README.md` |
| RN-14 | La sesión diaria dura lo configurado por el usuario (30-45 min por defecto) y se puede **pausar y retomar** sin perder el tiempo registrado. | Issue #13 |

## 5. Especificación detallada

### CU-01 · Registrarse
| Campo | Detalle |
|---|---|
| **Actor principal** | Visitante |
| **Objetivo** | Crear una cuenta personal para guardar su progreso. |
| **Precondiciones** | La app está levantada (CU-19). El visitante no tiene sesión iniciada. |
| **Disparador** | El visitante pulsa "Crea una" en la pantalla de login. |
| **Postcondiciones de éxito** | Existe un usuario con contraseña hasheada (argon2id), perfil con valores por defecto y sesión iniciada. |

**Flujo principal**
1. El visitante abre el formulario de registro.
2. Ingresa nombre visible, correo y contraseña (mínimo 10 caracteres).
3. El sistema valida formato, longitud y que el correo no exista.
4. El sistema crea el usuario, hashea la contraseña y crea un perfil por defecto (nivel A1, meta "B2 dev remoto", 35 min/día).
5. El sistema emite un JWT con expiración y redirige al asistente de perfil (CU-03).

**Flujos alternos y excepciones**
- 3a. El correo ya existe → mensaje genérico "No pudimos crear la cuenta con esos datos" (no revela si el correo existe) y sugerencia de iniciar sesión.
- 3b. Contraseña débil → se indica el requisito incumplido junto al campo, sin borrar los demás datos.
- 4a. La base de datos no responde → error 503 con mensaje claro y opción de reintentar.

**Reglas:** RN-09 · **RNF:** RNF-04, RNF-06

---

### CU-02 · Iniciar y cerrar sesión
| Campo | Detalle |
|---|---|
| **Actor principal** | Visitante (inicio) / Estudiante (cierre) |
| **Precondiciones** | Cuenta existente. |
| **Postcondiciones** | Sesión con JWT válido; o token invalidado en el cliente al cerrar. |

**Flujo principal**
1. El visitante ingresa correo y contraseña.
2. El sistema verifica credenciales contra el hash.
3. El sistema emite JWT (expiración configurable, por defecto 60 min) y lleva al Inicio.
4. Al cerrar sesión, el cliente descarta el token y vuelve al login.

**Excepciones**
- 2a. Credenciales inválidas → mensaje genérico; tras 5 intentos fallidos en 15 min se aplica espera progresiva.
- 3a. Token expirado durante el uso → se guarda el estado de la sesión diaria en curso y se pide iniciar sesión de nuevo; al volver se retoma (RN-14).

---

### CU-03 · Configurar perfil y plan diario
**Actor:** Estudiante · **Disparador:** primer inicio o "Ajustar plan" en Inicio.

**Flujo principal**
1. El estudiante indica nivel aproximado (A1-B2), objetivo principal (dev remoto, conversación, certificación) y minutos diarios (15-90; por defecto 35).
2. Indica su contenido de inmersión actual (p. ej. "The Big Bang Theory").
3. El sistema calcula la distribución de bloques de la sesión diaria (p. ej. 12 min repaso, 10 escucha, 6 pronunciación, 7 roleplay) y el tope FSRS (RN-01).
4. El sistema guarda el plan y muestra el Inicio con la sesión de hoy.

**Alternos:** 1a. El estudiante elige "No sé mi nivel" → se ofrece el diagnóstico (CU-04) o se arranca en A1 con ajuste automático tras 7 días.

---

### CU-04 · Realizar diagnóstico de nivel
**Actor:** Estudiante · **Versión:** v1.0.0

**Flujo principal**
1. El sistema presenta un test de vocabulario por bandas de frecuencia (1k, 2k, 3k, 5k).
2. El estudiante marca las palabras que conoce; el sistema incluye pseudopalabras para detectar sobreestimación.
3. El sistema estima el tamaño de vocabulario y recomienda el mazo inicial y el nivel.
4. El sistema programa el siguiente diagnóstico a 3 meses y recuerda hacer el EF SET.

**Excepciones:** 2a. Muchas pseudopalabras marcadas → el resultado se descarta y se pide repetir con instrucciones.

---

### CU-05 · Ejecutar la sesión diaria guiada
| Campo | Detalle |
|---|---|
| **Actor principal** | Estudiante |
| **Objetivo** | Completar la práctica del día en el orden y tiempo recomendados sin tener que decidir qué hacer. |
| **Precondiciones** | Sesión iniciada; plan diario configurado (CU-03). |
| **Disparador** | "Empezar sesión de hoy" en Inicio. |
| **Postcondiciones** | Tiempo registrado por bloque; racha actualizada; horas acumuladas recalculadas. |
| **Incluye** | CU-06, CU-07, CU-08, CU-11 (según el plan del día) |

**Flujo principal**
1. El sistema arma la sesión: bloques, duración y motivo de cada uno ("¿Por qué este bloque?").
2. El estudiante inicia el bloque 1 (normalmente repaso FSRS, CU-06). Corre el temporizador del bloque.
3. Al terminar el tiempo o el contenido del bloque, el sistema registra el tiempo activo y pasa al siguiente.
4. Se repite para cada bloque (escucha, pronunciación, roleplay).
5. Al cerrar el último bloque, el sistema marca la sesión como completada, actualiza racha (RN-08) y horas (RN-07) y muestra un resumen.

**Flujos alternos**
- 2a. El estudiante pausa → el temporizador se detiene; el estado se persiste en servidor. Al retomar (incluso otro día) continúa en el mismo bloque (RN-14).
- 3a. El estudiante pulsa "Saltar por hoy" → el bloque queda como omitido (no suma tiempo) y se registra para ajustar el plan.
- 3b. Inactividad > 2 min sin interacción → el temporizador se pausa solo para no inflar horas.
- 5a. Sesión parcial al terminar el día → cuenta para horas, pero solo cuenta para la racha si se completó al menos el 60 % del tiempo planificado.

---

### CU-06 · Repasar tarjetas con FSRS
| Campo | Detalle |
|---|---|
| **Actor principal** | Estudiante |
| **Precondiciones** | Hay tarjetas vencidas o nuevas disponibles. |
| **Postcondiciones** | Cada tarjeta calificada tiene nuevo estado FSRS (estabilidad, dificultad, próxima fecha) y un registro de repaso. |

**Flujo principal**
1. El sistema calcula la cola del día: vencidas + nuevas, respetando el tope de minutos (RN-01).
2. Muestra la frase en inglés y reproduce el audio (Piper, acento americano).
3. El estudiante intenta recordar el significado y pulsa "Mostrar significado" (Enter).
4. El sistema muestra la traducción y, si aplica, la nota del error L1 relacionado (p. ej. T03).
5. El estudiante califica: Otra vez / Difícil / Bien / Fácil (teclas 1-4). Cada botón muestra el próximo intervalo.
6. El sistema actualiza la tarjeta con FSRS y muestra la siguiente.
7. Al vaciar la cola o llegar al tope, el sistema muestra el resumen (aciertos, tiempo, próxima tanda).

**Alternos**
- 1a. El repaso estimado supera el tope → se reducen las nuevas y se informa ("8 de 10, ajustado al tope de 20 min").
- 2a. El audio no existe aún → se genera en el momento; si Piper no responde, la tarjeta se muestra sin audio con aviso y se encola la generación.
- 5a. El estudiante pulsa R → graba su repetición (shadowing rápido) sin afectar la calificación.

---

### CU-07 · Practicar escucha intensiva y dictado
**Actor:** Estudiante · **Secundario:** Motor de IA (Piper/Whisper no requeridos si el audio es del contenido) · **Reglas:** RN-12, RN-03

**Flujo principal**
1. El estudiante elige una escena (de la biblioteca, CU-13) o la del plan del día.
2. El sistema reproduce la frase a 0.75x o 1.0x; el estudiante puede repetir (R) cuantas veces quiera.
3. El estudiante escribe lo que entendió.
4. El sistema compara palabra a palabra (normalizando mayúsculas, puntuación y contracciones) y marca las falladas.
5. El sistema explica la causa probable (habla conectada, schwa, reducción) cuando la detecta.
6. El estudiante envía la frase o las palabras falladas al repaso, o pasa a la siguiente frase.

**Alternos:** 3a. "Ver subtítulo" → muestra el texto y la frase cuenta como no acertada. 4a. Diferencias solo de contracción (I'm / I am) → se aceptan como correctas.

---

### CU-08 · Practicar pronunciación con pares mínimos
**Actor:** Estudiante · **Secundario:** Whisper · **Reglas:** RN-11

1. El sistema elige un par del catálogo (ítems S01-S10) según los sonidos más débiles del estudiante.
2. Reproduce ambas palabras; el estudiante escucha las veces que quiera.
3. El sistema indica cuál palabra decir; el estudiante graba manteniendo R.
4. Whisper transcribe; el sistema compara con la palabra objetivo.
5. Si coincide → acierto. Si transcribe la palabra contraria → fallo, explicación articulatoria y repetición del par.
6. El sistema actualiza el porcentaje por sonido.

**Excepciones:** 4a. Audio vacío o con ruido → "No te escuché bien, revisa el micrófono" y no cuenta como intento. 4b. Sin permiso de micrófono → instrucciones para habilitarlo.

---

### CU-09 · Lectura en voz alta y shadowing
1. El estudiante elige una frase o párrafo (del repaso o de la biblioteca).
2. El sistema reproduce el audio; el estudiante lee en voz alta a la vez o justo después.
3. Se guarda la grabación; Whisper transcribe.
4. El sistema muestra transcripción y original lado a lado y resalta diferencias.
5. El estudiante puede escuchar su grabación contra el original.

**Postcondición:** grabación guardada en `data/recordings/` del usuario, con opción de borrarla.

---

### CU-10 · Corregir texto o voz con el Corrector L1
| Campo | Detalle |
|---|---|
| **Actor principal** | Estudiante |
| **Secundario** | Ollama (LLM local) |
| **Reglas** | RN-06, RN-05 |
| **Criterio de calidad** | ≥ 16 de 20 frases de prueba detectadas con categoría correcta |

**Flujo principal**
1. El estudiante escribe un texto (o llega desde el roleplay o una transcripción de voz).
2. El sistema envía el texto al LLM con el catálogo L1 como contexto y pide salida JSON estructurada.
3. El sistema valida el JSON (esquema Pydantic); para cada error obtiene: fragmento original, versión corregida, id del catálogo o "Nuevo · categoría", explicación breve en español.
4. Muestra las correcciones ordenadas por aparición, con el texto erróneo tachado y la versión correcta resaltada.
5. El estudiante envía una o todas las frases corregidas al repaso (crea tarjetas).
6. El sistema incrementa el contador de errores por categoría del estudiante; si una categoría llega a 3 → extiende con CU-12.

**Excepciones:** 3a. JSON inválido → un reintento con instrucción de reparación; si falla, se muestra "No pude analizar este texto" sin inventar correcciones. 2a. LLM no disponible → mensaje claro y el texto queda guardado para reintentar.

---

### CU-11 · Conversar en roleplay
**Actor:** Estudiante · **Secundario:** Ollama, Whisper, Piper · **Incluye:** CU-10 · **Reglas:** RN-04

1. El estudiante elige escenario: pedir comida, presentarse, daily stand-up, code review, entrevista (STAR), explicar su proyecto.
2. El tutor (LLM) abre la conversación con una frase corta del nivel del estudiante, con audio Piper.
3. El estudiante responde escribiendo o hablando (Whisper transcribe).
4. El tutor responde manteniendo el escenario, sin corregir.
5. Se repiten 3-4 hasta "Terminar y ver correcciones" o un máximo de turnos.
6. El sistema ejecuta CU-10 sobre todos los turnos del estudiante y muestra el panel de correcciones.

**Alternos:** 3a. El estudiante escribe en español → el tutor le ayuda a decirlo en inglés con circunlocución (sin traducir la frase completa). 4a. La respuesta del LLM supera el nivel → se regenera con restricción de vocabulario.

---

### CU-12 · Recibir gramática a demanda
**Disparador:** el contador de una categoría de error llega a 3 (RN-05).
1. El sistema muestra una tarjeta no bloqueante: "Has cometido 3 veces errores de present perfect. ¿Quieres una explicación de 2 minutos?".
2. Si acepta: explicación corta en español (estilo claro y práctico), 3 ejemplos y 3 frases para el repaso.
3. Si la descarta: se vuelve a ofrecer cuando la categoría sume 3 más.

---

### CU-13 · Cargar contenido y calcular cobertura léxica
1. El estudiante carga un `.srt` o pega un texto (p. ej. subtítulos de un episodio que posee).
2. El sistema tokeniza, lematiza y cruza con las palabras conocidas del estudiante (tarjetas maduras + diagnóstico).
3. Calcula el % de cobertura y lo clasifica (RN-03).
4. Muestra las palabras desconocidas más frecuentes y recomienda escenas en la franja ideal.

**Excepciones:** 1a. Archivo con codificación inválida → intenta UTF-8 y Latin-1; si falla, informa. 1b. Archivo > 2 MB → se rechaza con mensaje.

---

### CU-14 · Minar frases de un episodio
1. Desde Inicio ("Minar frases del capítulo") o desde la biblioteca, el estudiante abre el episodio cargado.
2. Marca las frases que no entendió (o el sistema sugiere las de menor cobertura).
3. El sistema crea tarjetas (frase + traducción sugerida por el LLM + audio Piper) y las añade como nuevas al mazo.

---

### CU-15 · Registrar inmersión externa
1. El estudiante registra "Vi 1 episodio de The Big Bang Theory (22 min)" o usa el botón rápido.
2. El sistema suma el tiempo como **inmersión** (separado del tiempo de práctica activa, RN-07).

---

### CU-16 · Consultar progreso
1. El estudiante abre Progreso.
2. El sistema muestra horas totales y por semana, racha, vocabulario, tiempo por habilidad, errores superados y fecha del próximo diagnóstico.
3. El estudiante puede exportar un CSV.

**Regla de verificación:** las horas mostradas cuadran con la suma de sesiones (RN-07); hay una prueba automática que lo garantiza.

---

### CU-17 · Recibir aviso de racha
**Actor:** Planificador. 1. Cada día a la hora configurada (por defecto 20:00 hora local) revisa si el estudiante practicó. 2. Si no, y ayer tampoco faltó, muestra en el Inicio un aviso visible y, si el navegador lo permite, una notificación local. 3. Si ayer faltó, el mensaje es más enfático: "No falles dos días seguidos".

---

### CU-18 · Exportar o eliminar mis datos
1. El estudiante pide exportar → recibe un ZIP con JSON (perfil, tarjetas, repasos, sesiones) y sus grabaciones.
2. El estudiante pide eliminar su cuenta → confirma escribiendo su correo → el sistema borra datos y archivos del usuario de forma irreversible.

---

### CU-19 · Instalar y operar la app
**Actor:** Administrador local.
1. Clona el repo, copia `.env.example` a `.env` y ajusta secretos.
2. Ejecuta `docker compose up`. El sistema levanta `db`, `api`, `web` y `ollama` con healthchecks.
3. Ejecuta las migraciones y las semillas (catálogo L1, mazo 1000 frases).
4. Verifica `GET /health` (DB e IA) y abre `http://localhost:5173`.

**Excepciones:** 2a. Sin GPU NVIDIA → Ollama corre en CPU con aviso de rendimiento. 3a. Migración fallida → la API no arranca y el log indica la migración culpable.

## 6. Matriz de trazabilidad

| Caso de uso | Historias de usuario | Reglas | RNF |
|---|---|---|---|
| CU-01 | HU-M0-01 | RN-09 | RNF-04, 06 |
| CU-02 | HU-M0-02, HU-M0-03 | RN-09 | RNF-04 |
| CU-03 | HU-M0-04 | RN-01, 14 | — |
| CU-04 | HU-M1-01, HU-M1-02 | — | — |
| CU-05 | HU-SD-01 … HU-SD-04 | RN-07, 08, 14 | RNF-09 |
| CU-06 | HU-M2-01 … HU-M2-05 | RN-01, 02, 10 | RNF-03 |
| CU-07 | HU-M4-01 … HU-M4-03 | RN-12 | RNF-01 |
| CU-08 | HU-M5-01, HU-M5-02 | RN-11 | RNF-01 |
| CU-09 | HU-LV-01 | — | RNF-01, 05 |
| CU-10 | HU-M6-01 … HU-M6-03 | RN-06 | RNF-02 |
| CU-11 | HU-M7-01 … HU-M7-03 | RN-04 | RNF-02 |
| CU-12 | HU-M8-01 | RN-05 | — |
| CU-13 | HU-M3-01, HU-M3-02 | RN-03, 13 | — |
| CU-14 | HU-M3-03 | RN-13 | — |
| CU-15 | HU-M9-03 | RN-07 | — |
| CU-16 | HU-M9-01, HU-M9-02 | RN-07 | — |
| CU-17 | HU-M9-04 | RN-08 | — |
| CU-18 | HU-M0-05 | RN-09, 13 | RNF-05 |
| CU-19 | HU-F-01 … HU-F-05 | — | RNF-07, 10 |
