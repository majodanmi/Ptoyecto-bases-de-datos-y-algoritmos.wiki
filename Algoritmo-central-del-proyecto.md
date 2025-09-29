# CONTEXTO

El algoritmo central seleccionado para potenciar nuestro sistema de recomendación de créditos electivos es el **k-Vecinos Más Cercanos (k-Nearest Neighbors)**, conocido como k-NN.

**k-NN** es un algoritmo de clasificación (o regresión) no paramétrico que se basa en la proximidad. Es un método de aprendizaje perezoso (Lazy Learning), ya que no construye un modelo general durante la fase de entrenamiento, sino que simplemente almacena todos los datos disponibles.

Su principio operativo es relativamente simple, cuando se presenta un nuevo punto de datos (en nuestro caso, un estudiante que busca electivas), el algoritmo busca los k puntos de datos más cercanos (los k estudiantes más similares) en el conjunto de entrenamiento.

La predicción para el nuevo punto de datos se basa en la clase o valor de la mayoría de esos k vecinos. La "cercanía" se mide típicamente utilizando métricas de distancia como la Distancia Euclideana.

<img width="215" height="197" alt="image" src="https://github.com/user-attachments/assets/e83c2adf-c9c5-4dc8-afe3-e0ba5e93bc63" />


***


### COMPLEJIDAD ALGORÍTMICA

**Temporal:** _O(n⋅d)_ 
La complejidad durante la predicción es lineal. Requiere calcular la distancia del nuevo estudiante a todos los n estudiantes existentes en el d-espacio de características (notas, afinidad).



***


