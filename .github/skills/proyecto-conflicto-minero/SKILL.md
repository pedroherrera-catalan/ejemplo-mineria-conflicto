---
name: proyecto-conflicto-minero
description: "Use when: analyzing mining-related social conflict in Peru, organizing project evidence, reviewing literature, or turning messy field data into a reproducible research workflow."
---

# Proyecto: conflicto minero y canon en el Perú

## Propósito

Este skill ayuda a trabajar un proyecto de investigación sobre minería, renta y conflictividad social en el Perú. Su objetivo es convertir un conjunto de fuentes desordenadas y datos heterogéneos en un flujo de trabajo reproducible, rigurosamente documentado y metodológicamente explícito.

## Flujo recomendado

### 1. Definir la pregunta de investigación

Comenzar por distinguir claramente entre dos tipos de preguntas:

- Pregunta de cantidad: ¿hay menos conflicto donde hay más renta o producción minera?
- Pregunta de contenido: ¿de qué se queja la gente y cómo cambia la naturaleza de las demandas?

Si la evidencia disponible no permite responder una pregunta con una métrica simple, no forzar un diseño cuantitativo sin antes identificar la variable cualitativa central.

### 2. Identificar y verificar fuentes

Revisar la carpeta de datos y documentar cada fuente con:

- qué contiene,
- qué tipo de variable aporta,
- cómo se obtuvo,
- si es reproducible,
- y si requiere transformaciones o limpieza.

Criterio de calidad:

- Las fuentes deben ser verificables.
- No se asume que un archivo descargado es útil sin abrirlo.
- Cualquier dependencia de un portal web o archivo externo debe quedar documentada.

### 3. Separar el corpus principal del contexto

Cuando hay fuentes de distinta naturaleza, distinguir entre:

- datos que permiten medir el fenómeno,
- datos que permiten contextualizarlo,
- y datos narrativos que describen el contenido del conflicto.

En este proyecto, la Defensoría aporta el corpus central porque incluye la descripción narrativa de cada conflicto. El resto sirve para situar y explicar el contexto.

### 4. Definir la estrategia analítica antes de pasar a la inferencia

Antes de afirmar resultados, decidir si el problema requiere:

- análisis cuantitativo de series y producción,
- análisis cualitativo de textos narrativos,
- clasificación temática de demandas,
- o combinación de ambos.

Cuando un caso exige lectura y codificación de contenido, la clasificación debe ser tratada como una decisión metodológica y no como una limpieza trivial.

### 5. Hacer explícitas las limitaciones de los indicadores

Si una variable proxy es necesaria, declararla como tal y discutir sus riesgos:

- desfasaje temporal,
- ruido por precios internacionales,
- composición geográfica,
- problemas de observación,
- y sustitución de una medida teóricamente deseada por otra más accesible.

Regla de oro: no ocultar la imperfección del indicador; documentarla y justificarla.

### 6. Construir una base de trabajo reproducible

Para cualquier dato o archivo descargado, mantener una estructura clara:

- fuentes originales sin modificar,
- scripts o procedimientos de descarga,
- transformaciones documentadas,
- archivos intermedios claramente nombrados.

Si un proceso depende de un portal cambiante, dejar comentarios en el script para anotar los cambios de estructura o bloqueos.

### 7. Organizar la literatura como evidencia, no como lista ornamental

La bibliografía debe revisarse antes de ser usada. No basta con acumular referencias; cada entrada debe responder:

- ¿es relevante para la pregunta?
- ¿apoya, contradice o matiza la hipótesis?
- ¿es una fuente primaria o una interpretación secundaria?
- ¿está correctamente citada?

Si una referencia parece sospechosa, no se usa hasta verificarse.

### 8. Codificar demandas y validar la clasificación

Cuando se construya una taxonomía de conflictos, se debe:

- definir categorías de partida,
- leer una muestra para ajustar las definiciones,
- revisar errores de clasificación,
- y contrastar los totales con lo que los propios reportes dicen.

La validación no es opcional: si no se mide el error, la clasificación es débil.

### 9. Elaborar el análisis final con un criterio de evidencia

El análisis debe sostenerse en:

- claridad conceptual,
- transparencia metodológica,
- límites declarados,
- y evidencia empírica contrastable.

La investigación no se fortalece ocultando los puntos de tensión; se fortalece mostrando cómo se manejan.

## Decisiones de ramificación

- Si la fuente es cuantitativa y comparable: usar series temporales, mapas o paneles.
- Si la fuente es narrativa: extraer contenido, clasificar y codificar.
- Si el indicador ideal no está disponible: elegir una proxy y especificar sus límites.
- Si la bibliografía está incompleta o sospechosa: no citarla como válida hasta revisarla.
- Si la clasificación no se valida: volver a la lectura, ajustar categorías y repetir la prueba.

## Criterios de terminación

El trabajo está listo para avanzar cuando:

- la pregunta de investigación está formulada sin ambigüedad,
- las fuentes están identificadas y verificadas,
- la base de datos o corpus está organizada,
- la clasificación o variable de interés está bien definida,
- los límites metodológicos están declarados,
- y la evidencia disponible se puede conectar con la hipótesis sin ocultar supuestos.

## Patrón de trabajo útil para este proyecto

En este proyecto concreto, el flujo realista es:

1. revisar fuentes descargadas,
2. distinguir el corpus principal,
3. convertir los reportes a una base trabajable,
4. categorizar las demandas,
5. validar la clasificación,
6. mezclar esa evidencia con producción, empleo y canon,
7. y solo entonces escribir la interpretación.

## Sugerencias de uso

Este skill sirve para prompts como:

- "Ayúdame a organizar la evidencia del proyecto sobre conflicto minero en Perú."
- "Revisa la bibliografía y separa lo que es relevante para el argumento de canon vs territorio."
- "Diseña un flujo para convertir los reportes de conflicto en una base de trabajo reproducible."
- "Haz una clasificación preliminar de demandas en agua, tierra, empleo y renta."
- "Evalúa si el diseño empírico usa indicadores adecuados o solo proxies débiles."

## Relación con otros customizations

Si el proyecto crece, este skill puede dar pie a:

- un prompt más específico para extracción de textos,
- una instrucción de proyecto para revisión de bibliografía,
- o un agente especializado para limpieza y codificación de datos.
