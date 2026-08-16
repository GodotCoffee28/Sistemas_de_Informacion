---
unidad: 04
tema: "BPM - Gestión de Procesos de Negocio"
tags: [parcial/parcial2]
fuentes:
  - video:
      - "BPM A: https://www.youtube.com/watch?v=qxzHlxgR61U"
      - "BPM B: https://www.youtube.com/watch?v=NaVFVKpFB_8"
      - "BPM C: https://www.youtube.com/watch?v=HoEhbDH4znQ"
      - "Modelado y Análisis de Procesos SoftExpert: https://www.youtube.com/watch?v=ErPBoIoKDrw"
      - "¿Qué es BPMN?: https://www.youtube.com/watch?v=x5k67iBzSYg"
      - "Presentamos Bizagi Modeler: https://www.youtube.com/watch?v=z7vVMAawlPk"
      - "Presentamos Bizagi Studio: https://www.youtube.com/watch?v=tORvGT7-1pQ"
      - "Demo detallado Bizagi BPM Suite: https://www.youtube.com/watch?v=kFEfh_6e48U"
      - "Bonita BPM 7 para desarrolladores: https://www.youtube.com/watch?v=r2oaeVI6zC8"
  - lecturas: ["Tema 4 BPMa.pdf", "Tema 4 BPMb.pdf", "Tema 4 BPMc.pdf", "Guia bpm final.pdf"]
---

# Unidad 4: BPM - Gestión de Procesos de Negocio

## Recursos Audiovisuales

- 🎬 [BPM A - Introducción a la Gestión de Procesos](https://www.youtube.com/watch?v=qxzHlxgR61U)
- 🎬 [BPM B - Metodología y Fundamentos](https://www.youtube.com/watch?v=NaVFVKpFB_8)
- 🎬 [BPM C - Operación y Tecnología](https://www.youtube.com/watch?v=HoEhbDH4znQ)
- 🎬 [Modelado y Análisis de Procesos SoftExpert](https://www.youtube.com/watch?v=ErPBoIoKDrw)
- 🎬 [¿Qué es BPMN? Explicación del Estándar](https://www.youtube.com/watch?v=x5k67iBzSYg)
- 🎬 [Presentamos Bizagi Modeler](https://www.youtube.com/watch?v=z7vVMAawlPk)
- 🎬 [Presentamos Bizagi Studio](https://www.youtube.com/watch?v=tORvGT7-1pQ)
- 🎬 [Demo Detallado Bizagi BPM Suite](https://www.youtube.com/watch?v=kFEfh_6e48U)
- 🎬 [Bonita BPM 7 para Desarrolladores](https://www.youtube.com/watch?v=r2oaeVI6zC8)

---

## Introducción y Objetivos

La **Gestión de Procesos de Negocio (BPM)** nace ante la necesidad organizacional de eliminar silos de información, integrar plataformas tecnológicas y coordinar eficazmente la interacción entre personas, sistemas transaccionales [[01-conceptualizacion/clase_unidad1#1-nivel-operativo-transaction-processing-systems-tps|TPS]], arquitecturas [[02-erp/clase_unidad2|ERP]] y relacionamiento [[03-crm-scm/clase_unidad3#1-crm-customer-relationship-management|CRM]].

### Objetivos de la Unidad

1. **Comprender la necesidad** fundamental de modelar y optimizar los procesos de negocio en la organización.
2. **Dominar la notación estándar BPMN** (*Business Process Model and Notation*) y sus elementos gráficos.
3. **Analizar el Ciclo de Vida de BPM** (Descubrimiento, Modelado, Despliegue, Ejecución, Monitoreo y Optimización).
4. **Diferenciar los componentes de una Suite BPMS** (*Business Process Management Suite*) frente a motores de *Workflow*.

---

## Índice de Contenidos

1. [Recursos Audiovisuales](#recursos-audiovisuales)
2. [Introducción y Objetivos](#introducción-y-objetivos)
3. [Fundamentos de BPM y Problemas Organizacionales](#fundamentos-de-bpm-y-problemas-organizacionales)
4. [¿Qué es un Proceso de Negocio?](#qué-es-un-proceso-de-negocio)
5. [Niveles de Análisis y Tipos de Procesos](#niveles-de-análisis-y-tipos-de-procesos)
6. [Capacidades, Alcance y Objetivos de BPM](#capacidades-alcance-y-objetivos-de-bpm)
7. [Ciclo de Vida y Vertientes de BPM](#ciclo-de-vida-y-vertientes-de-bpm)
8. [Arquitectura y Suites BPMS](#arquitectura-y-suites-bpms)
9. [Notación BPMN y Elementos Gráficos](#notación-bpmn-y-elementos-gráficos)
10. [Ejemplo Práctico: Solicitud de Vacaciones](#ejemplo-práctico-solicitud-de-vacaciones)
11. [Niveles de Madurez Organizacional en BPM](#niveles-de-madurez-organizacional-en-bpm)
12. [Glosario](#glosario)
13. [Conexión Práctica](#conexión-práctica)

---

## Fundamentos de BPM y Problemas Organizacionales

En las organizaciones tradicionales, la información suele encontrarse aislada en **silos de datos**. Para competir y crecer, las empresas requieren información consistente y real para:

- **Aprender del pasado:** Análisis histórico de datos.
- **Corregir el presente:** Monitoreo y control continuo.
- **Planificar el futuro:** Simulación y proyección estratégica.

> ⚠️ **Síntomas de Procesos Ineficientes:**
>
> - Costos excesivos y pérdidas financieras.
> - Retrasos operativos y carga burocrática alta.
> - Errores en la ejecución de estrategias.
> - Inconsistencia y fragmentación de la información.

### Definición y Enfoque de BPM

**BPM (Business Process Management)** es una disciplina de gestión y conjunto de métodos, tecnologías y herramientas cuyo enfoque está centrado en los procesos para **diseñar, representar, analizar, ejecutar y controlar** los flujos de trabajo organizacionales[^1].

![BPM Orquestador](recursos/imagenes/bpm-orquestador-procesos.png)
> *El BPM actúa como un orquestador central que conecta las reglas de negocio, los sistemas de TI y a los usuarios.*

![Componentes de BPM](recursos/imagenes/definicion-componentes-bpm.png)
> *BPM integra métodos, herramientas y tecnología centrados en el diseño y control de procesos.*

---

## ¿Qué es un Proceso de Negocio?

Un **Proceso de Negocio** es un conjunto de actividades secuenciales y relacionadas lógicamente que transforman insumos (entradas) en productos o servicios (salidas) para lograr un resultado de valor para el cliente o la organización.

> 📌 **Características Esenciales de un Proceso:**
>
> - **Valor Agregado:** Cada actividad debe aportar valor al cliente final o interno.
> - **Límites Claros:** Posee un evento de inicio y un evento de fin claramente definidos.
> - **Entradas y Salidas:** Transforma insumos en resultados cuantificables.
> - **Dueño del Proceso (*Process Owner*):** Responsable asignado del rendimiento del proceso.
> - **Medible y Comprensible:** Evaluado mediante Indicadores Clave de Desempeño (KPIs).

### Comparativa: La Empresa Sin BPM vs. Con BPM

| Criterio | Organización Sin BPM | Organización Con BPM |
| :--- | :--- | :--- |
| **Priorización** | Inconsistente, incertidumbre sobre qué hacer primero | Notificaciones automáticas y asignación por prioridades |
| **Información** | Dispersa en correos, papeles o archivos Excel aislados | Centralizada y entregada oportunamente según el rol |
| **Toma de Decisiones** | Lenta, basada en intuición u opinión personal | Basada en reglas de negocio estandarizadas y datos en vivo |
| **Productividad** | Estrés alto, retrabajos y retrasos frecuentes | Tiempos reducidos, menor esfuerzo y mayor control |

![Triada de Integración](recursos/imagenes/triada-integracion-bpm.png)
> *BPM integra transversalmente Procesos, Personas e Información.*

---

## Niveles de Análisis y Tipos de Procesos

Los procesos se descomponen jerárquicamente para facilitar su modelado y ejecución:

```mermaid
flowchart TD
    A["Nivel 0: Proceso Macro (ej. Aseguramiento de Vehículo)"] --> B1["Nivel 1: Subproceso A (Suscripción)"]
    A --> B2["Nivel 1: Subproceso B (Ajuste de Daños)"]
    B1 --> C1["Nivel 2: Actividad (Revisión de Vehículo)"]
    C1 --> D1["Nivel 3: Tarea (Recopilar datos del cliente)"]
```

![Jerarquía de Procesos](recursos/imagenes/niveles-jerarquia-procesos.png)
> *Descomposición multinivel: Proceso $\rightarrow$ Subproceso $\rightarrow$ Actividad $\rightarrow$ Tarea.*

### Clasificación de los Procesos de Negocio

1. **Estratégicos:** Vinculados a la alta dirección, visión a largo plazo y planificación.
2. **Operativos (Clave/Core):** Directamente alineados con la generación del producto o servicio que entrega valor al cliente.
3. **De Soporte:** Brindan apoyo a los procesos operativos (ej. Gestión de TI, RRHH).
4. **Críticos:** Procesos diferenciadores que generan la ventaja competitiva de la empresa.
5. **Explícitos:** Identificados, documentados y estandarizados formalmente.
6. **Tácitos:** Basados en el conocimiento no escrito y la experiencia del personal.

---

## Capacidades, Alcance y Objetivos de BPM

![Ambitos de Aplicación](recursos/imagenes/ambitos-aplicacion-bpm.png)
> *BPM aplica a todas las áreas funcionales: Finanzas, Operaciones, TI, RRHH, Ventas, Gobierno y Educación.*

![Desafíos de Procesos Tradicionales](recursos/imagenes/desafios-procesos-tradicionales.png)
> *Los procesos tradicionales sufren por tareas no estructuradas, falta de visibilidad y controles informales.*

![Orden y Eficiencia BPM](recursos/imagenes/orden-eficiencia-bpm.png)
> *BPM reemplaza el caos operacional por automatización, visibilidad en tiempo real y estandarización.*

### Las 3 Vertientes de BPM

$$\text{Solución de Negocio} = \text{BPM Estratégico (Filosofía)} + \text{BPM Analítico (Metodología)} + \text{BPM Operacional (Tecnología)}$$

- **BPM Estratégico (Filosofía):** Alineación de los procesos con los objetivos estratégicos del negocio.
- **BPM Analítico (Metodología):** Análisis, medición de KPIs (*Business Activity Monitoring* - BAM) y rediseño de procesos.
- **BPM Operacional (Tecnología):** Automatización del flujo de trabajo (*Workflow*), integración de sistemas y orquestación.

![Capacidades Esenciales](recursos/imagenes/capacidades-esenciales-bpm.png)
> *Las 12 capacidades esenciales de BPM abarcan desde el modelado hasta la gobernanza y la analítica.*

---

## Ciclo de Vida y Vertientes de BPM

El Ciclo de Vida de BPM representa la mejora continua iterativa de la organización:

```mermaid
graph TD
    Descubrimiento["1. Descubrimiento"] --> Modelado["2. Modelado"]
    Modelado --> Despliegue["3. Despliegue"]
    Despliegue --> Ejecucion["4. Ejecución"]
    Ejecucion --> Monitoreo["5. Monitoreo (BAM/BI)"]
    Monitoreo --> Optimizacion["6. Optimización"]
    Optimizacion --> Descubrimiento
```

![Ciclo de Vida BPM](recursos/imagenes/ciclo-de-vida-bpm.png)
> *Fases del Ciclo de Vida de BPM para la mejora continua de procesos.*

1. **Descubrimiento:** Relevamiento de procesos en su estado actual (*AS-IS*).
2. **Modelado:** Diseño del proceso propuesto (*TO-BE*) mediante notación BPMN.
3. **Despliegue:** Integración técnica con bases de datos, APIs y formularios.
4. **Ejecución:** Operación en tiempo real por parte de usuarios y motores de flujo.
5. **Monitoreo:** Supervisión continua mediante *Dashboards* e indicadores de desempeño (BAM).
6. **Optimización:** Ajuste de cuellos de botella y refinamiento de reglas de negocio.

![BPM Analítico](recursos/imagenes/bpm-analitico-bam.png)
> *BPM Analítico: Enfocado en Inteligencia de Negocios (BI), Monitoreo de Actividades (BAM) y Cuadro de Mando (BSC).*

![BPM Operacional](recursos/imagenes/bpm-operacional-orquestacion.png)
> *BPM Operacional: Ejecución, orquestación de servicios y generación de aplicaciones automatizadas.*

---

## Arquitectura y Suites BPMS

Una **BPMS (Business Process Management Suite)** es un entorno tecnológico integrado que incluye todas las herramientas necesarias para modelar, ejecutar, monitorear y administrar procesos de negocio.

### Mapa de Conceptos Clave

| Término | Definición / Rol |
| :--- | :--- |
| **BPM** | Disciplina y metodología de gestión orientada a procesos. |
| **BPMS** | Suite de software que automatiza y gestiona el ciclo de vida BPM. |
| **BPMN** | Notación gráfica estándar internacional para el modelado de procesos. |
| **Workflow** | Motor tecnológico que coordina el flujo de tareas entre usuarios y aplicaciones. |

![Mapa de Conceptos BPM BPMS BPMN](recursos/imagenes/mapa-conceptos-bpm-bpms-bpmn.png)
> *Relación entre demanda de negocio, solución tecnológica, BPMS y motor de Workflow.*

![Roles en BPMS](recursos/imagenes/roles-suite-bpms.png)
> *Interacción de roles en la suite BPMS: Analista de negocio, Ingeniero de TI y Participante.*

![Herramientas BPMS del Mercado](recursos/imagenes/herramientas-bpms-mercado.png)
> *Plataformas BPMS destacadas del mercado: Bizagi, Bonitasoft, Camunda, IBM BPMS, ProcessMaker, jBPM.*

---

## Notación BPMN y Elementos Gráficos

**BPMN (Business Process Model and Notation)** es el estándar gráfico global que cierra la brecha entre el diseño conceptual del negocio y su implementación técnica.

![Estándar Notación BPMN](recursos/imagenes/estandar-notacion-bpmn.png)
> *BPMN permite un entendimiento unificado entre los actores del negocio y el equipo de TI.*

### Categorías de Elementos en BPMN

![Elementos BPMN Objetos de Flujo](recursos/imagenes/elementos-bpmn-objetos-flujo.png)
> *1. Objetos de Flujo: Eventos (Inicio, Intermedio, Fin), Actividades y Compuertas (Gateways).*

![Elementos BPMN Conectores](recursos/imagenes/elementos-bpmn-conectores.png)
> *2. Objetos de Conexión: Líneas de Secuencia, Mensaje y Asociación.*

![Elementos BPMN Carriles Lanes](recursos/imagenes/elementos-bpmn-carriles-lanes.png)
> *3. Carriles de Enrutamiento (Pools y Lanes): Representan organizaciones, departamentos o roles.*

![Elementos BPMN Artefactos](recursos/imagenes/elementos-bpmn-artefactos.png)
> *4. Artefactos: Objetos de datos, Grupos y Anotaciones explicativas.*

---

## Ejemplo Práctico: Solicitud de Vacaciones

A continuación se ilustra el flujo de un proceso estándar de **Solicitud de Vacaciones**:

1. **Solicitud:** El empleado llena un formulario indicando la fecha de inicio y días de disfrute.
2. **Validación:** El supervisor analiza la solicitud y decide aprobarla o rechazarla.
3. **Notificación:** El sistema envía un correo automatizado con la decisión final al empleado.

> 💡 **Reglas del Proceso:**
>
> - La fecha de inicio debe ser posterior al día de la solicitud.
> - El número mínimo de días de disfrute es 1.

![Línea de Tiempo Proceso Demo](recursos/imagenes/linea-tiempo-proceso-demo.png)
> *Línea de tiempo y secuencia de interacciones entre Solicitante y Supervisor.*

![Ejemplo BPMN Solicitud](recursos/imagenes/ejemplo-bpmn-solicitud.png)
> *Paso 1: Evento de inicio y captura de datos del formulario.*

![Ejemplo BPMN Aprobación](recursos/imagenes/ejemplo-bpmn-aprobacion.png)
> *Paso 2: Asignación de tarea al rol de Supervisor.*

![Ejemplo BPMN Gateway](recursos/imagenes/ejemplo-bpmn-gateway.png)
> *Paso 3: Compuerta de decisión exclusiva (XOR) para Aprobado / Rechazado.*

![Ejemplo BPMN Finalización](recursos/imagenes/ejemplo-bpmn-finalizacion.png)
> *Paso 4: Envío de correo y evento de fin de proceso.*

---

## Niveles de Madurez Organizacional en BPM

Las empresas evolucionan a través de 5 niveles de madurez en la gestión de sus procesos:

1. **Inicial:** Actividades no estructuradas ni documentadas.
2. **Consciente:** Reconocimiento de la necesidad de visibilidad de los procesos.
3. **Definido:** Selección formal de metodología BPM y adquisición de BPMS.
4. **Gestionado:** Planificación de proyectos piloto y medición activa.
5. **Óptimo:** Mejora continua institucionalizada y alineación estratégica total.

---

## Glosario

- **BAM (#definicion):** Business Activity Monitoring (Monitoreo en tiempo real de los indicadores de actividad de los procesos).
- **BPA (#definicion):** Business Process Analysis (Herramientas para el modelado y análisis conceptual de procesos).
- **BPM (#definicion):** Business Process Management (Disciplina de gestión enfocada en el diseño, ejecución y control de procesos).
- **BPMN (#definicion):** Business Process Model and Notation (Estándar gráfico internacional para diagramar procesos).
- **BPMS (#definicion):** Business Process Management Suite (Software integral que automatiza y gestiona el ciclo de vida BPM).
- **Bizagi / Bonitasoft / Camunda (#herramienta):** Plataformas destacadas del mercado de suites BPMS.
- **Lane (#definicion):** Carril o subdivisión dentro de un Pool en BPMN que representa un rol o departamento.
- **Pool (#definicion):** Piscina o elemento BPMN que representa un participante principal o entidad organizacional.
- **Workflow (#definicion):** Motor tecnológico que ejecuta y distribuye las tareas del flujo de trabajo.

---

## Conexión Práctica

### Key Takeaways

- BPM transforma la gestión por departamentos aislados en una **gestión por procesos horizontales centrada en el cliente**.
- BPMN es el lenguaje gráfico universal indispensable para colaborar entre el área de Negocio y la dirección de TI.
- La automatización con BPMS reduce costos, elimina errores manuales y proporciona visibilidad del negocio en tiempo real.

### Recursos y Actividades de Repaso

- 🛠️ **Guía Práctica:** [Guia bpm final.pdf](recursos/Guia%20bpm%20final.pdf)
- 📹 **Modelado en Bizagi:** Revisa la sección [Recursos Audiovisuales](#recursos-audiovisuales) al inicio del documento para acceder a los videotutoriales de Bizagi y Bonita BPM.
- 🎴 **Repaso de Examen:** Visita las [Flashcards de Autoevaluación Unidad 4](repaso/flashcards_unidad4.md)

---
[^1]: Kendall & Kendall (2012). *Análisis y Diseño de Sistemas*. Pearson Educación.
