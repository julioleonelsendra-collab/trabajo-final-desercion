# Trabajo Final Integrador - Predicción de deserción estudiantil

Este repositorio contiene el desarrollo del trabajo final integrador centrado en la **predicción de riesgo de deserción estudiantil** y la **segmentación de perfiles académicos** mediante técnicas de aprendizaje automático.
Se usara como guia para el Informe Final. 

## Objetivo

Construir un modelo de clasificación que permita estimar el riesgo de deserción estudiantil a partir de variables académicas, personales y socioeconómicas, y complementar el análisis con técnicas de clustering para identificar perfiles de estudiantes.

## Contenido del repositorio

```text
.
├── data/
│   └── data.csv
├── notebooks/
│   └── trabajo_final_desercion.ipynb
├── outputs/
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset

Se utiliza el dataset **Predict Students’ Dropout and Academic Success**, con variables demográficas, académicas y socioeconómicas asociadas a la permanencia estudiantil.

En el análisis original, el dataset contiene:

- **4424 registros**
- **37 columnas**
- variable objetivo original: `Target`

Distribución inicial de `Target`:

- `Graduate`: 2209
- `Dropout`: 1421
- `Enrolled`: 794

Para el modelado supervisado, se excluyen los casos `Enrolled` y se redefine el problema como clasificación binaria:

- `1` = `Dropout`
- `0` = `Graduate`

## Metodología

El trabajo sigue una lógica general inspirada en **CRISP-DM**:

1. comprensión del problema
2. comprensión e inspección del dataset
3. preparación de datos
4. modelado supervisado
5. comparación de algoritmos
6. clustering para segmentación
7. interpretación de resultados

## Modelos evaluados

Se compararon dos algoritmos de clasificación:

- **Regresión Logística**
- **Random Forest**

### Resultados comparativos

| Modelo | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Regresión Logística | 0.9421 | 0.9321 | 0.9190 | 0.9255 | 0.9733 |
| Random Forest | 0.9284 | 0.9394 | 0.8732 | 0.9051 | 0.9724 |

### Modelo final elegido

Se seleccionó **Regresión Logística** como modelo final, ya que mostró mejor desempeño global en:

- accuracy
- recall
- F1-score
- ROC-AUC

Esta elección resulta adecuada para el problema planteado, ya que interesa detectar la mayor cantidad posible de estudiantes en riesgo de abandono sin perder equilibrio general en el desempeño.

## Clustering

Como complemento del análisis supervisado, se aplicó **K-Means** para segmentar la población estudiantil.

Se evaluaron distintos valores de `k` entre 2 y 6, utilizando:

- método del codo
- índice de silhouette

Se seleccionó **k = 3**, ya que presentó el mejor valor de silhouette dentro de los casos probados.

### Resumen de clusters

| Cluster | Cantidad | Tasa de deserción |
|---|---:|---:|
| 2 | 786 | 0.9033 |
| 1 | 243 | 0.2840 |
| 0 | 2601 | 0.2468 |

### Interpretación general

- **Cluster 2:** grupo de mayor riesgo de deserción, con rendimiento académico muy bajo y peores indicadores económicos relativos.
- **Cluster 1:** estudiantes de mayor edad promedio, con buen rendimiento académico, pero con una tasa de deserción intermedia.
- **Cluster 0:** perfil más estable, con menor tasa de deserción, mejor situación económica relativa y buen desempeño académico.

## Principales hallazgos

- Es posible construir un modelo predictivo con muy buen desempeño para estimar riesgo de deserción.
- La **Regresión Logística** resultó más conveniente que Random Forest en este caso.
- El clustering aportó una segunda capa de análisis, permitiendo distinguir perfiles de estudiantes y no solo clasificar riesgo individual.
- Los resultados pueden ser útiles para orientar estrategias de tutoría, seguimiento académico y apoyo económico focalizado.

## Requisitos

Instalar dependencias con:

```bash
pip install -r requirements.txt
```

## Cómo ejecutar el proyecto

1. Clonar el repositorio.
2. Crear y activar un entorno virtual.
3. Instalar dependencias.
4. Verificar que el dataset esté disponible en la carpeta `data/`.
5. Abrir el notebook y ejecutar las celdas en orden.

## Autoría

Trabajo realizado para la entrega final integradora de la diplomatura en Ciencia de Datos - UTN
Alumno Julio Leonel Sendra
