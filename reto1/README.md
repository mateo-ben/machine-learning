# Reto 2 · Predicción de la separación en la fuente en la gestión municipal de residuos sólidos del Ecuador

Proyecto de **aprendizaje supervisado** (SVM) para predecir si un GAD municipal del Ecuador tiene separación en la fuente a partir de datos generales de su gestión de residuos.

**Equipo:** Mateo Benites, Mateo Pastrano, Saul Casanova
**Curso:** Aprendizaje Automático Inicial, PUCE, Periodo 2026-2

## Pregunta

¿Se puede anticipar si un cantón separa los residuos en la fuente usando solo datos generales de gestión, como el tamaño del municipio, el barrido, la asistencia técnica y la forma de gestionar el servicio?

## Fuente de los datos

**Fuente:** INEC – AME, *Estadística de Información Ambiental Económica en GAD Municipales: Gestión de Residuos Sólidos*, sección "Gestión Integral de Residuos Sólidos" del portal oficial: https://www.ecuadorencifras.gob.ec/gad-municipales/

- **Edición:** 2024
- **Archivo original:** `BDD_GIRS_2024_VF.csv` (221 filas × 213 columnas)
- **Fecha de descarga:** 09/11/2026

El archivo de datos de este repositorio **no es la base original**. Es una tabla derivada con el objetivo y las características calculadas a partir del original. Se dejaron fuera MR452 (recolección diferenciada) y MR217 (servicio de aprovechamiento) porque revelan o se acercan demasiado a la respuesta.

## Estructura

```
reto2/
├── datos/
│   └── BDD_GIRS_2024_VF.csv
├── Informe_Reto2.docx
├── README.md
└── Reto2_GIRS_notebook.ipynb
```

| Archivo | Contenido |
|---|---|
| `BDD_GIRS_2024_VF.csv` | Base preparada para el modelo (descrita abajo) |
| `Reto2_GIRS_notebook.ipynb` | Notebook: preparación, validación, SVM, evaluación en prueba, curvas ROC y de precisión-recall, e importancia por permutación |
| `Informe_Reto2.docx` | Informe del reto |

## Datos

221 filas (una por cantón). Está separado por comas, en UTF-8 y con decimales con punto.

| Columna | Tipo | Descripción |
|---|---|---|
| `MSF` | Objetivo | ¿Tiene separación en la fuente? (0 = no, 1 = sí) |
| `log_crr` | Característica | Residuos recolectados al mes, en escala logarítmica (`log de t/mes`) |
| `cob_barrido` | Característica | Calles barridas sobre calles que deberían barrerse (`proporción`) |
| `ppc` | Característica | Residuos que genera cada habitante urbano al día (`kg/hab/día`) |
| `asistencia_tecnica` | Característica | Recibió asistencia técnica de otras entidades en los últimos tres años (`sí / no`) |
| `gestion_directa` | Característica | El servicio lo presta una dependencia del municipio (`sí / no`) |
| `balanza` | Característica | Tiene balanza en el sitio de disposición final (`sí / no`) |

## Cómo cargar los datos

```python
import pandas as pd

URL = "[https://raw.githubusercontent.com/mateo-ben/machine-learning/main/reto2/datos/BDD_GIRS_2024_VF.csv](https://raw.githubusercontent.com/mateo-ben/machine-learning/main/reto2/datos/BDD_GIRS_2024_VF.csv)"
df = pd.read_csv(URL)
```

## Resultados

El modelo final es una SVM (umbral 0.27), comparada contra una referencia. La prueba tiene 45 cantones y 12 de ellos separan.

| Métrica en prueba | SVM (umbral 0.27) | Referencia |
|---|---|---|
| Accuracy | 0.56 | 0.73 |
| Precision | 0.33 | 0.00 |
| Recall | 0.67 | 0.00 |
| F1 | 0.44 | 0.00 |
| Área bajo la curva ROC | 0.66 | 0.50 |
| Precisión promedio | 0.58 | 0.27 |

En validación la precisión promedio estuvo entre 0.34 y 0.45, y esa cifra describe mejor lo que se puede esperar del modelo, porque con solo 12 casos positivos el resultado en prueba cambia mucho. Según la importancia por permutación, SVM se apoya más en `log_crr` y en `asistencia_tecnica`, y las demás variables aportan poco. El detalle está en el notebook y en el informe.

> Análisis con fines académicos. Los resultados no son una clasificación oficial de municipios.
