# Detección de Grietas y Desgaste en Neumáticos (API REST)

Sistema automatizado para la detección de grietas y desgaste en neumáticos utilizando visión por computadora, *Transfer Learning* y una API REST desarrollada con **Python** y **FastAPI**. Proyecto desarrollado como tesis de Ingeniería en Sistemas Computacionales.

## Características principales

* **API REST con FastAPI:** Endpoint para recibir imágenes y ejecutar inferencia en tiempo real devolviendo la clase predicha y sus probabilidades.
* **Comparativa de modelos:** Evaluación de extracción de características con **VGG19** (`fc6` y `fc7`) y **DenseNet121**.
* **Pipeline de visión por computadora:** Preprocesamiento con CLAHE, morfología *black-hat*, binarización (Otsu/Canny), esqueletización y filtrado de contornos (`detectarGrieta5.py`).

## Comparativa de resultados (casos de prueba)

| Modelo | Caso 1: Defectuosa (`762.jpg`) | Caso 2: Buena (`708.jpg`) | Conclusión |
| :--- | :--- | :--- | :--- |
| **VGG19 (`fc6`)** | `97.3%` Defectuosa (Acierto) | `55.3%` Buena (Acierto) | Mejor equilibrio |
| **VGG19 (`fc7`)** | `90.1%` Defectuosa (Acierto) | `52.1%` Defectuosa (Falso positivo) | Sensible a ruido |
| **DenseNet121** | `80.2%` Defectuosa (Acierto) | `62.3%` Defectuosa (Falso positivo) | Menor precisión |

## Estructura del proyecto

* `main2.py` — Servidor principal FastAPI con los endpoints de predicción.
* `detectarGrieta5.py` — Script de visualización del pipeline morfológico y detección de contornos.
* `vectorCaracteristicas*.py` — Scripts de extracción de características (VGG19 `fc6`/`fc7` y DenseNet121).
* `*.pkl` — Modelos entrenados listos para inferencia.
* `ejemplos/` — Imágenes de muestra para probar el sistema localmente.

## Cómo ejecutarlo localmente

1. Clona el repositorio e instala las dependencias necesarias (`fastapi`, `uvicorn`, `opencv-python`, `numpy`, `scikit-image`, `matplotlib`, `scikit-learn`, etc.).
2. Inicia el servidor de la API:
   ```bash
   uvicorn main2:app --reload

## Autor
Gadiel P. - Ingeniero en sistemas computacionales

## Derechos y uso

© 2026 Gadiel P. Todos los derechos reservados.

Este repositorio se comparte únicamente con fines demostrativos y de portafolio. No se autoriza su copia, distribución, modificación ni uso comercial sin permiso previo por escrito del autor.
