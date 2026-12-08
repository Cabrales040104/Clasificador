# Clasificador de Imágenes con Transfer Learning (MobileNetV2)

Este repositorio contiene un proyecto desarrollado en Google Colab para clasificar objetos de la vida cotidiana utilizando técnicas de **Transfer Learning** (Aprendizaje por Transferencia) con la arquitectura preentrenada **MobileNetV2** en TensorFlow/Keras.

## 📋 Descripción del Proyecto
El objetivo de este proyecto es construir un modelo de visión por computadora capaz de reconocer con alta precisión tres tipos de objetos a partir de un conjunto reducido de imágenes tomadas bajo diferentes condiciones.

### Clases Seleccionadas
El clasificador está entrenado para distinguir entre las siguientes categorías:
1.  **Cepillo de dientes**
2.  **Lentes**
3.  **Termo**

---

## 📊 Estructura del Dataset
El dataset consta de un total de **90 imágenes** organizadas de la siguiente manera:
*   **Entrenamiento (80%):** 72 imágenes (utilizadas para ajustar los pesos de la capa de salida).
*   **Validación (20%):** 18 imágenes (utilizadas para evaluar el rendimiento durante el entrenamiento).

Estructura de directorios esperada:
```text
Clases/
├── Cepillo de dientes/
├── Lentes/
└── Termo/
```

---

## 🛠️ Tecnologías y Librerías Utilizadas
*   **Python 3**
*   **TensorFlow / Keras** (construcción y entrenamiento del modelo)
*   **MobileNetV2** (red neuronal convolucional preentrenada en ImageNet)
*   **Matplotlib / Seaborn** (visualización de métricas y gráficos de rendimiento)
*   **Scikit-Learn** (generación de la matriz de confusión)

---

## 🚀 Arquitectura del Modelo
Se aplicó Aprendizaje por Transferencia congelando los pesos de la red base para mantener las características generales ya aprendidas en ImageNet, y agregando capas personalizadas al final:

1.  **Capa de Reescalado (Rescaling):** Normalización de píxeles al rango `[-1, 1]`.
2.  **Base (MobileNetV2):** Extractor de características convolucionales (sin la capa densa superior, `include_top=False`).
3.  **GlobalAveragePooling2D:** Reducción de las dimensiones espaciales mediante promedio global.
4.  **Capa Densa de Salida:** Capa con activación *Softmax* para predecir la probabilidad de las 3 clases.

El modelo fue compilado con el optimizador **Adam** y la función de pérdida **Sparse Categorical Crossentropy**.

---

## 📈 Resultados Obtenidos
*   **Exactitud en Entrenamiento:** 100%
*   **Exactitud en Validación:** 100%
*   **Épocas de Entrenamiento:** 8 épocas (con convergencia completa a partir de la época 3).

### Matriz de Confusión
La evaluación final en el conjunto de prueba/validación demostró un comportamiento excelente con cero clasificaciones erróneas sobre el conjunto de validación:
*   **Cepillo de dientes:** 10/10 clasificados correctamente.
*   **Lentes:** 2/2 clasificados correctamente.
*   **Termo:** 6/6 clasificados correctamente.

---

## 📸 Pruebas con Imágenes Nuevas
El sistema incluye una sección interactiva para subir un archivo comprimido (`.zip`) o imágenes individuales para predecir objetos nuevos que nunca vio el modelo, mostrando la clase detectada junto con el porcentaje de confianza.

## Link de las imágenes
https://drive.google.com/drive/folders/1H_H1th83WPMK_bbNeCPhL6QebMWyy71D
* Dataset viene 90 imágenes para el entrenamiento
* Dataset2 viene  las 15 imágenes para pruebas 
