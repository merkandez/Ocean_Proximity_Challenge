# 🏠 Ocean Proximity Prediction - AISaturdays Challenge

Este proyecto forma parte de los retos de **AISaturdays** (Edición Deep Learning). El objetivo es construir un modelo de Red Neuronal capaz de clasificar viviendas según su proximidad al océano basándose en variables socioeconómicas y geográficas.

## 🚀 Resumen del Proyecto
Se ha desarrollado un modelo de aprendizaje supervisado utilizando **TensorFlow/Keras** que ha logrado una **precisión final del 88.13%**.

### 📊 El Dataset
El conjunto de datos contiene información sobre el censo de California, incluyendo variables como:
*   Coordenadas geográficas (Latitud/Longitud).
*   Edad media de las viviendas.
*   Precio medio de la vivienda.
*   Ingresos medios de los hogares.
*   **Variable objetivo:** Proximidad al océano (5 categorías).

## 🛠️ Proceso de Implementación

### 1. Limpieza y Análisis (EDA)
- Tratamiento de valores nulos en `total_bedrooms`.
- Análisis de sesgos y correlaciones.
- Ingeniería de características: creación de nuevas variables como `rooms_per_household` y `bedrooms_per_room`.

### 2. Preprocesamiento
- **One-Hot Encoding:** Transformación de la variable categórica `ocean_proximity` en columnas binarias.
- **Feature Scaling:** Normalización de todos los datos mediante `MinMaxScaler` para facilitar el aprendizaje de la red neuronal.

### 3. Arquitectura de la Red Neuronal
Tras varias pruebas, la arquitectura ganadora fue un modelo **Secuencial** con:
- **Capa de entrada:** 128 neuronas (ReLU).
- **Capas ocultas:** 64 y 32 neuronas (ReLU).
- **Capa de salida:** 5 neuronas (Softmax) para clasificación multiclase.
- **Optimizador:** Adam.
- **Función de pérdida:** Categorical Crossentropy.

### 4. Optimización (Fine-tuning)
Se implementaron técnicas avanzadas para mejorar el rendimiento:
- **EarlyStopping:** Para evitar el sobreajuste (overfitting), el entrenamiento se detiene automáticamente cuando el error de validación deja de mejorar.
- **Ajuste de Hiperparámetros:** Se experimentó con la profundidad de la red y el número de neuronas, pasando de un 77% inicial a un **88.13%** definitivo.

## 📈 Resultados
- **Precisión (Accuracy):** 88.13%
- **Pérdida (Loss):** 0.2999
El modelo demuestra una gran capacidad de generalización al seguir las curvas de entrenamiento y validación de forma estable.

---
*Proyecto realizado como parte del curso de Deep Learning de AISaturdays.*