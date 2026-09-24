# Week 03: Differential Calculus and Wave Propagation
# Semana 03: Cálculo Diferencial y Propagación de Ondas

---

## Description / Descripción

This week introduces **differential calculus fundamentals** with a focus on **wave propagation** and **derivative rules**. We explore the relationship between frequency, wavelength, and wave speed, verify basic derivative formulas numerically, and implement reusable differentiation functions in Python. /
Esta semana introduce los **fundamentos del cálculo diferencial** con énfasis en la **propagación de ondas** y las **reglas de derivación**. Exploramos la relación entre frecuencia, longitud de onda y velocidad de onda, verificamos numéricamente fórmulas básicas de derivadas e implementamos funciones de derivación reutilizables en Python.

---

## Learning Objectives / Objetivos de Aprendizaje

- Understand the relationship between frequency, wavelength, and wave propagation speed. / Comprender la relación entre frecuencia, longitud de onda y velocidad de propagación.
- Calculate wave speed using `v = f·λ` and analyze how changes in frequency affect wavelength. / Calcular la velocidad de onda usando `v = f·λ` y analizar cómo los cambios en frecuencia afectan la longitud de onda.
- Apply the dot product to determine vector alignment. / Aplicar el producto escalar para determinar la alineación de vectores.
- Verify derivative formulas numerically using centered differences. / Verificar fórmulas de derivadas numéricamente usando diferencias centradas.
- Implement and test differentiation rules: power rule, product rule, quotient rule, and chain rule. / Implementar y probar reglas de derivación: regla de la potencia, del producto, del cociente y de la cadena.
- Visualize functions and their derivatives to understand rates of change. / Visualizar funciones y sus derivadas para comprender tasas de cambio.

---

## Exercises / Ejercicios

### Exercise 1.6: Wave Propagation / Ejercicio 1.6: Propagación de Ondas
- **Given / Datos:** Frequency `f = 100 Hz`, Wavelength `λ = 3×10⁶ m` / Frecuencia `f = 100 Hz`, Longitud de onda `λ = 3×10⁶ m`
- **Tasks / Tareas:**
  - a) Calculate wave propagation speed `v` / Calcular velocidad de propagación `v`
  - b) Determine new wavelength when frequency is doubled / Determinar nueva longitud de onda cuando la frecuencia se duplica

**Formulas Used / Fórmulas Utilizadas:**
- `v = f · λ` (wave speed) / `v = f · λ` (velocidad de onda)
- When frequency doubles, wavelength halves (inverse relationship) / Cuando la frecuencia se duplica, la longitud de onda se reduce a la mitad (relación inversa)

**Visualization / Visualización:**
- Sinusoidal wave plot showing amplitude vs position over 3 wavelengths / Gráfica de onda sinusoidal mostrando amplitud vs posición sobre 3 longitudes de onda

### Exercise 1.7: Dot Product of Vectors / Ejercicio 1.7: Producto Escalar de Vectores
- **Given / Datos:** Vector magnitudes `|A| = 5`, `|B| = 8`, angle `θ = 60°` / Magnitudes vectoriales `|A| = 5`, `|B| = 8`, ángulo `θ = 60°`
- **Tasks / Tareas:**
  - a) Calculate dot product `A·B` / Calcular producto escalar `A·B`
  - b) Verify that perpendicular vectors have zero dot product / Verificar que vectores perpendiculares tienen producto escalar cero

**Formulas Used / Fórmulas Utilizadas:**
- `A·B = |A|·|B|·cos(θ)` (dot product) / `A·B = |A|·|B|·cos(θ)` (producto escalar)
- For perpendicular vectors: `A·B = |A|·|B|·cos(90°) = 0` / Para vectores perpendiculares: `A·B = |A|·|B|·cos(90°) = 0`

### Exercise 1.8: Product Rule / Ejercicio 1.8: Regla del Producto
- **Given Function / Función Dada:** `f(x) = x³ · sin(x)` / `f(x) = x³ · sin(x)`
- **Tasks / Tareas:**
  - a) Find analytical derivative `f'(x)` / Encontrar derivada analítica `f'(x)`
  - b) Implement numerical derivative using centered differences / Implementar derivada numérica usando diferencias centradas
  - c) Compare analytical and numerical results at `x = π/2` / Comparar resultados analíticos y numéricos en `x = π/2`

**Formulas Used / Fórmulas Utilizadas:**
- **Product Rule:** `(u·v)' = u'·v + u·v'` / **Regla del Producto:** `(u·v)' = u'·v + u·v'`
- For `f(x) = x³ · sin(x)`: `f'(x) = 3x²·sin(x) + x³·cos(x)` / Para `f(x) = x³ · sin(x)`: `f'(x) = 3x²·sin(x) + x³·cos(x)`
- **Numerical Derivative:** `f'(x) ≈ (f(x+h) - f(x-h)) / (2h)` / **Derivada Numérica:** `f'(x) ≈ (f(x+h) - f(x-h)) / (2h)`

**Visualization / Visualización:**
- **Left Panel:** Function `f(x)` and its analytical derivative `f'(x)` / **Panel Izquierdo:** Función `f(x)` y su derivada analítica `f'(x)`
- **Right Panel:** Comparison of analytical vs numerical derivatives / **Panel Derecho:** Comparación de derivadas analíticas vs numéricas

### Basic Derivatives Verification / Verificación de Derivadas Básicas
- **Table of Functions / Tabla de Funciones:** sin(x), cos(x), tan(x), eˣ, ln(x), xⁿ
- **Method / Método:** Numerical verification using centered differences with `h = 10⁻⁶`
- **Output / Salida:** Analytical value, numerical value, and absolute error for each function at `x = 0.7`

**Formulas Used / Fórmulas Utilizadas:**
```
d/dx sin(x) = cos(x)
d/dx cos(x) = -sin(x)
d/dx tan(x) = sec²(x) = 1/cos²(x)
d/dx eˣ = eˣ
d/dx ln(x) = 1/x
d/dx xⁿ = n·xⁿ⁻¹
```

### Reusable Differentiation Functions / Funciones de Derivación Reutilizables
- **Power Rule Function:** `power_rule(n)` returns `d/dx xⁿ = n·xⁿ⁻¹` / **Función Regla de la Potencia:** `power_rule(n)` devuelve `d/dx xⁿ = n·xⁿ⁻¹`
- **Product Rule Function:** `product_rule(f, g, df, dg)` returns `(f·g)' = f'·g + f·g'` / **Función Regla del Producto:** `product_rule(f, g, df, dg)` devuelve `(f·g)' = f'·g + f·g'`
- **Quotient Rule Function:** `quotient_rule(f, g, df, dg)` returns `(f/g)' = (f'·g - f·g')/g²` / **Función Regla del Cociente:** `quotient_rule(f, g, df, dg)` devuelve `(f/g)' = (f'·g - f·g')/g²`
- **Chain Rule Function:** `chain_rule(f, g, dg)` for composed functions / **Función Regla de la Cadena:** `chain_rule(f, g, dg)` para funciones compuestas

**Test Cases / Casos de Prueba:**
- Power rule: `d/dx x⁵` at `x = 2` → expected: `80`
- Product rule: `d/dx [x³·sin(x)]` at `x = π/2` → expected: `≈ 7.402`
- Quotient rule: `d/dx [sin(x)/x]` at `x = 1` → verified against analytical result

---

## Prerequisites / Requisitos Previos

- Basic knowledge of Python. / Conocimientos básicos de Python.
- Familiarity with NumPy and Matplotlib. / Familiaridad con NumPy y Matplotlib.
- Understanding of basic trigonometric functions. / Comprensión de funciones trigonométricas básicas.
- Week 01 and Week 02 content (trigonometry, vectors, dot product). / Contenido de Semana 01 y Semana 02 (trigonometría, vectores, producto escalar).
- Basic understanding of derivatives and limits (recommended). / Comprensión básica de derivadas y límites (recomendado).

---

## How to Use / Cómo Usar

1. **Open the Notebook / Abrir el Notebook:**
   - Launch Jupyter Notebook or JupyterLab. / Iniciar Jupyter Notebook o JupyterLab.
   - Navigate to `notebboks/week03_calculus_diff/week03_calculus_diff.ipynb`. / Navegar a `notebboks/week03_calculus_diff/week03_calculus_diff.ipynb`.

2. **Run the Cells / Ejecutar las Celdas:**
   - Execute the cells in order (Cell → Run All). / Ejecutar las celdas en orden (Celda → Ejecutar Todas).
   - Bilingual explanations are provided in code comments. / Las explicaciones bilingües están en los comentarios del código.

3. **Interpret the Plots / Interpretar las Gráficas:**
   - **Exercise 1.6:** Sinusoidal wave showing amplitude vs position for 3 wavelengths. / **Ejercicio 1.6:** Onda sinusoidal mostrando amplitud vs posición para 3 longitudes de onda.
   - **Exercise 1.8 (Left):** Function `f(x) = x³·sin(x)` (blue) and its derivative `f'(x)` (red) with vertical line at `x = π/2`. / **Ejercicio 1.8 (Izquierdo):** Función `f(x) = x³·sin(x)` (azul) y su derivada `f'(x)` (rojo) con línea vertical en `x = π/2`.
   - **Exercise 1.8 (Right):** Analytical derivative (red solid) vs numerical derivative (green dashed) for comparison. / **Ejercicio 1.8 (Derecho):** Derivada analítica (rojo sólido) vs derivada numérica (verde punteado) para comparación.

---

## Visualizations / Visualizaciones

| Plot | Description / Descripción |
|------|---------------------------|
| **Wave Propagation (Ex. 1.6)** | Sinusoidal wave showing amplitude vs position over 3 wavelengths. / Onda sinusoidal mostrando amplitud vs posición sobre 3 longitudes de onda. |
| **Function and Derivative (Ex. 1.8, Left)** | Function `f(x) = x³·sin(x)` and its analytical derivative `f'(x) = 3x²·sin(x) + x³·cos(x)`. / Función `f(x) = x³·sin(x)` y su derivada analítica `f'(x) = 3x²·sin(x) + x³·cos(x)`. |
| **Analytical vs Numerical (Ex. 1.8, Right)** | Comparison of analytical (red) and numerical (green dashed) derivatives. / Comparación de derivadas analíticas (rojo) y numéricas (verde punteado). |

---

## Key Concepts / Conceptos Clave

- **Wave Speed (v):** The speed at which a wave propagates through a medium, calculated as `v = f·λ`. / **Velocidad de Onda (v):** Velocidad a la que una onda se propaga en un medio, calculada como `v = f·λ`.
- **Frequency-Wavelength Relationship:** Inverse relationship: doubling frequency halves wavelength (for constant speed). / **Relación Frecuencia-Longitud de Onda:** Relación inversa: duplicar la frecuencia reduce a la mitad la longitud de onda (para velocidad constante).
- **Dot Product:** Scalar value representing the alignment of two vectors, `A·B = |A|·|B|·cos(θ)`. Zero for perpendicular vectors. / **Producto Escalar:** Valor escalar que representa la alineación de dos vectores, `A·B = |A|·|B|·cos(θ)`. Cero para vectores perpendiculares.
- **Derivative:** Rate of change of a function; slope of the tangent line at a point. / **Derivada:** Tasa de cambio de una función; pendiente de la recta tangente en un punto.
- **Product Rule:** Derivative of a product: `(u·v)' = u'·v + u·v'`. / **Regla del Producto:** Derivada de un producto: `(u·v)' = u'·v + u·v'`.
- **Numerical Differentiation:** Approximation of derivatives using finite differences, `f'(x) ≈ (f(x+h) - f(x-h)) / (2h)`. / **Diferenciación Numérica:** Aproximación de derivadas usando diferencias finitas, `f'(x) ≈ (f(x+h) - f(x-h)) / (2h)`.
- **Power Rule:** Derivative of a power function: `d/dx xⁿ = n·xⁿ⁻¹`. / **Regla de la Potencia:** Derivada de una función potencia: `d/dx xⁿ = n·xⁿ⁻¹`.
- **Quotient Rule:** Derivative of a quotient: `(f/g)' = (f'·g - f·g')/g²`. / **Regla del Cociente:** Derivada de un cociente: `(f/g)' = (f'·g - f·g')/g²`.
- **Chain Rule:** Derivative of a composed function: `(f∘g)' = f'(g)·g'`. / **Regla de la Cadena:** Derivada de una función compuesta: `(f∘g)' = f'(g)·g'`.

---

## Mathematical Foundations / Fundamentos Matemáticos

### Wave Physics / Física de Ondas
The wave equation relates frequency (`f` in Hz), wavelength (`λ` in meters), and propagation speed (`v` in m/s):
```
v = f · λ
```
This fundamental relationship applies to all types of waves: electromagnetic, sound, gravitational, etc.

/ La ecuación de onda relaciona frecuencia (`f` en Hz), longitud de onda (`λ` en metros) y velocidad de propagación (`v` en m/s):
```
v = f · λ
```
Esta relación fundamental se aplica a todo tipo de ondas: electromagnéticas, sonoras, gravitacionales, etc.

### Derivative Rules / Reglas de Derivación

1. **Constant Rule:** `d/dx [c] = 0` / **Regla de la Constante:** `d/dx [c] = 0`
2. **Power Rule:** `d/dx [xⁿ] = n·xⁿ⁻¹` / **Regla de la Potencia:** `d/dx [xⁿ] = n·xⁿ⁻¹`
3. **Sum Rule:** `d/dx [f + g] = f' + g'` / **Regla de la Suma:** `d/dx [f + g] = f' + g'`
4. **Product Rule:** `d/dx [f·g] = f'·g + f·g'` / **Regla del Producto:** `d/dx [f·g] = f'·g + f·g'`
5. **Quotient Rule:** `d/dx [f/g] = (f'·g - f·g')/g²` / **Regla del Cociente:** `d/dx [f/g] = (f'·g - f·g')/g²`
6. **Chain Rule:** `d/dx [f(g(x))] = f'(g(x))·g'(x)` / **Regla de la Cadena:** `d/dx [f(g(x))] = f'(g(x))·g'(x)`

### Numerical Differentiation / Diferenciación Numérica
The centered difference method provides a second-order approximation:
```
f'(x) ≈ (f(x + h) - f(x - h)) / (2h)
```
where `h` is a small step size (typically `10⁻⁶` to `10⁻⁸`).

/ El método de diferencias centradas proporciona una aproximación de segundo orden:
```
f'(x) ≈ (f(x + h) - f(x - h)) / (2h)
```
donde `h` es un tamaño de paso pequeño (típicamente `10⁻⁶` a `10⁻⁸`).

---

## Notes / Notas

- The notebook uses **bilingual comments** (English/Spanish) in code cells. / El notebook utiliza comentarios bilingües (inglés/español) en las celdas de código.
- All variables are named in **English** for consistency. / Todas las variables están nombradas en inglés para consistencia.
- The numerical derivative uses `h = 10⁻⁶` as default; smaller values may improve accuracy but can introduce floating-point errors. / La derivada numérica usa `h = 10⁻⁶` por defecto; valores más pequeños pueden mejorar la precisión pero pueden introducir errores de punto flotante.
- Exercise 1.6 demonstrates that **wave speed remains constant** when frequency changes, affecting only the wavelength. / El Ejercicio 1.6 demuestra que la **velocidad de la onda permanece constante** cuando la frecuencia cambia, afectando solo la longitud de onda.
- Exercise 1.8 shows that **analytical and numerical derivatives match closely** for smooth, well-behaved functions. / El Ejercicio 1.8 muestra que las **derivadas analíticas y numéricas coinciden estrechamente** para funciones suaves y bien comportadas.
- The derivative verification table helps confirm that our numerical implementation correctly approximates analytical derivatives. / La tabla de verificación de derivadas ayuda a confirmar que nuestra implementación numérica aproxima correctamente las derivadas analíticas.
- Reusable differentiation functions (power_rule, product_rule, quotient_rule, chain_rule) can be used as building blocks for more complex derivative calculations. / Las funciones de derivación reutilizables (power_rule, product_rule, quotient_rule, chain_rule) pueden usarse como bloques de construcción para cálculos de derivadas más complejos.

---

## Educational Resources / Recursos Educativos

### Recommended Reading / Lecturas Recomendadas
- **Calculus:** "Calculus" by Michael Spivak - Comprehensive introduction to differential calculus. / "Cálculo" de Michael Spivak - Introducción completa al cálculo diferencial.
- **Physics:** "University Physics" by Young and Freedman - Wave motion and optics chapters. / "Física Universitaria" de Young y Freedman - Capítulos de movimiento ondulatorio y óptica.
- **Numerical Methods:** "Numerical Recipes" by Press et al. - Numerical differentiation techniques. / "Recetas Numéricas" de Press et al. - Técnicas de diferenciación numérica.

### Online Resources / Recursos en Línea
- [Khan Academy - Calculus](https://www.khanacademy.org/math/calculus-1) - Interactive calculus lessons. / [Khan Academy - Cálculo](https://www.khanacademy.org/math/calculus-1) - Lecciones interactivas de cálculo.
- [3Blue1Brown - Calculus Series](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) - Visual intuition for derivatives. / [3Blue1Brown - Serie de Cálculo](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) - Intuición visual para derivadas.
- [HyperPhysics - Waves](http://hyperphysics.phy-astr.gsu.edu/hbase/waves/wavcon.html) - Wave concepts and formulas. / [HyperPhysics - Ondas](http://hyperphysics.phy-astr.gsu.edu/hbase/waves/wavcon.html) - Conceptos y fórmulas de ondas.

### Python Libraries / Librerías de Python
- **NumPy:** Numerical computing library used for mathematical operations. / Librería de cómputo numérico usada para operaciones matemáticas.
- **Matplotlib:** Visualization library used for creating plots. / Librería de visualización usada para crear gráficas.

---

## License / Licencia

This notebook is part of the **gw-learning** repository and is licensed under the **MIT License**. / Este notebook es parte del repositorio **gw-learning** y está bajo la **Licencia MIT**.

---

**File:** `week03_calculus_diff.ipynb`  
**Last Updated:** 2026-09-24  
**Author:** gw-learning
