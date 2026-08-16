# Especificación: Estándar de Resumen Temático Visual (Markdown a PDF)

**Estado:** Pendiente de Aprobación
**Fecha:** 2026-06-07

## 1. Propósito
Transformar clases audiovisuales y recursos de lectura en documentos Markdown estructurados por temas, optimizados para exportación a PDF y estudio eficiente.

## 2. Estructura del Documento (.md)

### A. Metadatos (YAML)
Cabecera técnica para identificar la unidad y fuentes.
```yaml
unidad: 0X
tema: "Título de la Unidad"
fuentes:
  - video: "URL o Título"
  - lecturas: ["archivo1.pdf", "archivo2.pdf"]
```

### B. Introducción, Objetivos e Índice
- Breve párrafo sobre qué se aprenderá.
- **Índice de Contenidos**: Enlaces ancla a los bloques temáticos del archivo.

### C. Bloques Temáticos (Núcleo)
Reorganización del contenido por conceptos, no por tiempo.
- **Título de Tema (`##`)**: Nombre del concepto.
- **Captura Visual**: Imagen clave del video o recurso.
  - Ruta: `recursos/imagenes/nombre-descriptivo.png`
- **Explicación Narrativa**: Texto en prosa con **negritas** para términos clave.
- **Comentario del Profesor (`>`)**: Citas textuales o aclaraciones importantes mencionadas en el audio.

### D. Glosario y Definiciones (`###`)
Espacio dedicado a términos técnicos encontrados.

### E. Resumen de Cierre y Conexión Práctica
- **Key Takeaways**: Lista de puntos vitales.
- **Vínculo a Actividad**: Enlace a la tarea de la unidad.

## 3. Guía de Formato
- **Jerarquía**: `#` solo para el título principal. `##` para temas. `###` para subtemas.
- **Separadores**: Usar `---` para separar temas principales (facilita saltos de página en PDF).
- **Listas**: Usar `-` para viñetas y `1.` para procesos secuenciales.
- **Rutas de Archivos**: Siempre usar rutas relativas consistentes (ej. `recursos/archivo.pdf`).

## 4. Criterios de Éxito
- El documento debe ser autosuficiente (no requiere ver el video para entender el concepto).
- Las imágenes deben estar correctamente vinculadas.
- La estructura debe ser idéntica en todas las unidades.
