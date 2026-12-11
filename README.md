# StyleReview: integración multimodal de imagen y texto

Sistema que entrena modelos independientes para imágenes (Fashion-MNIST) y
texto (IMDB Reviews), extrae sus representaciones internas y las fusiona en
un clasificador final.

> Proyecto académico: los datasets son independientes; la fusión es una
> simulación controlada con una etiqueta global sintética.

## Modelos
- **Imagen:** CNN (Conv2D + pooling) → vector de 128 dimensiones
- **Texto:** LSTM bidireccional y Transformer → vector de 64 dimensiones
- **Fusión:** concatenación (192 dim.) + MLP

## Resultados (F1 macro en prueba)
| Modelo | F1 |
|---|---|
| CNN (imagen) | 0.76 |
| LSTM (texto) | 0.81 |
| Transformer (texto) | 0.84 |
| Solo imagen (etiqueta global) | 0.48 |
| Solo texto (etiqueta global) | 0.51 |
| **Fusión multimodal** | **0.82** |

## Tecnologías
Python · TensorFlow/Keras · scikit-learn · pandas · matplotlib · seaborn

## Cómo ejecutarlo
Abrir el notebook en Google Colab y ejecutar todas las celdas. Los datos se
cargan automáticamente desde `tf.keras.datasets`.
