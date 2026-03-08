# 🔧 Deep Learning Approaches for Predictive Maintenance

Proyecto de análisis y modelado de **mantenimiento predictivo** utilizando técnicas de **Machine Learning y Deep Learning** para anticipar fallos en maquinaria industrial a partir de datos operativos.

> ⚠️ **Estado del proyecto:** En desarrollo activo. Se encuentra en fase de experimentación y mejora continua de modelos y análisis.

---

## 📌 Descripción del Proyecto

El objetivo principal de este proyecto es **predecir fallos en máquinas industriales** mediante el análisis de datos operativos y sensores. Para ello se emplean técnicas de **análisis exploratorio de datos, procesamiento de variables y modelos de aprendizaje automático**.

La predicción temprana de fallos permite:

- Reducir costes de mantenimiento
- Evitar paradas inesperadas de producción
- Optimizar la planificación del mantenimiento
- Incrementar la vida útil de los equipos

Este trabajo se basa en un dataset de mantenimiento predictivo con **10.000 registros y múltiples variables operativas**.

---

## 🎯 Objetivo

Desarrollar un modelo capaz de **predecir la variable binaria `Machine failure`**, que indica si una máquina fallará o no.

El proyecto busca:

- Analizar y comprender el dataset
- Detectar patrones asociados a fallos
- Tratar el **desbalanceo de clases**
- Entrenar modelos predictivos
- Evaluar su rendimiento

---

## 📊 Dataset

El conjunto de datos contiene información operativa de máquinas industriales.

**Características principales:**

- 📦 **10,000 registros**
- 📈 **14 variables**
- ❌ **Sin valores nulos**
- ⚖️ **Dataset desbalanceado**

Solo aproximadamente **3.39 % de las observaciones corresponden a fallos de máquina**, lo que representa un reto importante para los modelos de clasificación.

### Variables incluidas

Entre las variables del dataset se encuentran:

- Tipo de producto
- Temperatura del aire
- Temperatura del proceso
- Velocidad de rotación
- Torque
- Desgaste de herramienta
- Diferentes tipos de fallo

Estas variables permiten analizar el comportamiento operativo de la máquina y detectar patrones que preceden a un fallo.

---

## 🔎 Análisis Exploratorio de Datos (EDA)

Durante esta fase se realizan:

- Análisis general del dataset (`shape`, `types`, `describe`)
- Verificación de valores nulos y duplicados
- Distribución de la variable objetivo
- Análisis de variables numéricas y categóricas
- Visualización mediante:
  - Histogramas
  - Boxplots
  - Gráficos de distribución

Este análisis permite entender mejor la estructura de los datos y detectar posibles problemas antes del modelado.

---

## 🧠 Modelado (en progreso)

Actualmente se están explorando distintos enfoques de modelado para la predicción de fallos, incluyendo:

- Modelos de **Machine Learning**
- Arquitecturas de **Deep Learning**
- Técnicas para tratar el **desbalanceo de clases**, como:
  - Reweighting
  - Oversampling
  - Métodos específicos para clasificación desbalanceada

El objetivo es comparar el rendimiento de distintos modelos y seleccionar el más adecuado para este problema.

---

## 📈 Evaluación de Modelos

Debido al desbalanceo del dataset, se priorizan métricas más informativas que la simple accuracy, como:

- **Precision**
- **Recall**
- **F1-score**
- **ROC-AUC**
- **Matriz de confusión**

Estas métricas permiten evaluar correctamente la capacidad del modelo para detectar fallos reales.

---

## 🛠️ Tecnologías Utilizadas

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Scikit-learn**
- **Deep Learning frameworks (en desarrollo)**

---


## 🚧 Estado del Proyecto

El proyecto se encuentra **en fase de implementación y mejora**.  
Actualmente se están desarrollando:

- Nuevos modelos predictivos
- Optimización de hiperparámetros
- Mejoras en el análisis exploratorio
- Técnicas avanzadas para datasets desbalanceados