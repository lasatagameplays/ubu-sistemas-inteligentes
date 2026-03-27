# 🧠 Sistemas Inteligentes - UBU

Repositorio con las prácticas de la asignatura **Sistemas Inteligentes** (3º Curso del Grado en Ingeniería Informática) de la Universidad de Burgos (UBU), curso 2025-2026.

👤 **Autor:** Rubén Castañeda Matute ([@lasatagameplays](https://github.com/lasatagameplays))

## 📊 Información y Calificaciones
## 📊 Información y Calificaciones
* **Guía Docente:** [Descargar Guía Docente (PDF)](./GuiaDocente-SistemasInteligentes-Curso-2025-2026.pdf)
* **Notas de la asignatura:** [Descargar Notas.xlsx](./Notas.xlsx) *(Nota Final: 7.8)*
* **Criterios de evaluación:** [Presentación Prácticas (PDF)](./Practicas/PresentaciónPracticasOnline-VPedroLatorre-Curso-2025-2026-16Sept2025.pdf)

> **⚙️ Requisitos técnicos para ejecutar las prácticas:**
> * Instalar Anaconda Navigator.
> * Utilizar Jupyter Notebook (v7.2.2 o superior).
> * Entorno probado: Python 3.12.4, Windows 11 64-bit, 16GB RAM, i7-11800H, RTX 3050 Ti.

---

## 📑 Índice de Prácticas

### [⚔️ Práctica 1 - Búsqueda Heurística (Age of Empires)](./Practicas/PRACTICA%201)
* **Directorio:** `/Practicas/PRACTICA 1`
* **Descripción:** Desarrollo de un juego de conquista de terreno inspirado en "Age of Empires".
* **Objetivo:** Implementación del Algoritmo A* (A-Estrella) Multiobjetivo para calcular la ruta más óptima de las unidades en un tablero parametrizado y dinámico.
* **Contenido:** Incluye el código fuente en Jupyter Notebook (`Age of Empires.ipynb`), imágenes generadas y la teoría/instrucciones del profesor.
* **Estado:** Completada ✔️ *(Calificación: 11/10 - Puntuación máxima obtenida gracias a la implementación de la opción de mayor dificultad parametrizada)*

### [🤖 Práctica 2 - Reconocimiento de Patrones](./Practicas/PRACTICA%202)
* **Directorio:** `/Practicas/PRACTICA 2`
* **Descripción:** Aplicación de algoritmos de Machine Learning para la clasificación de datos sobre un dataset de e-commerce.
* **Objetivo:** Limpiar y transformar un dataset de 10.000 registros para entrenar y evaluar clasificadores utilizando Support Vector Machines (SVM) y k-Nearest Neighbors (k-NN). Se busca predecir el 'rating' (valoración) y el 'order status' (estado del pedido), optimizando los modelos mediante GridSearchCV.
* **Contenido:** Cuaderno principal de resolución (`Practica 2 - Ruben Castañeda Matute.ipynb`), dataset CSV, memoria descriptiva en PDF analizando las métricas (Accuracy, Confusion Matrix, Classification Report) y material teórico de apoyo.
* **Estado:** Completada ✔️ *(Calificación: 4.75/10)*

### [📸 Práctica 3 - Filtrado Espacial de Imágenes](./Practicas/PRACTICA%203)
* **Directorio:** `/Practicas/PRACTICA 3`
* **Descripción:** Implementación de técnicas de visión por computador para la reducción de ruido en imágenes digitales.
* **Objetivo:** Aplicar filtros lineales (Media, Gaussiano) y no lineales (Mediana, Difusión Anisotrópica) sobre la clásica imagen "Cameraman" degradada artificialmente con ruido Gaussiano. Evaluar y discutir los resultados numéricamente utilizando las métricas de error MSE, PSNR y similitud estructural (SSIM).
* **Contenido:** Cuaderno Jupyter con la implementación de los algoritmos de filtrado y gráficas comparativas (`Practica 3 - Ruben Castañeda Matute.ipynb`), imágenes de prueba, documentación teórica y memoria descriptiva en PDF con la discusión de resultados.
* **Estado:** Completada ✔️ *(Calificación: 9/10)*

---

## 🛠️ Herramientas y Scripts Auxiliares

A lo largo del curso, desarrollé una suite de herramientas computacionales propias en Python para automatizar la resolución de los problemas algorítmicos y matemáticos más complejos de los cuestionarios de evaluación. 

> 💡 **Nota sobre las calificaciones:** Aunque los cuestionarios (C1 - C8) incluían preguntas teóricas, estos motores de resolución garantizaron una **tasa de acierto del 100% (10/10)** en todos los ejercicios prácticos y de cálculo donde fueron aplicados, eliminando por completo el error humano y optimizando el tiempo de respuesta.

### [🧠 Emulador Interactivo: Neurona de McCulloch-Pitts (C1)](./Programas%20para%20resolver%20ejercicicios/MCCULLOCH-PITTS%20C1)
* **Directorio:** `/Programas para resolver ejercicicios/MCCULLOCH-PITTS C1`
* **Descripción:** Aplicación interactiva de consola para simular funciones de activación de las primeras redes neuronales artificiales.
* **Características:**
  * Modo de ejecución interactivo mediante `input()`: permite introducir en tiempo real el umbral ($\theta$) y los pesos ($w_1, w_2$).
  * Cálculo instantáneo de sumas ponderadas ($\sum x_i w_i \ge \theta$).
  * Generación automática de la tabla de verdad resultante frente a entradas binarias estándar.
  * Incluye 6 casos reales de tests documentados visualmente en la carpeta `images/`.
* **Impacto y Resultados:** Eficiencia máxima y cero errores de cálculo aritmético manual en la fase inicial del curso, garantizando un **10/10** en la introducción a las redes neuronales.

### [🤖 Resolvedor Automático: Poda Alfa-Beta (C4)](./Programas%20para%20resolver%20ejercicicios/ALPHA-BETA%20C4)
* **Directorio:** `/Programas para resolver ejercicicios/ALPHA-BETA C4`
* **Descripción:** Motor de cálculo en Python para resolver árboles Minimax con Poda Alfa-Beta.
* **Características:**
  * Dos versiones independientes adaptadas al tipo de nodo raíz: `Alpha-Beta Max.ipynb` y `Alpha-Beta Min.ipynb`.
  * Generación de logs detallados paso a paso para identificar valores óptimos, actualizaciones de $\alpha$ y $\beta$, y ramas podadas.
  * Extensa batería de ejemplos de testeo en la carpeta `images/` (incluyendo validaciones exhaustivas para MAX y un caso práctico recuperado para MIN).
* **Impacto y Resultados:** Esta herramienta garantizó una calificación de **10/10** en la prueba correspondiente y fue utilizada por los alumnos de la promoción 2025-2026, logrando una tasa de éxito del **100% de aciertos** en la resolución teórica.

### [🗺️ Evaluador Automático: Admisibilidad y Consistencia Heurística (C5)](./Programas%20para%20resolver%20ejercicicios/HEURISTICA%20C5)
* **Directorio:** `/Programas para resolver ejercicicios/HEURISTICA C5`
* **Descripción:** Script en Python basado en POO que recibe grafos de búsqueda y evalúa las propiedades matemáticas de su función heurística.
* **Características:**
  * Cálculo interno automático de la ruta óptima al nodo meta ($h^*(n)$) para verificar la condición de **Admisibilidad**.
  * Comprobación iterativa de la desigualdad triangular en todas las aristas para validar la **Consistencia/Monotonía**.
  * Log de consola que identifica el nodo o arista exactos donde la heurística falla.
  * Extensa casuística de ejemplos preprogramados en base a tests reales de la universidad.
* **Impacto y Resultados:** Garantía de puntuación máxima (**10/10**) en la sección práctica de evaluación de algoritmos de búsqueda informada.

### [✂️ Analizador Predictivo: Poda Alfa-Beta (C5)](./Programas%20para%20resolver%20ejercicicios/PODA%20C5)
* **Directorio:** `/Programas para resolver ejercicicios/PODA C5`
* **Descripción:** Script en Python especializado en trazar la ejecución del algoritmo Minimax para identificar nodos podados en árboles de búsqueda.
* **Características:**
  * Estructuración dinámica del grafo mediante diccionarios en Python.
  * Trazado estricto de los nodos "visitados" durante la simulación de los cortes de las variables $\alpha$ y $\beta$.
  * Cálculo por diferencia de conjuntos para listar explícitamente las ramas que el algoritmo descarta por ineficientes.
  * Contiene 4 simulaciones preconfiguradas basadas en exámenes reales (documentadas en `images/`).
* **Impacto y Resultados:** Resolución instantánea y libre de errores de trazado humano, asegurando el **10/10** en las preguntas de identificación de podas del C5.

### [🎲 Resolvedor Automático: Procesos de Decisión de Markov - MDP (C6)](./Programas%20para%20resolver%20ejercicicios/MARKOV%20C6)
* **Directorio:** `/Programas para resolver ejercicicios/MARKOV C6`
* **Descripción:** Script en Python para resolver árboles de decisión probabilísticos basados en Aprendizaje por Refuerzo (Ecuación de Bellman).
* **Características:**
  * Implementación orientada a objetos para definir el factor de descuento ($\gamma$).
  * Cálculo dinámico de valores $Q(s, a)$ integrando probabilidades de transición, recompensas inmediatas y valores de estados futuros.
  * Identificación automática de la acción óptima en el estado raíz.
  * Incluye capturas comparativas en `images/` demostrando los errores de cálculo habituales en resoluciones manuales.
* **Impacto y Resultados:** Prevención total de errores aritméticos con decimales, asegurando un **10/10** en los ejercicios de MDP del test de introducción al Machine Learning.

### [🧮 Resolvedor Automático: Probabilidad Gaussiana Naive Bayes (C7)](./Programas%20para%20resolver%20ejercicicios/FORMULA%20PROBABILIDAD%20C7)
* **Directorio:** `/Programas para resolver ejercicicios/FORMULA PROBABILIDAD C7`
* **Descripción:** Script automatizado en Python para extraer la Función de Densidad de Probabilidad (Gaussiana) exacta para clasificadores Naive Bayes a partir de datos tabulares.
* **Características:**
  * Filtrado dinámico de matrices de datos $(x_1, x_2, y)$ según la clase objetivo.
  * Cálculo algorítmico de parámetros empíricos (media $\mu$ y varianza $\sigma^2$).
  * Formateo de salida que genera la ecuación matemática final idéntica a las opciones del cuestionario.
  * Incluye ejemplos reales resueltos y documentados visualmente en la carpeta `images/`.
* **Impacto y Resultados:** Ahorro masivo de tiempo en cálculos manuales propensos a errores humanos y garantía de acierto total (**10/10**) en las preguntas de formulación matemática de evaluación de modelos ML.

### [🌳 Calculadora de Entropía y Ganancia de Información (C7)](./Programas%20para%20resolver%20ejercicicios/CALCULADORA-DE-ENTROPIA-Y-GANANCIA-DE-INFORMACION%20C7)
* **Directorio:** `/Programas para resolver ejercicicios/CALCULADORA-DE-ENTROPIA-Y-GANANCIA-DE-INFORMACION C7`
* **Descripción:** Script de cálculo exacto para resolver divisiones y particiones en la construcción de Árboles de Decisión.
* **Características:**
  * Uso de `math.log2()` para cálculos de entropía ($\sum -p_i \log_2 p_i$) de alta precisión en el cuaderno `Calculadora de Entropía y Ganancia de Información (C7).ipynb`.
  * Resolución estructurada por nodos (Padre, Hijo Izquierdo, Hijo Derecho).
  * Salida con máxima resolución decimal para superar las estrictas validaciones del campus virtual.
  * Incluye 3 casos de uso documentados sobre conjuntos de datos binarios visuales ("Círculos").
* **Impacto y Resultados:** Prevención de fallos por redondeo arrastrado en calculadoras manuales, certificando el **10/10** en la métrica de evaluación de modelos.