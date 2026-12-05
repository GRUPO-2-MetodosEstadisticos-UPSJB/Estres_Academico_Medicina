# Planteamiento y metodología

## Tema
Estrés académico y bienestar en estudiantes de último año de medicina.

## Pregunta de análisis
¿Cómo se distribuyen los niveles de estrés percibido y subjetivo en los estudiantes participantes, y qué patrones se observan según variables demográficas disponibles?

## Objetivo general
Describir los niveles de estrés percibido y subjetivo en los estudiantes de último año de medicina incluidos en la base pública de Lane et al. (2020).

## Objetivos específicos
1. Describir edad y variables demográficas disponibles.
2. Resumir las puntuaciones PSS y SSS.
3. Clasificar PSS y SSS en las categorías utilizadas por el artículo original.
4. Explorar la correlación entre PSS y SSS.
5. Describir las respuestas abiertas sobre factores estresantes, reacciones y afrontamiento.

## Diseño y población
Análisis secundario de un estudio transversal de métodos mixtos. El estudio original incluyó 161 estudiantes de último año de medicina de University College Dublin, Irlanda.

## Preparación de datos
Se conserva una copia intacta de los archivos de Dryad. En la copia analítica se normalizan nombres de columnas y se transforman los códigos de ausencia `-999` y el total PSS erróneo `-2980` en valores ausentes (`NA`). No se eliminan filas completas.

## Plan estadístico
- Descriptivo: media, desviación estándar, mediana, rango intercuartílico, frecuencias y porcentajes.
- Comparación exploratoria: pruebas no paramétricas según el tipo de variable y distribución.
- Asociación: correlación de Spearman entre PSS y SSS.
- Cualitativo: lectura y codificación temática descriptiva de respuestas abiertas. Las categorías finales deben revisarse manualmente; las búsquedas de palabras no sustituyen el análisis temático riguroso del artículo.

## Limitaciones
El conjunto de datos corresponde a una sola universidad y a estudiantes de último año. Hay valores ausentes y códigos sin diccionario completo. El archivo no proporciona una explicación suficiente para reconstruir el cálculo de PSS a partir de ítems; por ello se conserva el total registrado válido. Los resultados no son representativos de estudiantes peruanos ni de todos los ciclos de medicina.
