---
unidad: 02
tema: "Sistemas de Planificación de Recursos Empresariales (ERP)"
tags: [parcial/parcial1]
fuentes:
  - video: 
      - "Clase ERP-A: https://www.youtube.com/watch?v=NWGa-Za7YqE"
      - "Clase ERP-B: https://www.youtube.com/watch?v=9RMOyD5g4mo"
      - "Clase ERP-C: https://www.youtube.com/watch?v=EU1WcZ7i0jU"
      - "8 pasos: https://www.youtube.com/watch?v=Y0jDvTM8rA8"
      - "Fundamentos: https://www.youtube.com/watch?v=bxhqTcU-EDI"
      - "Guía: https://www.youtube.com/watch?v=QAZLnrk_ruo"
  - lecturas: ["Tema 2 ERPa.pdf", "Tema 2 ERPb.pdf", "Tema 2 ERPc.pdf"]
---

# Unidad 2: Sistemas de Gestión Integrada (ERP)

## Recursos Audiovisuales

- 🎬 [Clase ERP-A](https://www.youtube.com/watch?v=NWGa-Za7YqE)
- 🎬 [Clase ERP-B](https://www.youtube.com/watch?v=9RMOyD5g4mo)
- 🎬 [Clase ERP-C](https://www.youtube.com/watch?v=EU1WcZ7i0jU)
- 🎬 [8 pasos para implementar un ERP con éxito](https://www.youtube.com/watch?v=Y0jDvTM8rA8)
- 🎬 [Fundamentos ERP](https://www.youtube.com/watch?v=bxhqTcU-EDI)
- 🎬 [Guía práctica](https://www.youtube.com/watch?v=QAZLnrk_ruo)

---

## Introducción y Objetivos

Análisis profundo sobre la integración de procesos de negocio, la eliminación de silos de información y la implementación estratégica de plataformas **ERP** en las organizaciones. Los sistemas ERP consolidan los flujos transaccionales del [[01-conceptualizacion/clase_unidad1#1-nivel-operativo-transaction-processing-systems-tps|TPS]] y habilitan la posterior gestión de procesos [[04-bpm/clase_unidad4|BPM]] y clientes [[03-crm-scm/clase_unidad3#1-crm-customer-relationship-management|CRM]].

### Objetivos de la Unidad

1. Comprender la arquitectura modular y centralizada de un ERP.
2. Analizar el problema de las islas de información y sistemas legados.
3. Evaluar los criterios de selección e implantación de un ERP (TCO, Go-Live).
4. Conectar los niveles organizacionales con el flujo transaccional integrado.

---

## Índice de Contenidos

1. [Recursos Audiovisuales](#recursos-audiovisuales)
2. [Introducción y Objetivos](#introducción-y-objetivos)
3. [Definición y Conceptos de ERP](#definición-y-conceptos-de-erp)
4. [El Desafío de la Fragmentación: Islas de Información](#el-desafío-de-la-fragmentación-islas-de-información)
5. [Arquitectura y Ecosistema de Aplicaciones Empresariales](#arquitectura-y-ecosistema-de-aplicaciones-empresariales)
6. [Selección e Implantación del Sistema](#selección-e-implantación-del-sistema)
7. [Niveles de Soporte y Objetivos de la Integración](#niveles-de-soporte-y-objetivos-de-la-integración)
8. [Características del Diseño Moderno y Apoyo a Decisiones](#características-del-diseño-moderno-y-apoyo-a-decisiones)
9. [Glosario](#glosario)
10. [Conexión Práctica](#conexión-práctica)

---

## Definición y Conceptos de ERP

Los sistemas **ERP** (*Enterprise Resource Planning*) son plataformas de software modulares diseñadas para integrar los procesos operativos y estratégicos de una empresa en una única base de datos centralizada. Se consideran el **sistema nervioso central** de la organización, permitiendo que la información fluya sin barreras entre departamentos.

![Definición visual de ERP](recursos/imagenes/ERP.png)
> *Definición visual de la estructura centralizada de un ERP conectando contabilidad, finanzas y operaciones.*

### Visión de la Empresa como un Todo

La implementación de un ERP busca la **transversalidad**. En lugar de gestionar departamentos como entes aislados, el sistema permite una visión holística donde cada transacción impacta en tiempo real a las áreas relacionadas (Contabilidad, Inventario, Ventas).

![Integración departamental](recursos/imagenes/Un-ERP-la-empresa-como-un-todo.png)
> *Representación de la integración departamental lograda mediante un ERP.*

---

## El Desafío de la Fragmentación: Islas de Información

Históricamente, las organizaciones operaban con sistemas independientes para cada función, lo que generaba graves ineficiencias.

### Problemas de los Sistemas Legados

- **Islas de Información:** Bases de datos aisladas que obligan a la duplicación de tareas.
- **Redundancia e Inconsistencia:** Datos divergentes entre departamentos (ej. un cliente con dos direcciones distintas en ventas y cobranzas).
- **Falta de Integridad:** Dificultad para obtener reportes consolidados fiables.

> ⚠️ **Advertencia Operativa:**
> Trabajar con islas de información incrementa exponencialmente los costos operativos y retrasa la toma de decisiones estratégicas.

![Problema de las islas de información](recursos/imagenes/islas-de-informacion.png)
> *El problema de los sistemas aislados antes de la adopción de un ERP.*

---

## Arquitectura y Ecosistema de Aplicaciones Empresariales

Para una gestión eficiente, el ERP se articula con otros sistemas especializados para cubrir todo el flujo de valor.

### Arquitectura Modular Centralizada

El ERP se basa en módulos (Finanzas, RRHH, Producción) que comparten una **Base de Datos Única**. Esto garantiza que un dato se registre una sola vez y sea accesible por todos.

![Módulos compartiendo base de datos](recursos/imagenes/arquitectura-modular-erp.png)
> *Módulos funcionales compartiendo una base de datos centralizada.*

### Desglose de Aplicaciones Críticas

1. **ERP (Back-Office):** Gestión interna (Contabilidad, Logística).
2. **SCM (Supply Chain Management):** Gestión de la cadena de suministro, enlazada con la [[03-crm-scm/clase_unidad3#2-scm-supply-chain-management|Unidad 3 (SCM)]].
3. **CRM (Customer Relationship Management):** Gestión del cliente y fuerza de ventas, enlazada con la [[03-crm-scm/clase_unidad3#1-crm-customer-relationship-management|Unidad 3 (CRM)]].

![Desglose técnico de submódulos](recursos/imagenes/estructura-modular-detallada.png)
> *Desglose técnico de los submódulos que componen las aplicaciones empresariales.*

---

## Selección e Implantación del Sistema

Adoptar un ERP no es un cambio de software, sino una **transformación organizacional**.

### Factores para el Cambio

Las empresas migran a un ERP debido a:

- Obsolescencia tecnológica de sistemas legados.
- Crecimiento acelerado que supera la gestión manual.
- Necesidad de competitividad y reportes en tiempo real.

![Factores para migrar a ERP](recursos/imagenes/motivos-cambio-sistema.png)
> *Factores críticos que impulsan a una organización a migrar hacia un sistema ERP.*

### Matriz de Selección

La elección del proveedor debe basarse en un análisis de **Costo Total de Propiedad (TCO)**, encaje funcional con la industria y la solvencia del proveedor.

![Matriz de selección de proveedor](recursos/imagenes/criterios-seleccion-erp.png)
> *Matriz de selección para evaluar proveedores y soluciones ERP.*

### Ciclo de Vida de la Implantación

El proceso es secuencial y requiere metodologías rigurosas para asegurar el éxito.

1. **Análisis y Planificación.**
2. **Diseño y Configuración.**
3. **Migración de Datos.**
4. **Capacitación y Pruebas.**
5. **Puesta en Marcha (Go-Live).**

![Ciclo de vida de implantación](recursos/imagenes/fases-implantacion-erp.png)
> *Fases del ciclo de vida de implantación, desde el análisis hasta el Go-Live.*

---

## Niveles de Soporte y Objetivos de la Integración

El ERP debe dar soporte a toda la pirámide organizacional vista en la [[01-conceptualizacion/clase_unidad1#niveles-organizacionales-y-la-pirámide-de-los-si|Unidad 1]].

### Conexión de Niveles Organizacionales

- **Operativo ([[01-conceptualizacion/clase_unidad1#1-nivel-operativo-transaction-processing-systems-tps|TPS]]):** Registro de transacciones diarias.
- **Táctico (MIS/DSS):** Control y supervisión departamental.
- **Estratégico (EIS/ESS):** Toma de decisiones a largo plazo y visión de negocio.

![Conexión de niveles organizativos](recursos/imagenes/interaccion-niveles-erp.png)
> *Conexión de los niveles estratégico, táctico y operativo dentro del flujo del ERP.*

### Flujo de Procesos Integrados

La integración asegura que el flujo de información siga el proceso de negocio de forma natural.

![Flujo de procesos integrados](recursos/imagenes/Ejemplo-del-flujo-de-un-ERP.png)
> *Ejemplo del flujo de información en procesos de negocio integrados.*

---

## Características del Diseño Moderno y Apoyo a Decisiones

### Flexibilidad y Adaptabilidad

Los ERP modernos permiten la **parametrización**, ajustando el sistema a las reglas de negocio específicas sin necesidad de alterar el código fuente.

![Características técnicas](recursos/imagenes/Caracteristicas.png)
> *Características técnicas fundamentales de un sistema ERP moderno.*

![Parametrización y flexibilidad](recursos/imagenes/adaptabilidad-sistema-erp.png)
> *Adaptabilidad del sistema mediante parametrización y configuración flexible.*

### Inteligencia de Negocios (BI)

El ERP actúa como la fuente de datos para sistemas de apoyo a decisiones (**DSS**) y tableros de control (**Dashboards**).

![ERP alimentando DSS](recursos/imagenes/sistemas-apoyo-decisiones-erp.png)
> *El ERP como fuente de datos para Sistemas de Apoyo a las Decisiones (DSS).*

![Tablero BI con métricas](recursos/imagenes/dashboard-bi-erp.png)
> *Tablero de Inteligencia de Negocios (BI) con métricas extraídas del ERP.*

---

## Glosario

- **Back-Office (#definicion):** Procesos internos de la empresa que no tienen contacto directo con el cliente.
- **ERP (#definicion):** Enterprise Resource Planning (Planificación de Recursos Empresariales).
- **Go-Live (#definicion):** Momento en que el sistema ERP entra en operación real de producción.
- **Modularidad (#definicion):** Propiedad de un sistema que permite separar sus funcionalidades en componentes independientes.
- **Odoo / SAP / Oracle (#herramienta):** Principales suites de software ERP del mercado internacional.
- **Parametrización (#definicion):** Configuración de variables del ERP adaptadas al modelo del cliente sin programar código.
- **TCO (#definicion):** Total Cost of Ownership (Estimación financiera de costos directos e indirectos).

---

## Conexión Práctica

### Key Takeaways

1. **Integración Transversal:** El ERP elimina las islas de información mediante una base de datos unificada.
2. **Transformación Cultural:** La implantación de un ERP es un proyecto de cambio organizacional, no solo de TI.
3. **Visión Holística:** Conecta los niveles operativo, táctico y estratégico en tiempo real.

### Recursos y Actividades de Repaso

- 🛠️ **Laboratorio:** [Laboratorio 1 - Instalando ERP](actividades/Laboratorio_1_Instalando_ERP.md)
- 🎴 **Repaso de Examen:** Visita las [Flashcards de Autoevaluación Unidad 2](repaso/flashcards_unidad2.md)
