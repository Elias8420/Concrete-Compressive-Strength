# Concrete-Compressive-Strength

# Predicción de Resistencia del Concreto — Regresión con Descenso de Gradiente

Modelo de regresión que predice la **resistencia a la compresión del concreto (MPa)** a partir de su composición química y edad, con análisis exploratorio de datos (EDA) completo.

## Descripción del problema

El concreto es el material de construcción más usado en el mundo, y su resistencia depende de múltiples variables: cantidad de cemento, agua, aditivos y tiempo de curado. Este proyecto aplica regresión con descenso de gradiente para predecir esa resistencia a partir de 8 características físicas.

## Dataset

[Concrete Compressive Strength Dataset (UCI)](https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength) — 1030 muestras.

| Variable | Descripción |
|----------|-------------|
| Cement | Cemento (kg/m³) |
| Blast | Escoria de alto horno (kg/m³) |
| FlyAsh | Ceniza volante (kg/m³) |
| Water | Agua (kg/m³) |
| Superplasticizer | Superplastificante (kg/m³) |
| CoarseAgg | Agregado grueso (kg/m³) |
| FineAgg | Agregado fino (kg/m³) |
| Age | Edad del concreto (días) |
| **Strength** | **Resistencia a la compresión (MPa) — variable objetivo** |

## Análisis Exploratorio (EDA)

- **Mapa de correlación (Pearson)**: identifica que `Cement` y `Superplasticizer` tienen correlación positiva con la resistencia, mientras que `Water` tiene correlación negativa
- **Boxplot por edad**: confirma que la resistencia aumenta con el tiempo de curado
- **Pairplot**: visualiza relaciones no lineales entre variables clave
- **Diagrama de regresión Cement vs Strength**: confirma tendencia positiva

## Pipeline del modelo

1. Limpieza y deduplicación de datos
2. Normalización de features
3. División 70/30 (entrenamiento/prueba)
4. Entrenamiento con descenso de gradiente
5. Evaluación con MSE y R²

## Tecnologías

- Python 3
- NumPy / Pandas
- Matplotlib / Seaborn
- Scikit-learn (métricas)
- OpenPyXL (lectura de datos)
