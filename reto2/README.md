# Reto 2: Aprendizaje supervisado con datos de gestión de residuos (GIRS 2024)

Proyecto del curso Aprendizaje Automático Inicial, PUCE (Ciencia de Datos).

Integrantes: Mateo Benites, Mateo Pastrano y Saul Casanova.

## De qué trata

Con los datos de la encuesta GIRS 2024 del INEC se intenta predecir si un cantón separa los residuos en la fuente (variable MSF) usando solo datos generales de gestión, como el tamaño del municipio, el barrido, la asistencia técnica y los equipos con los que cuenta.

## Decisiones sobre los datos

Se sacaron MR452 (recolección diferenciada) y MR217 (servicio de aprovechamiento) de las variables de entrada, porque dejaban ver o se acercaban demasiado a la respuesta y el modelo habría quedado con un resultado que no sirve.

## Modelo y resultados

El modelo final es una SVM. Se comparó contra una referencia que solo adivina según la proporción de cantones que separan.

| Métrica en prueba | SVM | Referencia |
|---|---|---|
| Precisión promedio | 0.58 | 0.27 |
| Área bajo la curva ROC | 0.66 | 0.50 |

La prueba tiene solo 45 cantones y 12 de ellos separan, por eso el resultado cambia bastante con pocos casos. En validación la precisión promedio estuvo entre 0.34 y 0.45, y creemos que esa cifra describe mejor lo que se puede esperar del modelo.

Según la importancia por permutación, SVM se apoya más en el tamaño del municipio (log_crr) y en la asistencia técnica. Las demás variables aportan poco.

## Contenido del repositorio

- `Reto2_GIRS_notebook.ipynb`: notebook con el análisis completo.
- `Informe_Reto2.pdf`: informe divulgativo.
- `datos/`: base usada en el análisis.

## Cómo ejecutarlo

1. Abrir el notebook en Jupyter o en Google Colab.
2. Ejecutar todas las celdas en orden (en Colab, Entorno de ejecución y luego Ejecutar todo).

Las librerías que usa son pandas, numpy, matplotlib y scikit-learn.
