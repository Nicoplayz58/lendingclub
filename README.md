# 💳 Application Project - MultiLayer Perceptron - Lending Club

Este repositorio contiene el proyecto **Application Project - MultiLayer Perceptron (MLP)** aplicado al dataset de **Lending Club**.  
El objetivo es predecir si un préstamo otorgado por la plataforma resultará en **Default (1)** o será **pagado completamente (0)**.  

👉 **Acceso directo al libro (Jupyter Book):**  
[![Ver Jupyter Book](https://img.shields.io/badge/📖%20Ver%20Proyecto%20en%20Jupyter%20Book-blueviolet)](https://nicoplayz58.github.io/lendingclub/lendingclub.html)

---

## 🎯 Objetivo del Proyecto
- Construir un modelo de **Multilayer Perceptron (MLP)** para predecir el riesgo crediticio en préstamos.  
- Comparar su desempeño frente a modelos implementados con **scikit-learn** y **PySpark**.  
- Usar **LIME** para interpretar las predicciones y aumentar la explicabilidad.  

---

## 📊 Puntos Clave del Proyecto

### 1. Exploratory Data Analysis (EDA)
- Carga y descripción inicial del dataset.  
- Distribución de la variable objetivo (**default**).  
- Identificación de valores faltantes y variables con alta correlación.  
- Visualizaciones con histogramas y boxplots para comprender patrones y outliers.  

### 2. Identificación de Data Leakage
- Detección de variables con información que solo estaría disponible después de un default.  
- Eliminación de esas variables para evitar sesgos en el modelo.  

### 3. Limpieza y Preparación de Datos
- Eliminación de columnas con más del 90 % de valores nulos.  
- Imputación:  
  - Numéricas → con la mediana.  
  - Categóricas → con la moda.  
- Estandarización de variables numéricas para mejorar el entrenamiento.  

### 4. Modelos
- **Scikit-learn MLP:**  
  - Pipeline completo con preprocesamiento, encoding, scaling, reducción de dimensionalidad y balanceo de clases.  
  - Evaluación con métricas (Accuracy, Recall, Precision, F1, AUC) y matriz de confusión.  

- **PySpark MLP:**  
  - Pipeline adaptado a Spark con imputaciones, codificación y ensamblado de features.  
  - Definición de capas y entrenamiento distribuido.  
  - Evaluación sobre datos de prueba.  

### 5. Interpretabilidad con LIME
- Aplicación de **LIME** en casos específicos:  
  - Un préstamo mal clasificado en scikit-learn.  
  - Un préstamo correctamente clasificado en PySpark.  

### 6. Comparación de Modelos
- Métricas clave entre Scikit-learn y PySpark.  
- Trade-off entre precisión y recall.  
- Diferencias en tiempo de entrenamiento y escalabilidad.  

### 7. Conclusiones
- Reflexiones sobre el contexto del problema (importancia de predecir defaults).  
- Identificación de variables más útiles.  
- Limitaciones y oportunidades de mejora.  

---

## 🔧 Tecnologías utilizadas
- **Python 3.10+**  
- **scikit-learn**  
- **PySpark**  
- **Keras / TensorFlow**  
- **pandas, numpy, matplotlib, seaborn**  
- **LIME**  
- **Jupyter Book** (documentación)  
- **GitHub Pages** (despliegue)  

---

## 📂 Estructura del Repositorio
- `notebooks/` → Jupyter Notebooks con el análisis y los modelos.  
- `scripts/` → Código modular para preprocesamiento y entrenamiento.  
- `docs/` → Jupyter Book compilado.  
- `_config.yml` y `_toc.yml` → Configuración del libro.  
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
