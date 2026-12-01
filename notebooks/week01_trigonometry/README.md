# Week 01: Trigonometry and Vector Operations
# Semana 01: Trigonometría y Operaciones Vectoriales

---

## Description / Descripción

This week focuses on fundamental trigonometric concepts and vector operations in physics and engineering. / 
Esta semana se enfoca en conceptos fundamentales de trigonometría y operaciones vectoriales en física e ingeniería.

---

## Learning Objectives / Objetivos de Aprendizaje

- Understand circular motion and angular velocity. / Comprender el movimiento circular y la velocidad angular.
- Calculate angles and times in uniform circular motion. / Calcular ángulos y tiempos en el movimiento circular uniforme.
- Compute dot products between vectors. / Calcular productos escalares entre vectores.
- Determine the angle between two vectors. / Determinar el ángulo entre dos vectores.
- Visualize circular motion and vector relationships. / Visualizar el movimiento circular y las relaciones entre vectores.

---

## Exercises / Ejercicios

### Exercise 1.1: Circular Motion / Ejercicio 1.1: Movimiento Circular
- **Given:** Period `T = 90 minutes` / Período `T = 90 minutos`
- **Tasks / Tareas:**
  - a) Calculate angular velocity (ω) / Calcular velocidad angular (ω)
  - b) Calculate angle after 10 minutes / Calcular ángulo después de 10 minutos
  - c) Calculate time to reach 30° / Calcular tiempo para alcanzar 30°

**Formulas Used / Fórmulas Utilizadas:**
- `ω = 2π / T` (angular velocity) / `ω = 2π / T` (velocidad angular)
- `θ = ω * t` (angle in radians) / `θ = ω * t` (ángulo en radianes)

### Exercise 1.2: Dot Product / Ejercicio 1.2: Producto Escalar
- **Given Vectors / Vectores Dados:**
  - `v = [3, 4, 0]`
  - `u = [1, 2, 2]`
- **Tasks / Tareas:**
  - a) Calculate dot product / Calcular producto escalar
  - b) Calculate angle between vectors / Calcular ángulo entre vectores

**Formulas Used / Fórmulas Utilizadas:**
- `dot_product = v · u = Σ(v_i * u_i)`
- `cos(θ) = dot_product / (|v| * |u|)`
- `θ = arccos(cos(θ))` (angle in degrees) / `θ = arccos(cos(θ))` (ángulo en grados)

---

## Prerequisites / Requisitos Previos

- Basic knowledge of Python. / Conocimientos básicos de Python.
- Familiarity with NumPy and Matplotlib. / Familiaridad con NumPy y Matplotlib.
- Understanding of basic trigonometric functions. / Comprensión de funciones trigonométricas básicas.

---

## How to Use / Cómo Usar

1. **Open the Notebook / Abrir el Notebook:**
   - Launch Jupyter Notebook or JupyterLab. / Iniciar Jupyter Notebook o JupyterLab.
   - Navigate to `notebooks/week01_trigonometry/week01_trigonometry.ipynb`. / Navegar a `notebooks/week01_trigonometry/week01_trigonometry.ipynb`.

2. **Run the Cells / Ejecutar las Celdas:**
   - Execute the cells in order (Cell → Run All). / Ejecutar las celdas en orden (Celda → Ejecutar Todas).
   - Bilingual explanations are provided in markdown cells. / Las explicaciones bilingües están en las celdas markdown.

3. **Interpret the Plots / Interpretar las Gráficas:**
   - **Plot 1 (Circular Motion):** Shows the trajectory of uniform circular motion. / **Gráfica 1 (Movimiento Circular):** Muestra la trayectoria del movimiento circular uniforme.
     - The red point (initial position) may coincide with the blue point (final position) after one full period. / El punto rojo (posición inicial) puede coincidir con el punto azul (posición final) tras un período completo.
   - **Plot 2 (Vectors):** Displays vectors `v` and `u` for Exercise 1.2. / **Gráfica 2 (Vectores):** Muestra los vectores `v` y `u` del Ejercicio 1.2.

---

## Visualizations / Visualizaciones

| Plot | Description / Descripción |
|------|---------------------------|
| **Circular Motion** | Trajectory of an object in uniform circular motion with radius `R = 7000 km`. / Trayectoria de un objeto en movimiento circular uniforme con radio `R = 7000 km`. |
| **Vectors** | Visualization of vectors `v` and `u` with their directions and magnitudes. / Visualización de los vectores `v` y `u` con sus direcciones y magnitudes. |

---

## Key Concepts / Conceptos Clave

- **Angular Velocity (ω):** Rate of change of the angular position. / Velocidad angular (ω): Tasa de cambio de la posición angular.
- **Period (T):** Time to complete one full rotation. / Período (T): Tiempo para completar una rotación completa.
- **Dot Product:** Measure of the vectors' mutual alignment. / Producto escalar: Medida de la alineación mutua de los vectores.
- **Magnitude:** Length of a vector. / Magnitud: Longitud de un vector.

---

## Notes / Notas

- The notebook uses **bilingual comments** (English/Spanish) in both code and explanations. / El notebook utiliza comentarios bilingües (inglés/español) en código y explicaciones.
- All variables are named in **English** for consistency. / Todas las variables están nombradas en inglés para consistencia.
- The circular motion plot uses equal axis scaling (`plt.axis('equal')`) to avoid distortion. / La gráfica de movimiento circular usa escalado igual (`plt.axis('equal')`) para evitar distorsión.
- If the red point is not visible in Plot 1, it is because it overlaps with the blue point (same position after one period). / Si el punto rojo no es visible en la Gráfica 1, es porque se superpone con el punto azul (misma posición tras un período).

---

## License / Licencia

This notebook is part of the **gw-learning** repository. / Este notebook es parte del repositorio **gw-learning**.

---

**File:** `week01_trigonometry.ipynb`  
**Last Updated:** 2026-08-31  
**Author:** gw-learning
