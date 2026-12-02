# LRPD3-analisis-regresion
Análisis de la relación entre las horas de práctica de R y los puntajes de estadística mediante regresión lineal.

# Descripción del proyecto
El presente trabajo analiza la relación entre las horas dedicadas a practicar R y los puntajes obtenidos en una evaluación de estadística, utilizando una base de datos simulada.
Se aplicó un modelo de regresión lineal simple para estudiar la relación entre ambas variables y evaluar el comportamiento de los resultados.

# Objetivo
Analizar la relación entre las horas de práctica de R y los puntajes obtenidos en estadística mediante herramientas estadísticas y un modelo de regresión lineal.

# Datos utilizados
La base de datos contiene 11 registros y tres variables: identificador, horas de práctica y puntaje. Se identificó un dato faltante en la variable puntaje, por lo que el análisis del modelo se realizó con 10 registros completos.

Resultados principales
- Intercepto del modelo: 10.60.
- Coeficiente de horas: 0.8545.
- Coeficiente de determinación (R²): 0.8847.
- R² ajustado: 0.8702.
- Valor p: 0.0000508.

Los resultados muestran una relación lineal positiva y estadísticamente significativa entre las horas de práctica y los puntajes obtenidos.

# Archivos del repositorio
- "datos/practica.csv": base de datos utilizada.
- "informe_LRPD3.Rmd": documento reproducible con el análisis.
- "informe_LRPD3.pdf": informe final en PDF.

# Reproducibilidad
Para reproducir el análisis, se debe descargar o clonar este repositorio, abrir el archivo "informe_LRPD3.Rmd" en RStudio y ejecutar la opción Knit para generar nuevamente el informe.

# Consideraciones
Los datos utilizados son simulados y los resultados corresponden a una muestra pequeña, por lo que deben interpretarse con cautela.
