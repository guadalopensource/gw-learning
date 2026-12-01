# Week 04: Integral Calculus and Numerical Integration
# Semana 04: Cálculo Integral e Integración Numérica

---

## Description / Descripción

This week introduces **integral calculus fundamentals** with a focus on **numerical integration methods** and the **Fundamental Theorem of Calculus**. We compute definite integrals analytically and numerically, apply integration to kinematics problems, compare quadrature methods (adaptive, trapezoidal, Simpson), and build reusable integration functions in Python. /
Esta semana introduce los **fundamentos del cálculo integral** con énfasis en los **métodos de integración numérica** y el **Teorema Fundamental del Cálculo**. Calculamos integrales definidas de forma analítica y numérica, aplicamos la integración a problemas de cinemática, comparamos métodos de cuadratura (adaptativo, trapezoidal, Simpson) y construimos funciones de integración reutilizables en Python.

---

## Learning Objectives / Objetivos de Aprendizaje

- Compute definite integrals analytically using antiderivatives. / Calcular integrales definidas analíticamente usando antiderivadas.
- Apply numerical integration methods: adaptive quadrature (`quad`), trapezoidal rule, and Simpson's rule. / Aplicar métodos de integración numérica: cuadratura adaptativa (`quad`), regla del trapecio y regla de Simpson.
- Understand and verify the Fundamental Theorem of Calculus: `F'(x) = f(x)` where `F(x) = ∫ₐˣ f(t)dt`. / Comprender y verificar el Teorema Fundamental del Cálculo: `F'(x) = f(x)` donde `F(x) = ∫ₐˣ f(t)dt`.
- Apply integration to kinematics: velocity as the integral of acceleration, position as the integral of velocity. / Aplicar la integración a la cinemática: velocidad como integral de la aceleración, posición como integral de la velocidad.
- Compare the accuracy of different numerical integration methods. / Comparar la precisión de diferentes métodos de integración numérica.
- Visualize areas under curves, accumulated integrals, and method approximations. / Visualizar áreas bajo curvas, integrales acumuladas y aproximaciones de métodos.

---

## Exercises / Ejercicios

### Exercise 1.9: Integral of the Sine Function / Ejercicio 1.9: Integral de la Función Seno
- **Given / Datos:** Function `f(x) = sin(x)` on interval `[0, π]` / Función `f(x) = sin(x)` en el intervalo `[0, π]`
- **Tasks / Tareas:**
  - a) Compute the integral analytically: `∫₀^π sin(x)dx` / Calcular la integral analíticamente: `∫₀^π sin(x)dx`
  - b) Compute the integral numerically using adaptive quadrature (`quad`) / Calcular la integral numéricamente usando cuadratura adaptativa (`quad`)
  - c) Compare analytical and numerical results / Comparar resultados analíticos y numéricos

**Formulas Used / Fórmulas Utilizadas:**
- Analytical: `∫₀^π sin(x)dx = [-cos(x)]₀^π = -cos(π) + cos(0) = 2` / Analítica: `∫₀^π sin(x)dx = [-cos(x)]₀^π = -cos(π) + cos(0) = 2`
- Numerical: adaptive quadrature via `scipy.integrate.quad` / Numérica: cuadratura adaptativa vía `scipy.integrate.quad`

**Visualization / Visualización:**
- Area under the curve `sin(x)` from `0` to `π`, filled with `fill_between` / Área bajo la curva `sin(x)` de `0` a `π`, rellena con `fill_between`

### Exercise 1.10: Kinematics / Ejercicio 1.10: Cinemática
- **Given / Datos:** Constant acceleration `a = 3 m/s²`, initial conditions at rest (`v(0) = 0`, `x(0) = 0`) / Aceleración constante `a = 3 m/s²`, condiciones iniciales en reposo (`v(0) = 0`, `x(0) = 0`)
- **Tasks / Tareas:**
  - a) Velocity: `v(t) = ∫a dt = 3t` — find `v(5)` / Velocidad: `v(t) = ∫a dt = 3t` — hallar `v(5)`
  - b) Position: `x(t) = ∫v dt = 3t²/2` / Posición: `x(t) = ∫v dt = 3t²/2`
  - c) Distance traveled in 5 seconds, analytically and numerically / Distancia recorrida en 5 segundos, analítica y numéricamente

**Formulas Used / Fórmulas Utilizadas:**
- `v(t) = ∫ a dt = a·t` (velocity from acceleration) / `v(t) = ∫ a dt = a·t` (velocidad a partir de la aceleración)
- `x(t) = ∫ v dt = a·t²/2` (position from velocity) / `x(t) = ∫ v dt = a·t²/2` (posición a partir de la velocidad)
- `dist = ∫₀⁵ v(t)dt` (numerical via `quad`) / `dist = ∫₀⁵ v(t)dt` (numérica vía `quad`)

**Visualization / Visualización:**
- Three-panel plot: acceleration (constant), velocity (linear), position (quadratic), each with area filled / Gráfica de tres paneles: aceleración (constante), velocidad (lineal), posición (cuadrática), cada una con área rellena

---

## Fundamental Theorem of Calculus / Teorema Fundamental del Cálculo

- **Verification / Verificación:** `F(x) = ∫₀^x sin(t)dt = -cos(x) + 1` → `F'(x) = sin(x)` / `F(x) = ∫₀^x sin(t)dt = -cos(x) + 1` → `F'(x) = sin(x)`
- Numerical derivative of `F(x)` at `x = π/2` is compared with `sin(π/2) = 1` / La derivada numérica de `F(x)` en `x = π/2` se compara con `sin(π/2) = 1`

**Formula / Fórmula:**
- `F'(x) = lim(h→0) [F(x+h) - F(x-h)] / (2h)` (centered difference) / `F'(x) = lim(h→0) [F(x+h) - F(x-h)] / (2h)` (diferencia centrada)

---

## Numerical Integration Methods / Métodos de Integración Numérica

| Method / Método | Function / Función | Description / Descripción |
|-----------------|--------------------|---------------------------|
| Adaptive Quadrature | `scipy.integrate.quad` | High-accuracy adaptive Gauss-Kronrod quadrature. / Cuadratura adaptativa de Gauss-Kronrod de alta precisión. |
| Trapezoidal Rule | `scipy.integrate.trapezoid` | Approximates area using trapezoids; `O(h²)` error. / Aproxima el área usando trapecios; error `O(h²)`. |
| Simpson's Rule | `scipy.integrate.simpson` | Approximates area using parabolas; `O(h⁴)` error, usually more accurate than trapezoid. / Aproxima el área usando parábolas; error `O(h⁴)`, usualmente más preciso que el trapecio. |
| Cumulative Trapezoid | `scipy.integrate.cumulative_trapezoid` | Computes the running (accumulated) integral `F(x) = ∫ₐˣ f(t)dt`. / Calcula la integral acumulada `F(x) = ∫ₐˣ f(t)dt`. |

**Test Cases / Casos de Prueba:**

| Function / Función | Interval / Intervalo | Exact Value / Valor Exacto |
|--------------------|----------------------|---------------------------|
| `sin(x)` | `[0, π]` | `2.0` |
| `cos(x)` | `[0, π/2]` | `1.0` |
| `eˣ` | `[0, 1]` | `e - 1 ≈ 1.71828` |
| `x³` | `[0, 2]` | `4.0` |

---

## Reusable Integration Functions / Funciones de Integración Reutilizables

- **`numerical_integral(f, a, b, method, n)`:** Unified interface for `quad`, `trapezoid`, and `simpson` methods. / Interfaz unificada para los métodos `quad`, `trapezoid` y `simpson`.
- **`integrate_basic(func, a, b)`:** Quick verification wrapper around `quad` for common integrals. / Envoltorio rápido sobre `quad` para integrales comunes de verificación.

**Verification Tests / Pruebas de Verificación:**
- `∫₀^π sin(x)dx = 2.0` / `∫₀^π sin(x)dx = 2.0`
- `∫₀^{π/2} cos(x)dx = 1.0` / `∫₀^{π/2} cos(x)dx = 1.0`
- `∫₁^e (1/x)dx = 1.0` / `∫₁^e (1/x)dx = 1.0`
- `∫₀^1 eˣ dx = e - 1` / `∫₀^1 eˣ dx = e - 1`

---

## Prerequisites / Requisitos Previos

- Basic knowledge of Python. / Conocimientos básicos de Python.
- Familiarity with NumPy and Matplotlib. / Familiaridad con NumPy y Matplotlib.
- Familiarity with SciPy (`scipy.integrate`). / Familiaridad con SciPy (`scipy.integrate`).
- Week 01–03 content (trigonometry, vectors, differential calculus). / Contenido de las Semanas 01–03 (trigonometría, vectores, cálculo diferencial).
- Basic understanding of derivatives and the concept of area under a curve (recommended). / Comprensión básica de derivadas y del concepto de área bajo una curva (recomendado).

---

## How to Use / Cómo Usar

1. **Open the Notebook / Abrir el Notebook:**
   - Launch Jupyter Notebook or JupyterLab. / Iniciar Jupyter Notebook o JupyterLab.
   - Navigate to `notebooks/week04_integration/week04_integration.ipynb`. / Navegar a `notebooks/week04_integration/week04_integration.ipynb`.

2. **Run the Cells / Ejecutar las Celdas:**
   - Execute the cells in order (Cell → Run All). / Ejecutar las celdas en orden (Celda → Ejecutar Todas).
   - Bilingual explanations are provided in code comments. / Las explicaciones bilingües están en los comentarios del código.

3. **Interpret the Plots / Interpretar las Gráficas:**
   - **Exercise 1.9:** Area under `sin(x)` from `0` to `π` filled in sky blue, showing the integral equals 2. / **Ejercicio 1.9:** Área bajo `sin(x)` de `0` a `π` rellena en azul cielo, mostrando que la integral vale 2.
   - **Exercise 1.10 (3 panels):** Acceleration (green, constant), velocity (blue, linear with filled area), position (red, quadratic with filled area). / **Ejercicio 1.10 (3 paneles):** Aceleración (verde, constante), velocidad (azul, lineal con área rellena), posición (roja, cuadrática con área rellena).
   - **Trapezoid vs Simpson (2 panels):** Left — coarse trapezoid approximation (n=7) with visible error; Right — accumulated integral (numerical vs analytical `-cos(x)+1`). / **Trapecio vs Simpson (2 paneles):** Izquierdo — aproximación gruesa del trapecio (n=7) con error visible; Derecho — integral acumulada (numérica vs analítica `-cos(x)+1`).

---

## Visualizations / Visualizaciones

| Plot | Description / Descripción |
|------|---------------------------|
| **Area Under Sine (Ex. 1.9)** | Filled area under `sin(x)` from `0` to `π`, illustrating `∫₀^π sin(x)dx = 2`. / Área rellena bajo `sin(x)` de `0` a `π`, ilustrando `∫₀^π sin(x)dx = 2`. |
| **Kinematics Chain (Ex. 1.10)** | Three-panel plot showing acceleration → velocity → position, each with the area under the curve filled. / Gráfica de tres paneles mostrando aceleración → velocidad → posición, cada una con el área bajo la curva rellena. |
| **Trapezoid Approximation** | Coarse trapezoid (n=7) over `sin(x)` showing the discretization error visually. / Trapecio grueso (n=7) sobre `sin(x)` mostrando visualmente el error de discretización. |
| **Cumulative Integral** | Numerical accumulated integral (`cumulative_trapezoid`) vs analytical `F(x) = -cos(x) + 1`. / Integral acumulada numérica (`cumulative_trapezoid`) vs analítica `F(x) = -cos(x) + 1`. |

---

## Key Concepts / Conceptos Clave

- **Definite Integral:** Area under a curve between two limits, `∫ₐᵇ f(x)dx`. / **Integral Definida:** Área bajo una curva entre dos límites, `∫ₐᵇ f(x)dx`.
- **Antiderivative:** Function `F(x)` such that `F'(x) = f(x)`; used for analytical integration. / **Antiderivada:** Función `F(x)` tal que `F'(x) = f(x)`; usada para integración analítica.
- **Fundamental Theorem of Calculus:** Links differentiation and integration: `d/dx ∫ₐˣ f(t)dt = f(x)`. / **Teorema Fundamental del Cálculo:** Vincula derivación e integración: `d/dx ∫ₐˣ f(t)dt = f(x)`.
- **Adaptive Quadrature:** `scipy.integrate.quad` uses adaptive Gauss-Kronrod to achieve high accuracy. / **Cuadratura Adaptativa:** `scipy.integrate.quad` usa Gauss-Kronrod adaptativo para lograr alta precisión.
- **Trapezoidal Rule:** Approximates the integral by summing trapezoid areas; error `O(h²)`. / **Regla del Trapecio:** Aproxima la integral sumando áreas de trapecios; error `O(h²)`.
- **Simpson's Rule:** Approximates the integral using parabolic segments; error `O(h⁴)`, typically more accurate than trapezoid for the same `n`. / **Regla de Simpson:** Aproxima la integral usando segmentos parabólicos; error `O(h⁴)`, típicamente más precisa que el trapecio para el mismo `n`.
- **Cumulative Integration:** Running integral `F(x) = ∫ₐˣ f(t)dt` computed with `cumulative_trapezoid`. / **Integración Acumulada:** Integral acumulada `F(x) = ∫ₐˣ f(t)dt` calculada con `cumulative_trapezoid`.

---

## Mathematical Foundations / Fundamentos Matemáticos

### Definite Integration / Integración Definida
The definite integral of `f(x)` from `a` to `b` is:
```
∫ₐᵇ f(x) dx = F(b) - F(a)
```
where `F(x)` is any antiderivative of `f(x)` (i.e., `F'(x) = f(x)`).

/ La integral definida de `f(x)` de `a` a `b` es:
```
∫ₐᵇ f(x) dx = F(b) - F(a)
```
donde `F(x)` es cualquier antiderivada de `f(x)` (es decir, `F'(x) = f(x)`).

### Fundamental Theorem of Calculus / Teorema Fundamental del Cálculo
```
d/dx ∫ₐˣ f(t) dt = f(x)
```
Differentiation and integration are inverse operations.

/ La derivación y la integración son operaciones inversas.

### Numerical Methods / Métodos Numéricos

1. **Trapezoidal Rule / Regla del Trapecio:**
   ```
   ∫ₐᵇ f(x)dx ≈ (h/2) · [f(x₀) + 2f(x₁) + 2f(x₂) + ... + 2f(xₙ₋₁) + f(xₙ)]
   ```

2. **Simpson's Rule / Regla de Simpson:**
   ```
   ∫ₐᵇ f(x)dx ≈ (h/3) · [f(x₀) + 4f(x₁) + 2f(x₂) + 4f(x₃) + ... + f(xₙ)]
   ```

3. **Kinematics via Integration / Cinemática vía Integración:**
   ```
   v(t) = v₀ + ∫₀ᵗ a(τ)dτ
   x(t) = x₀ + ∫₀ᵗ v(τ)dτ
   ```

---

## Notes / Notas

- The notebook uses **bilingual comments** (English/Spanish) in code cells. / El notebook utiliza comentarios bilingües (inglés/español) en las celdas de código.
- All variables are named in **English** for consistency. / Todas las variables están nombradas en inglés para consistencia.
- The exercises are numbered 1.9–1.10, continuing from Week 03 (which covered 1.6–1.8). / Los ejercicios están numerados 1.9–1.10, continuando desde la Semana 03 (que cubrió 1.6–1.8).
- **Simpson's rule is generally more accurate than the trapezoidal rule** for the same number of points `n`, because it uses parabolic segments instead of straight lines. / **La regla de Simpson es generalmente más precisa que la del trapecio** para el mismo número de puntos `n`, porque usa segmentos parabólicos en lugar de líneas rectas.
- The **adaptive quadrature** (`quad`) automatically refines the subdivision where the function varies rapidly, achieving high accuracy with minimal manual tuning. / La **cuadratura adaptativa** (`quad`) refina automáticamente la subdivisión donde la función varía rápidamente, logrando alta precisión con mínima configuración manual.
- The **cumulative trapezoid** plot shows how the numerical accumulated integral closely tracks the analytical antiderivative `-cos(x) + 1`. / La gráfica de **trapecio acumulado** muestra cómo la integral acumulada numérica sigue de cerca la antiderivada analítica `-cos(x) + 1`.
- Exercise 1.10 demonstrates the physical meaning of integration: **acceleration → velocity → position** are connected by successive integrations. / El Ejercicio 1.10 demuestra el significado físico de la integración: **aceleración → velocidad → posición** están conectadas por integraciones sucesivas.

---

## Educational Resources / Recursos Educativos

### Recommended Reading / Lecturas Recomendadas
- **Calculus:** "Calculus" by Michael Spivak - Chapters on integration and the Fundamental Theorem. / "Cálculo" de Michael Spivak - Capítulos sobre integración y el Teorema Fundamental.
- **Physics:** "University Physics" by Young and Freedman - Kinematics chapters. / "Física Universitaria" de Young y Freedman - Capítulos de cinemática.
- **Numerical Methods:** "Numerical Recipes" by Press et al. - Numerical integration techniques. / "Recetas Numéricas" de Press et al. - Técnicas de integración numérica.

### Online Resources / Recursos en Línea
- [Khan Academy - Integral Calculus](https://www.khanacademy.org/math/integral-calculus) - Interactive integration lessons. / [Khan Academy - Cálculo Integral](https://www.khanacademy.org/math/integral-calculus) - Lecciones interactivas de integración.
- [3Blue1Brown - Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) - Visual intuition for integrals. / [3Blue1Brown - Esencia del Cálculo](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) - Intuición visual para integrales.
- [SciPy Documentation - Integration](https://docs.scipy.org/doc/scipy/reference/integrate.html) - `quad`, `trapezoid`, `simpson`, `cumulative_trapezoid`. / [Documentación de SciPy - Integración](https://docs.scipy.org/doc/scipy/reference/integrate.html) - `quad`, `trapezoid`, `simpson`, `cumulative_trapezoid`.

### Python Libraries / Librerías de Python
- **NumPy:** Numerical computing library used for mathematical operations. / Librería de cómputo numérico usada para operaciones matemáticas.
- **Matplotlib:** Visualization library used for creating plots. / Librería de visualización usada para crear gráficas.
- **SciPy:** `scipy.integrate` module for `quad`, `trapezoid`, `simpson`, and `cumulative_trapezoid`. / Módulo `scipy.integrate` para `quad`, `trapezoid`, `simpson` y `cumulative_trapezoid`.

---

## License / Licencia

This notebook is part of the **gw-learning** repository and is licensed under the **MIT License**. / Este notebook es parte del repositorio **gw-learning** y está bajo la **Licencia MIT**.

---

**File:** `week04_integration.ipynb`  
**Last Updated:** 2026-11-26  
**Author:** gw-learning
