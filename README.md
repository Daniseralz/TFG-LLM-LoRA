# TFG - Optimización de Large Language Models para la realización de tareas con LoRA

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Daniseralz/TFG-LLM-LoRA/blob/main/LLM_y_LoRA.ipynb)
![Python](https://img.shields.io/badge/Python-3-blue)
![License: MIT (code)](https://img.shields.io/badge/license-MIT%20(code)-green)

📄 **Memoria publicada en RUA** (repositorio institucional de la Universidad de Alicante): https://hdl.handle.net/10045/159031

> **English summary.** Bachelor's thesis in Mathematics (University of Alicante, 2025). It studies how to adapt a Large Language Model (Flan-T5 base) to a binary classification task with **LoRA** (Low-Rank Adaptation), without retraining all its parameters, and compares it with five classical ML models (logistic regression, decision tree, random forest, XGBoost and a neural network) on the public UCI *Bank Marketing* dataset, using temporal cross-validation. Code in Python (scikit-learn, XGBoost, Optuna, PyTorch, Hugging Face Transformers, PEFT); all training was run on CPU.

Este repositorio contiene mi Trabajo de Fin de Grado (TFG) para el Grado en Matemáticas en la Universidad de Alicante.  
El proyecto explora la **optimización de Large Language Models (LLMs)** mediante la técnica **LoRA (Low-Rank Adaptation)**, comparando su eficiencia y adaptabilidad frente a modelos de Machine Learning tradicionales en tareas de predicción.

---

## Contenido del repositorio

- **DatosBancos.xlsx** → Dataset utilizado en el caso práctico del TFG.  
- **Generar Archivos .txt.ipynb** → Notebook para generar archivos `.txt` a partir del Excel, necesarios para subir los datos a Google Colab y trabajar con el LLM y LoRA.  
- **Gráficas y Ejemplos.ipynb** → Notebook con gráficas y ejemplos visuales incluidos en la memoria del TFG.  
- **LLM_y_LoRA.ipynb** → Implementación del modelo LLM y su adaptación mediante LoRA: configuración, entrenamiento y evaluación.  
- **Modelos Clásicos de Machine Learning.ipynb** → Implementación de modelos de Machine Learning tradicionales (Regresión Logística, Árboles de Decisión, Random Forest, XGBoost y Redes Neuronales).
- **Optimización de LLM para la realización de tareas.pdf** → Documento PDF del TFG.
- **Presentación TFG.pdf** → Presentación utilizada el día de la defensa del TFG.
- **README.md** → Este archivo.

---

## Objetivos del TFG
1. Estudiar los fundamentos matemáticos de los LLMs.  
2. Implementar la técnica **LoRA** para optimizar modelos de lenguaje en tareas específicas.  
3. Comparar el rendimiento frente a algoritmos clásicos de Machine Learning.  
4. Analizar la eficiencia y adaptabilidad de cada enfoque.

---

## Datos

`DatosBancos.xlsx` es el conjunto de datos público **Bank Marketing** (campañas de marketing telefónico de un banco portugués; 41.188 registros), en una versión derivada: columnas renombradas a nombres descriptivos en inglés y columna `order` (mes cronológico) añadida, por lo que no es una copia literal del original de UCI. El análisis usa los 16.349 registros de 2009-2010. El objetivo es predecir si el cliente contrata un depósito a plazo (`y`).

> Moro, S., Rita, P. y Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306 (licencia CC BY 4.0).
>
> Moro, S., Cortez, P. y Rita, P. (2014). A data-driven approach to predict the success of bank telemarketing. *Decision Support Systems*, 62, 22-31.

---

## Metodología

- **Validación cruzada temporal** en 3 splits temporales, cada uno con train / validation / test, respetando el orden cronológico de los datos.
- **Modelos clásicos:** versión base y versión ajustada con búsqueda de hiperparámetros (Optuna / GridSearchCV). Para test se elige, en cada modelo, la versión con mejor F1-Score en validación.
- **LLM:** `google/flan-t5-base` en modo inferencia (sin ajuste) frente al mismo modelo ajustado con **LoRA** (PEFT; `r = 16`, `lora_alpha = 32`).
- **Métricas:** accuracy, precision, recall, F1-Score y balanced accuracy.

---

## Resultados (conjunto de test, media de los 3 splits temporales)

![Precision y recall en test de los modelos clásicos, el LLM base y el LLM con LoRA](figures/precision_recall_test.png)

| Modelo | Precision | Recall |
|---|---|---|
| Regresión logística (ajustada) | 0,668 | 0,591 |
| Árbol de decisión (ajustado) | 0,668 | 0,763 |
| Random Forest (ajustado) | 0,638 | 0,696 |
| XGBoost (ajustado) | 0,697 | 0,674 |
| Red neuronal (base) | 0,731 | 0,607 |
| Flan-T5 base (sin ajuste) | 0,000 | 0,000 |
| **Flan-T5 + LoRA** | 0,304 | **0,780** |

- Los modelos clásicos ofrecen un rendimiento sólido y equilibrado tras el ajuste (salvo la red neuronal, donde se usa la versión base).
- El LLM sin adaptar apenas predice la clase positiva.
- Con LoRA, el LLM pasa a detectar cerca del 78 % de los casos positivos (recall 0,78), aunque con una precisión (0,30) muy inferior a la de los modelos clásicos. Todo ello entrenando solo en CPU.

El análisis completo está en la memoria (PDF en este repositorio y en RUA).

---

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
```

Orden recomendado de los notebooks:

1. **Generar Archivos .txt.ipynb**: crea los ficheros `.txt` por partición a partir de `DatosBancos.xlsx`.
2. **Modelos Clásicos de Machine Learning.ipynb**: entrena y evalúa los cinco modelos clásicos.
3. **LLM_y_LoRA.ipynb**: evalúa Flan-T5 base y lo ajusta con LoRA. Está pensado para **Google Colab** y monta Google Drive (`/content/drive/MyDrive/Colab Notebooks`), donde deben estar los ficheros `.txt`.
4. **Gráficas y Ejemplos.ipynb**: genera las figuras de la memoria.

---

## Cómo citar

Serrano Alzamora, D. (2025). *Optimización de Large Language Models para la realización de tareas*. Trabajo de Fin de Grado, Grado en Matemáticas, Universidad de Alicante. https://hdl.handle.net/10045/159031

---

## Licencia

El código (notebooks) se publica con licencia [MIT](LICENSE). La memoria y la presentación en PDF son propiedad intelectual del autor; la memoria también está disponible en RUA con la licencia indicada allí. El conjunto de datos pertenece a sus autores (licencia CC BY 4.0, ver **Datos**).
