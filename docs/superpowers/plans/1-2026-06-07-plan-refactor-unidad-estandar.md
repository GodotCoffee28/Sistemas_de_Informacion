# Protocolo Estándar de Refactorización de Unidades

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task on the target unit specified by the user.

**Goal:** Aplicar una refactorización integral y estandarizada a cualquier unidad de apuntes seleccionada (ej. `01-conceptualizacion`, `02-erp`, `03-crm-scm`, `04-bpm`, `05-bi`, `06-gestion-documental-sl`), optimizando imágenes, corrigiendo rutas, organizando el contenido en Markdown y añadiendo secciones de cierre.

**Input Parameter:** Unidad a procesar (Carpeta y archivo `.md` de apuntes principal).

---

## Task 1: Renombrado y Migración de Imágenes

**Files:**

- Modify: `[Unidad]/recursos/imagenes/` (y raíz de `[Unidad]`)

- [ ] **Step 1: Identificar imágenes sueltas o con IDs**
  Localizar imágenes ubicadas en la raíz del directorio de la unidad o con nombres genéricos/GUIDs (ej. `{GUID}.png`, `Estructura de un SI-1.png`).

- [ ] **Step 2: Mover y renombrar a nombres semánticos**
  Mover todas las imágenes a la carpeta `recursos/imagenes/` de la unidad correspondiente y renombrarlas con formato `kebab-case.png` descriptivo (ej. `orquestador-procesos-bpm.png`).

---

## Task 2: Actualización de Rutas y Citas en Markdown

**Files:**

- Modify: `[Unidad]/[Archivo_Apuntes].md`

- [ ] **Step 1: Actualizar referencias de rutas de imagen**
  Reemplazar cada ruta antigua de imagen en el archivo `.md` por la nueva ubicación en `recursos/imagenes/nombre-descriptivo.png`.

- [ ] **Step 2: Insertar citas explicativas contextuales**
  Añadir inmediatamente debajo de cada imagen una nota en formato cita markdown:

  ```markdown
  ![Texto Alt](recursos/imagenes/nombre-descriptivo.png)
  > *Descripción contextual que explica la relevancia del diagrama o imagen.*
  ```

---

## Task 3: Reestructuración y Maquetado Editorial

**Files:**

- Modify: `[Unidad]/[Archivo_Apuntes].md`

- [ ] **Step 1: Insertar Metadatos Frontmatter YAML**
  Asegurar la presencia del encabezado YAML al inicio del archivo:

  ```markdown
  ---
  unidad: XX
  tema: "Nombre del Tema de la Unidad"
  fuentes:
    - video: "URL o referencia"
  ---
  ```

- [ ] **Step 2: Normalizar jerarquía de títulos, Recursos Audiovisuales e Índice (Obsidian PDF-Compatible)**
  - Título principal H1 (`# Unidad XX: [Nombre]`).
  - **Sección de Recursos Audiovisuales (`## Recursos Audiovisuales`):** Incluir los enlaces a videos en formato Markdown (`-[Título del Video](URL)`) **fuera del YAML** e inmediatamente **antes** de `## Introducción y Objetivos`. **Nota de compatibilidad Obsidian:** No colocar emojis en los nombres de encabezados `##` de los que dependan hipervínculos del índice, ya que Obsidian omite o corrompe los marcadores PDF (`#recursos-audiovisuales`) si contienen caracteres especiales.
  - Sección de `## Introducción y Objetivos`.
  - Sección de `## Índice de Contenidos` con hipervínculos internos simples (ej. `1. [Recursos Audiovisuales](#recursos-audiovisuales)`).
  - Subsecciones temáticas numeradas con `##` (H2) y `###` (H3) limpias sin emojis en la cabecera del título.

- [ ] **Step 3: Organizar en listas anidadas, elementos enriquecidos y corregir ortografía**
  - Transformar párrafos extensos en listas anidadas con términos destacados en **negrita**.
  - **Citas Destacadas / Callouts Universales (PDF-Compatible):** No usar sintaxis propietaria de GitHub (`[!NOTE]`, `[!WARNING]`), sino **citas universales con emoji** (ej. `> ⚠️ **Advertencia:**`, `> 📌 **Importante:**`, `> 💡 **Nota:**`) que se renderizan perfectamente tanto en el lienzo de Obsidian como en la exportación a PDF.
  - **Tablas GFM (`| Columna 1 | Columna 2 |`):** Implementar tablas para comparativas directas entre sistemas (ej. TPS vs MIS, ERP vs CRM, BPM vs Workflow).
  - **Notas a pie de página (`[^1]`):** Utilizar `[^1]` para referencias bibliográficas o aclaraciones secundarias.
  - **Diagramas Mermaid (` ```mermaid `) y LaTeX (`$$ ... $$`):** Usar bloques Mermaid para flujos informáticos (Obsidian los renderiza automáticamente en alta resolución al exportar a PDF) y sintaxis LaTeX para fórmulas.

---

## Task 4: Secciones Estándar de Cierre

**Files:**

- Modify: `[Unidad]/[Archivo_Apuntes].md`

- [ ] **Step 1: Crear Glosario**
  Añadir la sección `## Glosario` con el significado de todas las siglas y acrónimos utilizados en la unidad.

- [ ] **Step 2: Insertar Conexión Práctica**
  Añadir la sección `## Conexión Práctica` incluyendo:
  - **Key Takeaways:** Resumen de puntos clave.
  - **Actividades / Tareas:** Enlaces a archivos en la subcarpeta `actividades/` o ejercicios prácticos relacionados.

---

## Task 5: Verificación y Control de Calidad del Markdown

**Files:**

- Modify: `[Unidad]/[Archivo_Apuntes].md`

- [ ] **Step 1: Comprobar existencia física de imágenes y rutas**
  Verificar que cada ruta de imagen `recursos/imagenes/nombre.png` apuntada en el `.md` exista realmente en el disco duro.

- [ ] **Step 2: Validar citas al pie de imagen (`>`)**
  Asegurar que todas las imágenes incrustadas posean su respectivo bloque de cita explicativa (`> *Descripción...*`) inmediatamente debajo sin omitir ninguna.

- [ ] **Step 3: Auditar sintaxis y ausencia de errores/warnings**
  Revisar la sintaxis Markdown para garantizar que no existan hipervínculos rotos, errores de estructura, marcas incompletas o advertencias del linter.
