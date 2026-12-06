# De Cero a Preentrenado: Evaluación Comparativa de Arquitecturas Sequence-to-Sequence en Traducción Automática Neuronal (EN → ES)

**Tecnológico de Monterrey — Procesamiento de Lenguaje Natural (TC3009C.601)**  
**Concentración en Inteligencia Artificial Avanzada para la Ciencia de Datos**

**Integrantes:**
* Ariana Espinoza López (`A01645270`)
* Daniela Herrera García (`A00838702`)

**Profesor:** Alfredo Esquivel Jaramillo

---

## Descripción del Proyecto

Este repositorio contiene la implementación, entrenamiento y evaluación comparativa de cuatro arquitecturas de aprendizaje profundo para la tarea de Traducción Automática Neuronal (NMT) de Inglés a Español ($\text{EN} \rightarrow \text{ES}$):

1. **Modelo A (BiLSTM + Atención Dinámica):** Arquitectura recurrente bidireccional entrenada desde cero con atención de producto punto.
2. **Modelo B (Transformer Compacto):** Arquitectura Transformer entrenada desde cero con capacidad reducida ($d_{\text{model}}=128$, $4$ cabezas, $2$ capas).
3. **Modelo C (Transformer Base):** Arquitectura Transformer clásica (*"Attention Is All You Need"*) entrenada desde cero ($d_{\text{model}}=512$, $8$ cabezas, $6$ capas).
4. **Modelo D (Transfer Learning / Fine-Tuning):** Ajuste fino sobre un modelo preentrenado a gran escala para traducción $\text{EN} \rightarrow \text{ES}$.

---
## Hallazgos Clave
* **Salto de Calidad vs. Costo:** Escalar la arquitectura mejora sustancialmente la fluidez semántica (+9.90 BLEU), pero duplica el costo computacional y triplica la latencia por oración.
* **Sobreajuste (*Overfitting*) Controlado:** El **Modelo B** converge de forma estable hasta la época 20 (`val_loss = 3.2560`), mientras que el **Modelo C** memoriza el dataset (29,130 pares) tras la época 7 (`val_loss = 2.5331`), siendo rescatado eficazmente por *Early Stopping* en la época 12.
* **Límite en Secuencias Largas:** Entrenar desde cero con datos acotados limita severamente la traducción en párrafos complejos (>18 palabras) en ambos modelos, justificando la necesidad de *Transfer Learning*.

## Instrucciones de Reproducción

### 1. Requisitos del Entorno
* Python 3.9+
* GPU con soporte CUDA recomendada (ej. NVIDIA T4 / P100 en Google Colab o Kaggle).
* Instalación de dependencias:
  ```bash
  git clone <URL_DE_TU_REPOSITORIO>
  cd <NOMBRE_DEL_REPOSITORIO>
  pip install -r requirements.txt
