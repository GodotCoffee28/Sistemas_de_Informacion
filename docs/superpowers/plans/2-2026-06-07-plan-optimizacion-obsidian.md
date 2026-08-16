# Protocolo de Optimización y Conectividad para Obsidian

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task on the target unit specified by the user.

**Goal:** Potenciar los apuntes de la materia en Obsidian mediante un sistema estandarizado de etiquetas (#tags), enlaces cruzados inter-unidades (wikilinks para la vista de grafo) y transclusión de contenidos reutilizables, estructurado según el alcance de evaluaciones (Parcial 1: Unidades 1-3 | Parcial 2: Unidades 4-6).

**Input Parameter:** Unidad a optimizar (Carpeta y archivo `.md` de apuntes principal).

---

## Task 1: Sistema de Etiquetas (#tags) para Repaso y Evaluaciones

**Files:**
- Modify: `[Unidad]/[Archivo_Apuntes].md`

- [ ] **Step 1: Asignar Tag de Evaluación en Frontmatter YAML**
  - **Unidades 01, 02, 03:** Incluir `tags: [parcial/parcial1]` en la cabecera YAML.
  - **Unidades 04, 05, 06:** Incluir `tags: [parcial/parcial2]` en la cabecera YAML.

- [ ] **Step 2: Etiquetar Términos del Glosario y Herramientas**
  - En la sección `## Glosario`, añadir la etiqueta `#definicion` a cada término definido (ej. `- **BPM (#definicion):** ...`).
  - Añadir la etiqueta `#herramienta` a las plataformas de software mencionadas en la unidad (ej. Bizagi, SAP, Salesforce, Bonitasoft).

---

## Task 2: Conexión de Conceptos Inter-Unidades (Wikilinks para Grafo)

**Files:**
- Modify: `[Unidad]/[Archivo_Apuntes].md`

- [ ] **Step 1: Identificar relaciones conceptuales cruzadas**
  Buscar términos que se vinculen con conceptos de otras unidades:
  - **Unidad 1 (Conceptualización):** Enlazar a los sistemas transaccionales `[[01-conceptualizacion/Clases Unidad 1#Niveles Organizacionales|TPS]]` y de soporte `[[01-conceptualizacion/Clases Unidad 1#Niveles Organizacionales|MIS/DSS]]`.
  - **Unidad 2 (ERP):** Enlazar a la arquitectura modular `[[02-erp/Clases Unidad 2#Arquitectura y Modulos|ERP]]`.
  - **Unidad 3 (CRM & SCM):** Enlazar a los flujos de cliente `[[03-crm-scm/Clases Unidad 3#CRM|CRM]]` y cadena de suministro `[[03-crm-scm/Clases Unidad 3#SCM|SCM]]`.
  - **Unidad 4 (BPM):** Enlazar a la gestión de procesos `[[04-bpm/clase_unidad4#Que es un Proceso de Negocio|Procesos de Negocio]]` y motores `[[04-bpm/clase_unidad4#Arquitectura y Suites BPMS|Workflow]]`.
  - **Unidad 5 (BI):** Enlazar a la analítica de negocio `[[05-bi/...|BI]]`.

- [ ] **Step 2: Reemplazar menciones por Wikilinks estructurados**
  Insertar enlaces con formato `[[Ruta/Archivo#Seccion|Texto Descriptivo]]` en el texto narrativo para activar la **Vista de Grafo (Graph View)** de Obsidian.

---

## Task 3: Transclusión de Contenidos Reutilizables

**Files:**
- Modify: `[Unidad]/[Archivo_Apuntes].md`

- [ ] **Step 1: Identificar definiciones o diagramas repetidos**
  Si una definición o gráfico se reutiliza (ej. la pirámide de niveles organizacionales TPS/MIS/DSS o la integración ERP-CRM-BPM), utilizar la sintaxis de transclusión `![[Ruta/Archivo#Encabezado]]`.

- [ ] **Step 2: Insertar bloque de transclusión**
  En lugar de duplicar párrafos extensos, incrustar la sección original con `![[...]` garantizando actualización automática en cascada.

---

## Task 4: Verificación de Conectividad en Obsidian

**Files:**
- Modify: `[Unidad]/[Archivo_Apuntes].md`

- [ ] **Step 1: Auditar validez de Wikilinks**
  Comprobar que todas las rutas `[[Ruta/Archivo#Seccion|Texto]]` apunten a archivos y encabezados existentes sin generar nodos huérfanos.

- [ ] **Step 2: Verificar filtrado de etiquetas**
  Confirmar que `#parcial/parcial1` o `#parcial/parcial2` y `#definicion` aparezcan correctamente organizados en el panel de etiquetas de Obsidian.
