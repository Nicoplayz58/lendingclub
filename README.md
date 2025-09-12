# 💳 Application Project - MultiLayer Perceptron - Lending Club

Este repositorio contiene el proyecto **Application Project - MultiLayer Perceptron (MLP)** aplicado al dataset de **Lending Club**.  
El objetivo es predecir si un préstamo otorgado por la plataforma resultará en **Default (1)** o será **pagado completamente (0)**.  

👉 **Acceso directo al libro (Jupyter Book):**  
[![Ver Jupyter Book](https://img.shields.io/badge/📖%20Ver%20Proyecto%20en%20Jupyter%20Book-blueviolet)](https://nicoplayz58.github.io/lendingclub/lendingclub.html)

---

## 🎯 Objetivo del Proyecto
El propósito de este trabajo es **construir un modelo predictivo** capaz de identificar el riesgo de incumplimiento en préstamos, utilizando técnicas de Machine Learning y Deep Learning.  

En particular:  
- Implementamos un **Multilayer Perceptron (MLP)** para la predicción.  
- Comparamos su desempeño frente a modelos construidos con **scikit-learn** y **PySpark**.  
- Usamos **LIME** para interpretar las predicciones y hacer el modelo más explicable.  

---

## 📊 Exploratory Data Analysis (EDA)
En esta sección realizamos un análisis detallado del dataset, incluyendo:  
- Carga y descripción inicial de los datos.  
- Identificación de valores nulos e inconsistencias.  
- Análisis de la distribución de la variable objetivo (Default vs Pagado).  
- Cálculo de correlaciones entre variables clave.  
- Visualizaciones con **histogramas y boxplots** para detectar patrones y outliers.  

Este EDA nos permite comprender la naturaleza de los datos y definir las transformaciones necesarias antes de entrenar los modelos.  

---

## 🔧 Tecnologías utilizadas
- **Python 3.10+**  
- **scikit-learn** (modelos clásicos de ML)  
- **PySpark** (procesamiento distribuido y MLlib)  
- **Keras / TensorFlow** (para el Multilayer Perceptron)  
- **pandas, numpy, matplotlib, seaborn** (EDA y análisis)  
- **LIME** (explicabilidad de los modelos)  
- **Jupyter Book** (documentación del proyecto)  
- **GitHub Pages** (despliegue del libro)  

---

## 📂 Estructura del repositorio
- `notebooks/` → Jupyter Notebooks con el análisis y los modelos.  
- `scripts/` → Código modular para preprocesamiento y entrenamiento.  
- `docs/` → Jupyter Book compilado para despliegue en GitHub Pages.  
- `_config.yml` y `_toc.yml` → Configuración del Jupyter Book.  
- `README.md` → Este archivo de presentación.  

---

## 🚀 Cómo visualizar el proyecto
El proyecto completo está disponible en GitHub Pages:  

👉 **[https://nicoplayz58.github.io/lendingclub/lendingclub.html](https://nicoplayz58.github.io/lendingclub/lendingclub.html)**  

Para verlo localmente:  

```bash
# Clona el repositorio
git clone https://github.com/nicoplayz58/lendingclub.git
cd lendingclub

# Construye el Jupyter Book
jupyter-book build .

# Visualiza el resultado
open _build/html/index.html
