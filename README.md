# Framework de Ciencia de Datos en Python

Este documento describe la estructura y funcionalidad de un framework en Python para **Análisis Exploratorio de Datos (EDA)**, **aprendizaje no supervisado**, **aprendizaje supervisado** y **modelos de regresión**.

El framework ofrece una solución integral de ciencia de datos, desde la exploración inicial de los datos hasta la evaluación y comparación de modelos. Está diseñado de manera modular, utilizando clases con responsabilidades específicas, facilitando su mantenimiento, reutilización y ampliación.

---

## 1. Estructura General del Código

El código se divide en cuatro componentes principales:

1. **Análisis Exploratorio de Datos (EDA)**
2. **Aprendizaje No Supervisado**
3. **Aprendizaje Supervisado**
4. **Regresión**

Cada componente se implementa como una clase independiente, algunas de ellas heredan funcionalidades comunes.

---

## 2. Análisis Exploratorio de Datos (Clase `analisisEDA`)

### 2.1 Carga de Datos
Parámetros:

- `path`: ruta del archivo
- `num`: indicador del tipo de separador

Dependiendo de `num`, el CSV se carga con diferentes separadores y formatos decimales. El método es privado para evitar uso indebido externo.

### 2.2 Exploración Inicial
Métodos para:

- Identificar tipo de dato de cada variable
- Calcular estadísticas básicas (media, mediana, desviación estándar, etc.)
- Listar valores únicos en variables categóricas
- Detectar valores faltantes por columna

### 2.3 Limpieza de Datos
Métodos para:

- Eliminar duplicados
- Eliminar valores nulos
- Eliminar columnas irrelevantes
- Renombrar columnas para mantener consistencia

### 2.4 Transformación de Variables
Métodos para:

- Extraer variables numéricas
- Codificar variables categóricas en dummies (one-hot)
- Evitar multicolinealidad eliminando la primera categoría dummy

### 2.5 Visualización
Soporta:

- Histogramas
- Boxplots
- Gráficos de densidad
- Matrices de correlación
- Diagramas de dispersión (pairplots)
- Mapas de calor

---

## 3. Análisis de Componentes Principales (Clase `ACPmain`)

### 3.1 Objetivo
- Reducir la cantidad de variables
- Conservar la mayor información posible
- Facilitar visualización en espacios de menor dimensión

### 3.2 Funcionalidades
- Calcular varianza explicada
- Obtener coordenadas de individuos y variables
- Analizar calidad de representación con cos²
- Visualizar planos factoriales
- Gráficos de círculo de correlaciones
- Superponer individuos y variables en un mismo gráfico

---

## 4. Aprendizaje No Supervisado (Clase `NoSupervisado`)

Hereda de `analisisEDA`, combinando limpieza, exploración y clustering.

### 4.1 Clustering Jerárquico (HAC)
- Métodos: Ward, Average, Single, Complete
- Dendrogramas
- Silhouette Score
- Selección automática del número óptimo de clusters
- Perfilado de clusters

### 4.2 K-Means & K-Medoids
- Agrupar observaciones en `k` clusters
- Visualizar resultados vía PCA
- Analizar centroides y perfiles de clusters
- Representar gráficamente características de cada grupo

### 4.3 Reducción de Dimensionalidad No Lineal
- UMAP
- t-SNE
- Detectar estructuras complejas
- Visualizar clusters no lineales
- Evaluar calidad del agrupamiento

### 4.4 Benchmark
- Algoritmo utilizado
- Número de clusters
- Métrica de evaluación

---

## 5. Aprendizaje Supervisado (Clase `Supervisado`)

Se centra en problemas de clasificación con variable objetivo conocida.

### 5.1 Preparación de Datos
- Separar variables independientes y dependientes
- Escalar datos
- Dividir en entrenamiento y prueba

### 5.2 Modelos Implementados
- K-Nearest Neighbors (KNN)
- Árboles de decisión
- Random Forest
- Gradient Boosting
- AdaBoost

Cada modelo:

- Se entrena
- Realiza predicciones
- Se evalúa con matrices de confusión y métricas

### 5.3 Métricas de Evaluación
- Precisión global
- Error global
- Precisión por clase

### 5.4 Benchmark
- Consolida resultados en tabla comparativa

---

## 6. Regresión (Clase `Regresion`)

Aborda problemas con variable objetivo continua.

### 6.1 Modelos
- Regresión lineal simple y múltiple
- Ridge y RidgeCV
- Lasso y LassoCV
- SVM (Máquinas de soporte vectorial)
- Árboles de regresión

### 6.2 Métricas de Error
- RMSE (Error cuadrático medio)
- MAE (Error absoluto medio)
- R² (Coeficiente de determinación)
- Error relativo

---

## 7. Conclusión

Este framework cubre todas las etapas del análisis de datos:

- Exploración
- Limpieza
- Visualización
- Modelado
- Evaluación
- Comparación de resultados

Su diseño modular y orientado a objetos lo hace útil para proyectos académicos, investigaciones y prototipos profesionales.