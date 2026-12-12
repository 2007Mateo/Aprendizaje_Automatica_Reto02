# Reto 02: Separación de residuos en la fuente

Proyecto de Aprendizaje Automático Inicial (PUCE). Usamos la base GIRS 2024 del INEC para explorar si, a partir de sus características de gestión de residuos, podemos predecir si un municipio ecuatoriano **reporta** separación en la fuente.

## Proceso

1. Revisamos los datos de 221 municipios, definimos la variable objetivo y excluimos las columnas que revelaban directamente la respuesta.
2. Comparamos KNN, SVM y árboles de decisión con una referencia simple que siempre predice la clase mayoritaria. Usamos validación cruzada de cinco pliegues dentro del conjunto de entrenamiento.
3. Ajustamos el árbol para reducir el sobreajuste y evaluamos el modelo final con 45 municipios reservados para la prueba.

El análisis usa datos de 2024 y se refiere a lo que reportan los municipios, no a una verificación de sus prácticas.

## Notebooks

[Hito 1](01_hito1/) · [Hito 2](02_hito2/) · [Hito 3](03_hito3/) · [Abrir notebook final en Colab](https://colab.research.google.com/github/2007Mateo/Aprendizaje_Automatica_Reto02/blob/main/04_entrega_final/Reto02_Colab_Final.ipynb)

**Integrantes:** Isabel Paguay, Mateo Vera y Martín Andrade.
