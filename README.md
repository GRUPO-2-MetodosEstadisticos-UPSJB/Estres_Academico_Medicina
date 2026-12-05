# Estrés académico en estudiantes de medicina

Proyecto académico reproducible con **RStudio, Quarto y GitHub**, basado en la base pública del estudio de Lane et al. (2020), realizado con estudiantes de último año de medicina de University College Dublin, Irlanda.

## Fuente de datos
Lane A, McGrath J, Cleary E, Guerandel A, Malone KM. *Worried, weary and worn out: mixed-method study of stress and well-being in final-year medical students*. BMJ Open. 2020;10(12):e040245. https://doi.org/10.1136/bmjopen-2020-040245

Repositorio de datos: https://doi.org/10.5061/dryad.2jm63xskj

Los archivos originales se conservan sin modificaciones en `data_original/`. La versión normalizada para el análisis está en `data/datos_estres_limpios.csv`.

## Población y diseño
El estudio original incluyó 161 de 235 estudiantes de último año de medicina de University College Dublin (tasa de respuesta 69%). Se trata de una encuesta transversal con componentes cuantitativos y cualitativos. Los datos no corresponden a estudiantes de una universidad peruana.

## Variables principales
- PSS: 10 ítems y puntuación total registrada.
- SSS: autovaloración de estrés de 0 a 10.
- Edad, género codificado y condición GEM.
- Respuestas abiertas sobre factores estresantes, reacciones y estrategias de afrontamiento.

Consultar `diccionario_datos/diccionario_variables.csv` antes de analizar o recodificar variables.

## Advertencias de calidad de datos
1. En el Excel, `-999` aparece como código de dato ausente en edad, GEM y tres ítems PSS de un participante. En el CSV limpio se reemplazó por `NA`.
2. El total PSS de ese participante aparece como `-2980`, un artefacto de la suma de los valores `-999`; se reemplazó por `NA`. Se mantienen los 161 registros, pero hay 160 puntuaciones PSS válidas.
3. La variable de género contiene códigos `1`, `2` y un valor `N`. Como el archivo entregado no contiene un diccionario de esos códigos, el proyecto conserva los valores originales sin asignarles etiquetas no verificadas.
4. `Batch` tampoco tiene una definición en el archivo; no se interpretará sin información adicional.
5. No se recalcula la puntuación PSS a partir de los ítems: el total registrado del Excel coincide con la suma simple de los ítems en los registros completos, pero el archivo por sí solo no aclara el proceso de puntuación de los ítems positivos. Se conserva el total original válido y se documenta esta limitación.

## Categorías de interpretación usadas en el artículo
- PSS: bajo 0–13; moderado 14–26; alto 27–40.
- SSS: bajo 0–3; moderado 4–6; alto 7–10.

Estas categorías se reproducen para describir el conjunto de datos del estudio original; no constituyen un diagnóstico clínico.

## Estructura
- `data_original/`: archivos originales de Dryad.
- `data/`: datos normalizados para análisis.
- `diccionario_datos/`: diccionario de variables.
- `documents/`: planteamiento, metodología y referencias.
- `figures/`: gráficos generados.
- `scripts/`: análisis Quarto.
- `README.md`: guía del proyecto.

## Requisitos
Instalar R, RStudio y Quarto:
- R: https://cran.r-project.org/
- RStudio: https://posit.co/download/rstudio-desktop/
- Quarto: https://quarto.org/docs/get-started/

Paquetes R:
```r
install.packages(c("tidyverse", "readxl", "janitor", "broom", "knitr", "stringr"))
```

## Ejecutar
1. Abrir `Estres_Academico_Medicina.Rproj` en RStudio.
2. Abrir `scripts/analisis_estres.qmd`.
3. Pulsar **Render**.
4. El documento HTML presentará tablas, gráficos y pruebas exploratorias.

También puede ejecutarse desde la terminal en la raíz del proyecto:
```bash
quarto render scripts/analisis_estres.qmd
```

## Ética y privacidad
La base es pública y se describe como anónima en el cuestionario original. No intentar identificar participantes ni combinar estos datos con fuentes externas para reidentificarlos. Respetar los términos de uso y la cita de la fuente original.

## Alcance
Este proyecto es un análisis educativo secundario de datos publicados. Los resultados describen la muestra irlandesa del estudio original y no deben generalizarse a todos los estudiantes de medicina ni interpretarse como relaciones causales.
