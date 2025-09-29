# CONTEXTO

El algoritmo central seleccionado para potenciar nuestro sistema de recomendación de créditos electivos es el **k-Vecinos Más Cercanos (k-Nearest Neighbors)**, conocido como k-NN.

**k-NN** es un algoritmo de clasificación (o regresión) no paramétrico que se basa en la proximidad. Es un método de aprendizaje perezoso (Lazy Learning), ya que no construye un modelo general durante la fase de entrenamiento, sino que simplemente almacena todos los datos disponibles.

Su principio operativo es relativamente simple, cuando se presenta un nuevo punto de datos (en nuestro caso, un estudiante que busca electivas), el algoritmo busca los k puntos de datos más cercanos (los k estudiantes más similares) en el conjunto de entrenamiento.

La predicción para el nuevo punto de datos se basa en la clase o valor de la mayoría de esos k vecinos. La "cercanía" se mide típicamente utilizando métricas de distancia como la Distancia Euclideana.

<img width="215" height="197" alt="image" src="https://github.com/user-attachments/assets/e83c2adf-c9c5-4dc8-afe3-e0ba5e93bc63" />


### COMPLEJIDAD ALGORÍTMICA

**Temporal:** _O(n⋅d)_

La complejidad durante la predicción es lineal. Requiere calcular la distancia del nuevo estudiante a todos los n estudiantes existentes en el d-espacio de características (notas, afinidad).

**Espacial:** _O(n⋅d)_

El algoritmo debe almacenar en memoria todo el conjunto de datos de entrenamiento (n estudiantes con d características) para poder realizar cualquier predicción futura.

***

# ¿QUÉ HAGO CON ESTE ALGORITMO Y DÓNDE SE CLASIFICA?

k-NN se clasifica principalmente como un Algoritmo de Búsqueda por Similitud o Algoritmo Basado en Instancias. Sin embargo, su complejidad temporal de **O(n⋅d)** durante la predicción (al tener que evaluar cada punto en el dataset) lo sitúa metodológicamente más cerca de un enfoque de Fuerza Bruta. Ahora, formalmente, k-NN pertenece a las siguientes categorías:

* **Algoritmo Basado en Instancias (Instance-Based Learning):** No genera un modelo explícito a partir de los datos de entrenamiento, sino que utiliza directamente los datos almacenados para cada nueva predicción. Esto lo diferencia de modelos como la regresión lineal o árboles de decisión.

* **Aprendizaje Perezoso (Lazy Learning):** El entrenamiento es casi nulo (solo almacenar los datos). Todo el costo computacional se traslada al momento de la consulta (predicción).

* **Algoritmo de Machine Learning:** Se utiliza tanto para tareas de clasificación (predecir la clase de un estudiante) como de regresión (predecir una calificación o valor de afinidad).

***

# ¿CÓMO LO APLICO AL PROYECTO?

### Recordemos...

Nuestro proyecto es un Sistema de Recomendación Inteligente diseñado para guiar a los estudiantes en la selección de sus créditos electivos, minimizando el riesgo de elecciones que no se ajusten a su perfil. En la fase inicial, se establecieron las estructuras de datos para almacenar los perfiles de estudiantes (incluyendo notas en clases similares) y el catálogo de electivas. Por eso el algoritmo k-NN es el núcleo de nuestro sistema de recomendación al implementar un filtro colaborativo basado en el usuario.

Representación del Estudiante (Vector de Características): Cada estudiante en nuestra base de datos (y el nuevo estudiante) se representa como un vector en un espacio d-dimensional. Estas d características incluyen:

### Mecánica de Aplicación:

**1. Representación del Estudiante (Vector de Características):** Cada estudiante en nuestra base de datos (y el nuevo estudiante) se representa como un vector en un espacio d-dimensional. Estas d características incluyen:

> Variables Duras: Notas o rendimientos en asignaturas obligatorias relacionadas, o pre-requisitos. (e.g., Matemáticas para electivas de > Finanzas, Estructuras de Datos para electivas de Algoritmos).

> Variables Blandas: Puntuaciones de afinidad obtenidas a través de un cuestionario (e.g., Interés por el trabajo en equipo, tolerancia al riesgo).

**2. Cálculo de Similitud:** Cuando un estudiante nuevo solicita una recomendación, el algoritmo calcula la distancia euclideana entre el vector de ese nuevo estudiante y todos los demás estudiantes de la base de datos.

**3. Identificación de Vecinos:** Se seleccionan los k estudiantes con la menor distancia (es decir, los más similares) al estudiante objetivo.

**4. Generación de Recomendación:** El sistema analiza las electivas que esos k estudiantes eligieron y les fue bien (obtuvieron una nota alta o una buena valoración) y recomienda las electivas más frecuentes entre ese grupo.

### ¿por qué esta?
Elegimos k-NN por tres razones principales:

* Simplicidad y Robustez: Es un algoritmo sencillo de implementar y muy efectivo en la identificación de patrones de similitud, lo que se traduce directamente en recomendaciones personalizadas y explicables.

* No Paramétrico: Nos permite trabajar con una combinación de datos discretos (notas) y continuos (puntuaciones de afinidad) sin hacer suposiciones sobre la distribución de los datos.

* Base Colaborativa: Su enfoque inherente es colaborativo ("Si estudiantes como tú eligieron X, probablemente te guste X"), lo que aprovecha la sabiduría de la comunidad estudiantil.