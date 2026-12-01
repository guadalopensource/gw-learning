# Week 02: Vectors in Physics and Gravitational Motion
# Semana 02: Vectores en Física y Movimiento Gravitacional

---

## Description / Descripción

This week applies vectors and trigonometry to classical physics problems: the orbit of an asteroid, uniform circular motion with its velocity and acceleration vectors, and the escape velocity of a planet. It also packages the core vector operations into reusable functions and visualizes them in 3D. /
Esta semana aplica vectores y trigonometría a problemas clásicos de física: la órbita de un asteroide, el movimiento circular uniforme con sus vectores velocidad y aceleración, y la velocidad de escape de un planeta. También empaqueta las operaciones vectoriales fundamentales en funciones reutilizables y las visualiza en 3D.

---

## Learning Objectives / Objetivos de Aprendizaje

- Describe circular motion using angular velocity and period. / Describir el movimiento circular usando velocidad angular y período.
- Show that the velocity vector is tangent to the orbit (`r · v = 0`) and that the acceleration is centripetal (`a = -ω²·r`). / Demostrar que el vector velocidad es tangente a la órbita (`r · v = 0`) y que la aceleración es centrípeta (`a = -ω²·r`).
- Compute the escape velocity and relate it to the Schwarzschild radius. / Calcular la velocidad de escape y relacionarla con el radio de Schwarzschild.
- Build and test reusable vector functions: magnitude, dot product, cross product, and angle between vectors. / Construir y probar funciones vectoriales reutilizables: magnitud, producto escalar, producto vectorial y ángulo entre vectores.
- Visualize vectors and their cross product in 3D, and the inverse-square law of gravity. / Visualizar vectores y su producto vectorial en 3D, y la ley de la inversa del cuadrado de la gravedad.

---

## Exercises / Ejercicios

### Exercise 1.3: Orbit of an Asteroid / Ejercicio 1.3: Órbita de un Asteroide
- **Given:** Circular orbit `r = 2.5×10⁸ km`, speed `v = 20 km/s` / Órbita circular `r = 2.5×10⁸ km`, velocidad `v = 20 km/s`
- **Tasks / Tareas:**
  - a) Period `T` in days / Período `T` en días
  - b) Time to sweep `45°` / Tiempo en recorrer `45°`
  - c) Position `(r, θ(t))` at a given time / Posición `(r, θ(t))` en un instante dado

**Formulas Used / Fórmulas Utilizadas:**
- `T = 2π·r / v` (period) / `T = 2π·r / v` (período)
- `ω = 2π / T` (angular velocity) / `ω = 2π / T` (velocidad angular)
- `θ(t) = ω·t` (angular position) / `θ(t) = ω·t` (posición angular)

### Exercise 1.4: Uniform Circular Motion / Ejercicio 1.4: Movimiento Circular Uniforme
- **Given:** Radius `R = 7000 km`, angular velocity `ω = 0.001 rad/s` / Radio `R = 7000 km`, velocidad angular `ω = 0.001 rad/s`
- **Tasks / Tareas:**
  - a) Position `r(t)` and velocity `v(t)`, magnitude `|v|` / Posición `r(t)` y velocidad `v(t)`, magnitud `|v|`
  - b) Show `r · v = 0` (perpendicularity) / Demostrar `r · v = 0` (perpendicularidad)
  - c) Acceleration `a(t)` and verify `a = -ω²·r` / Aceleración `a(t)` y verificar `a = -ω²·r`

**Formulas Used / Fórmulas Utilizadas:**
- `r(t) = (R·cos ωt, R·sin ωt, 0)`
- `v(t) = (-R·ω·sin ωt, R·ω·cos ωt, 0)`, `|v| = R·ω`
- `a(t) = -ω²·r(t)` (centripetal acceleration) / `a(t) = -ω²·r(t)` (aceleración centrípeta)

### Exercise 1.5: Escape Velocity / Ejercicio 1.5: Velocidad de Escape
- **Given:** Earth mass and radius, speed of light / Masa y radio de la Tierra, velocidad de la luz
- **Tasks / Tareas:**
  - a) Escape velocity from Earth's surface / Velocidad de escape desde la superficie terrestre
  - b) Schwarzschild radius (Newtonian estimate, `v_esc = c`) / Radio de Schwarzschild (estimación newtoniana, `v_esc = c`)

**Formulas Used / Fórmulas Utilizadas:**
- `v_esc = sqrt(2·G·M / R)` (escape velocity) / `v_esc = sqrt(2·G·M / R)` (velocidad de escape)
- `R_s = 2·G·M / c²` (Schwarzschild radius) / `R_s = 2·G·M / c²` (radio de Schwarzschild)

### Reusable Vector Functions / Funciones Vectoriales Reutilizables
- **Functions / Funciones:** `vector_magnitude`, `dot_product`, `cross_product`, `angle_between`
- **Test vectors / Vectores de prueba:** `v = [3, 4, 0]`, `u = [1, 2, 2]` (same as Week 01, Exercise 1.2 / mismos que la Semana 01, Ejercicio 1.2)

---

## Prerequisites / Requisitos Previos

- Basic knowledge of Python. / Conocimientos básicos de Python.
- Familiarity with NumPy and Matplotlib (including 3D plots). / Familiaridad con NumPy y Matplotlib (incluidas gráficas 3D).
- Week 01 content (trigonometry, dot product basics). / Contenido de la Semana 01 (trigonometría, producto escalar básico).

---

## How to Use / Cómo Usar

1. **Open the Notebook / Abrir el Notebook:**
   - Launch Jupyter Notebook or JupyterLab. / Iniciar Jupyter Notebook o JupyterLab.
   - Navigate to `notebooks/week02_vectors/week02_vectors.ipynb`. / Navegar a `notebooks/week02_vectors/week02_vectors.ipynb`.

2. **Run the Cells / Ejecutar las Celdas:**
   - Execute the cells in order (Cell → Run All). / Ejecutar las celdas en orden (Celda → Ejecutar Todas).
   - Bilingual explanations and reflections are provided in markdown cells. / Las explicaciones y reflexiones bilingües están en las celdas markdown.

3. **Interpret the Plots / Interpretar las Gráficas:**
   - **Exercise 1.4 (3 panels):** Circular trajectory, velocity components vs time, and `r·v` (≈ 0) vs time. / **Ejercicio 1.4 (3 paneles):** Trayectoria circular, componentes de velocidad vs tiempo y `r·v` (≈ 0) vs tiempo.
   - **3D Vectors:** Vectors `v` (red) and `u` (blue) with their cross product `v × u` (green) leaving the plane. / **Vectores 3D:** Vectores `v` (rojo) y `u` (azul) con su producto vectorial `v × u` (verde) saliendo del plano.
   - **Gravity vs Distance:** Gravitational force on a 70 kg person from Earth's surface to 10,000 km altitude. / **Gravedad vs Distancia:** Fuerza gravitatoria sobre una persona de 70 kg desde la superficie terrestre hasta 10,000 km de altitud.

---

## Visualizations / Visualizaciones

| Plot | Description / Descripción |
|------|---------------------------|
| **Circular Motion (Ex. 1.4)** | Trajectory, velocity components, and `r·v` for a particle on a circle of radius `R = 7000 km`. / Trayectoria, componentes de velocidad y `r·v` para una partícula en un círculo de radio `R = 7000 km`. |
| **3D Vectors** | Vectors `v = (3,4,0)` and `u = (1,2,2)` with their cross product in 3D. / Vectores `v = (3,4,0)` y `u = (1,2,2)` con su producto vectorial en 3D. |
| **Gravity vs Distance** | Gravitational force on 70 kg vs distance to Earth's center, illustrating the inverse-square law. / Fuerza gravitatoria sobre 70 kg vs distancia al centro de la Tierra, ilustrando la ley de la inversa del cuadrado. |

---

## Key Concepts / Conceptos Clave

- **Angular Velocity (ω):** Rate of change of the angular position. / Velocidad angular (ω): Tasa de cambio de la posición angular.
- **Period (T):** Time to complete one full rotation. / Período (T): Tiempo para completar una rotación completa.
- **Dot Product:** Measure of the vectors' mutual alignment; zero means perpendicular. / Producto escalar: Medida de la alineación mutua; cero significa perpendiculares.
- **Cross Product:** A vector perpendicular to both operands; its magnitude is the area of the parallelogram they form. / Producto vectorial: Vector perpendicular a ambos operandos; su magnitud es el área del paralelogramo que forman.
- **Centripetal Acceleration:** Points toward the center of the circle, `a = -ω²·r`. / Aceleración centrípeta: Apunta al centro del círculo, `a = -ω²·r`.
- **Escape Velocity:** Minimum speed to escape a body's gravity, `v_esc = sqrt(2·G·M / R)`. / Velocidad de escape: Velocidad mínima para escapar de la gravedad de un cuerpo, `v_esc = sqrt(2·G·M / R)`.
- **Schwarzschild Radius:** The radius at which the escape velocity equals the speed of light. / Radio de Schwarzschild: El radio en el que la velocidad de escape iguala la velocidad de la luz.

---

## Notes / Notas

- The notebook uses **bilingual comments and reflections** (English/Spanish) in both markdown and code. / El notebook usa **comentarios y reflexiones bilingües** (inglés/español) en markdown y código.
- All variables are named in **English** for consistency. / Todas las variables están nombradas en inglés para consistencia.
- The exercises are numbered 1.3–1.5, continuing from Week 01 (which covered 1.1–1.2). / Los ejercicios están numerados 1.3–1.5, continuando desde la Semana 01 (que cubrió 1.1–1.2).
- The `angle_between` function clips `cos θ` to `[-1, 1]` to guard against floating-point round-off. / La función `angle_between` recorta `cos θ` a `[-1, 1]` para proteger contra el redondeo de coma flotante.

---

## License / Licencia

This notebook is part of the **gw-learning** repository. / Este notebook es parte del repositorio **gw-learning**.

---

**File:** `week02_vectors.ipynb`  
**Last Updated:** 2026-09-15  
**Author:** gw-learning
