# Protocolo de Generación de Flashcards para Autoevaluación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task on the target unit specified by the user.

**Goal:** Generar un mazo de tarjetas de estudio (*Flashcards*) para autoevaluación activa en Obsidian, extraídas directamente de los apuntes de la unidad y clasificadas por tres niveles progresivos de dificultad (Fácil, Medio, Difícil), almacenadas en la carpeta `repaso/` de la unidad correspondiente.

**Input Parameter:** Unidad a procesar (ej. `04-bpm`).

---

## Task 1: Preparación del Directorio de Repaso

**Files:**
- Create: `[Unidad]/repaso/flashcards_[unidad].md`

- [ ] **Step 1: Crear la subcarpeta de repaso**
  Crear el directorio `[Unidad]/repaso/` si no existe previamente (ej. `04-bpm/repaso/`).

- [ ] **Step 2: Crear el archivo de tarjetas con Frontmatter YAML**
  Inicializar el archivo `flashcards_[unidad].md` con los metadatos correspondientes:
  ```markdown
  ---
  unidad: XX
  tipo: "Flashcards de Autoevaluación"
  tags:
    - flashcards
    - repaso
  ---
  ```

---

## Task 2: Generación de Tarjetas por Nivel de Dificultad

**Files:**
- Create/Modify: `[Unidad]/repaso/flashcards_[unidad].md`

- [ ] **Step 1: Nivel 1 - Fáciles (#flashcard/facil)**
  Extraer conceptos directos, acrónimos y definiciones del Glosario.
  *Sintaxis:* `Pregunta :: Respuesta #flashcard/facil`
  *Ejemplo:* `¿Qué significan las siglas BPMN? :: Business Process Model and Notation #flashcard/facil`

- [ ] **Step 2: Nivel 2 - Medios (#flashcard/medio)**
  Extraer comparativas entre sistemas, listas de características, vertientes y fases del ciclo de vida.
  *Sintaxis:* `Pregunta :: Respuesta #flashcard/medio`
  *Ejemplo:* `¿Cuáles son las 3 vertientes de BPM? :: 1. Estratégico (Filosofía), 2. Analítico (Metodología), 3. Operacional (Tecnología) #flashcard/medio`

- [ ] **Step 3: Nivel 3 - Difíciles (#flashcard/dificil)**
  Crear preguntas tipo examen de parcial, análisis de casos de estudio, justificativo de toma de decisiones y escenarios de fallo.
  *Sintaxis:*
  ```markdown
  ¿Qué diferencia crítica existe entre un motor de Workflow y una Suite BPMS completa? #flashcard/dificil
  ?
  Un motor de Workflow solo ejecuta el flujo de tareas entre usuarios, mientras que una Suite BPMS administra todo el ciclo de vida (modelado BPA, motor de ejecución, monitoreo BAM/BI y base documental).
  ```

---

## Task 3: Verificación de Compatibilidad en Obsidian

**Files:**
- Verify: `[Unidad]/repaso/flashcards_[unidad].md`

- [ ] **Step 1: Comprobar sintaxis de separadores `::` y `?`**
  Garantizar que las preguntas utilicen la sintaxis exacta reconocida por los plugins de Obsidian (*Spaced Repetition* / *Obsidian to Anki*).

- [ ] **Step 2: Auditar etiquetas de dificultad**
  Verificar que el 100% de las tarjetas incluyan su etiqueta `#flashcard/facil`, `#flashcard/medio` o `#flashcard/dificil` para permitir filtrado y repasos personalizados.
