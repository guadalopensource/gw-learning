# 🌌 Aprendizaje GW: Viaje Científico hacia los Datos de Ondas Gravitacionales

[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Estado: Activo](https://img.shields.io/badge/estado-activo-brightgreen.svg)](https://ask.igwn.org/)

**🌍 Languages / Idiomas:** [English](README.md)   [Español](README_ES.md)

---

## 📌 Acerca de Este Repositorio

Este repositorio documenta el **viaje de aprendizaje personal** hacia el fascinante mundo de la **Astronomía de Ondas Gravitacionales y Ciencia de Datos**, con el objetivo de contribuir a la comunidad de [IGWN (International Gravitational-Wave Observatory Network)](https://ask.igwn.org/).

### 🎯 Propósito

Este es un **camino de aprendizaje estructurado** que combina:
- **Fundamentos de física** (de un curso personalizado de matemáticas para astrofísica)
- **Habilidades de ingeniería de datos** (Python, análisis de datos, machine learning)
- **Ciencia de datos de ondas gravitacionales** (GWOSC, LIGO, Virgo, KAGRA)
- **Contribución comunitaria** (ask.igwn.org, proyectos de código abierto)

El viaje está dividido en **4 fases durante 12 meses**, con aproximadamente **6 horas de dedicación semanal**.

---

## 🚀 Estructura del Proyecto

```

gw-learning/
├── AGENTS.md                 # Convenciones, registro de progreso e instrucciones para agentes
├── CHANGELOG.md              # Historial del repositorio
├── README.md                 # Versión en inglés
├── README_ES.md              # Este archivo (español)
├── LICENSE                   # Licencia MIT
├── requirements.txt          # Dependencias fijadas (desde gw-env)
├── .gitignore                # Reglas de git ignore
├── gw-env/                   # Entorno virtual de Python (git-ignored)
│
└── notebooks/                # Notebooks de Jupyter por semana (una carpeta por semana)
    ├── week01_trigonometry/  # Semana 1: Trigonometría y Operaciones Vectoriales
    │   ├── week01_trigonometry.ipynb
    │   └── README.md
    ├── week02_vectors/       # Semana 2: Vectores en Física y Movimiento Gravitacional
    │   ├── week02_vectors.ipynb
    │   └── README.md
    ├── week03_calculus_diff/ # Semana 3: Cálculo Diferencial y Propagación de Ondas
    │   ├── week03_calculus_diff.ipynb
    │   └── README.md
    └── week04_integration/   # Semana 4: Cálculo Integral e Integración Numérica
        ├── week04_integration.ipynb
        └── README.md

# Planificado (aún no creado):
#   modules/    — módulos Python reutilizables (gravitation_utils.py, gw_utils.py, ...)
#   projects/   — proyectos integradores (level0_planetary_motion, level1_solar_system, ...)
#   data/       — datasets de ejemplo (gwosc/, simulations/)
#   references/ — curso-astrofisica.pdf, papers/

```

## 🎓 Fases de Aprendizaje

### Fase 1: Fundamentos Matemáticos y Físicos (Semanas 1-12)
**Objetivo:** Refrescar fundamentos de física y matemáticas con aplicaciones computacionales.

| Semana | Tema | Enfoque | Entregables |
|--------|------|---------|-------------|
| 1 | Trigonometría y Operaciones Vectoriales | Funciones básicas, producto escalar, implementación en Python | `week01_trigonometry.ipynb` |
| 2 | Vectores en Física | Operaciones 2D/3D, movimiento circular, velocidad de escape | `week02_vectors.ipynb`, funciones vectoriales |
| 3 | Cálculo Diferencial y Ondas | Derivadas, propagación de ondas, diferenciación numérica | `week03_calculus_diff.ipynb` |
| 4 | Cálculo Integral e Integración Numérica | Integrales, cinemática, métodos de cuadratura | `week04_integration.ipynb` |
| 5 | **Proyecto Nivel 0** | Simulador de movimiento planetario | `proyecto_nivel0_simulador_planetario.ipynb` |
| 6-12 | Gravitación Newtoniana, Leyes de Kepler, Relatividad Especial | Fundamentos de física | Notebooks semanales + proyectos |

### Fase 2: Física de Ondas Gravitacionales (Semanas 13-24)
**Objetivo:** Dominar la teoría de las ondas gravitacionales y su detección.

- Fundamentos de Relatividad General
- Teoría de ondas gravitacionales
- Principios de detección (LIGO, Virgo, KAGRA)
- Agujeros negros y objetos compactos

### Fase 3: Ingeniería de Datos para GW (Semanas 25-36)
**Objetivo:** Aplicar habilidades de ciencia de datos al análisis de datos de ondas gravitacionales.

- Acceso y análisis de datos de GWOSC
- Herramientas GWpy, Bilby, PyCBC
- Machine learning para detección de señales
- Visualización de datos y pipelines

### Fase 4: Contribución Comunitaria (Semanas 37-48+)
**Objetivo:** Convertirse en un contribuidor activo de la comunidad GW.

- Participación en [ask.igwn.org](https://ask.igwn.org/)
- Contribuciones a proyectos de código abierto de GW
- Colaboración con investigadores de IGWN
- Desarrollo de herramientas para la comunidad

---

## 🛠️ Stack Técnico

### Tecnologías Principales
- **Lenguaje:** Python 3.8+
- **Notebooks:** Jupyter Notebook / JupyterLab
- **Control de Versiones:** Git & GitHub

### Librerías Clave

| Categoría | Librerías | Propósito |
|-----------|-----------|-----------|
| Numérico | NumPy, SciPy | Computaciones matemáticas, resolución de EDP |
| Visualización | Matplotlib, Seaborn, Plotly | Graficación de datos y funciones |
| Análisis de Datos | Pandas | Manipulación y análisis de datos |
| Análisis GW | GWpy, Bilby, PyCBC | Análisis de datos de ondas gravitacionales |
| Machine Learning | Scikit-learn, TensorFlow | Detección de señales, clasificación |
| Animación | Matplotlib Animation | Visualizaciones dinámicas |

### Entorno de Desarrollo

```
bash
# Crear entorno virtual
python -m venv gw-env

# Activar (Linux/Mac)
source gw-env/bin/activate

# Activar (Windows)
gw-env\Scripts\activate

# Instalar dependencias principales
pip install numpy scipy matplotlib jupyter pandas

# Instalar paquetes específicos de GW
pip install gwpy bilby pycbc astropy
```
## 📖 Cómo Usar Este Repositorio

### Para Estudiantes

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/guadalopensource/gw-learning.git
   cd gw-learning

---

## 🌍 Recursos de Aprendizaje

### Recursos Oficiales
- [Foro de Discusión IGWN](https://ask.igwn.org/) - Discusiones comunitarias
- [GWOSC (Centro de Ciencia Abierta de Ondas Gravitacionales)](https://gwosc.org/) - Datos abiertos y tutoriales
- [Colaboración Científica LIGO](https://www.ligo.org/) - Sitio oficial de LIGO
- [Colaboración Virgo](https://www.virgo-gw.eu/) - Sitio oficial de Virgo
- [KAGRA](https://gwcenter.icrr.u-tokyo.ac.jp/en/) - Detector japonés

### Recursos Educativos
- [Caminos de Aprendizaje GWOSC](https://gwosc.org/tutorials/) - Tutoriales paso a paso
- [Tutoriales de Análisis de Datos LIGO](https://www.ligo.caltech.edu/page/ligo-data) - Guías de análisis de datos
- [Talleres de Datos Abiertos](https://ask.igwn.org/c/open-data-workshop/5) - Talleres comunitarios

### Libros Recomendados
- "Gravitational-Wave Physics and Astronomy" - Jolien D.E. Creighton & Warren G. Anderson
- "Computational Physics" - Nicholas J. Giordano
- "Data Analysis for Scientists and Engineers" - Edward L. Robinson

## 🤝 Comunidad y Soporte

### Únete a la Conversación
- **ask.igwn.org:** [Categoría de Análisis de Datos](https://ask.igwn.org/c/data-analysis/6)
- **Twitter:** Sigue [@LIGO](https://twitter.com/LIGO), [@ego_virgo](https://twitter.com/ego_virgo)

### Obtén Ayuda
1. **Revisa la documentación** en este repositorio
2. **Busca en ask.igwn.org** preguntas similares
3. **Haz una nueva pregunta** en la categoría apropiada
4. **Revisa los tutoriales de GWOSC** para preguntas de análisis de datos

## 📜 Licencia

Este proyecto está licenciado bajo la **Licencia MIT** - ver el archivo [LICENSE](LICENSE) para más detalles.

## 🙏 Reconocimientos

- **Comunidad IGWN:** Por proporcionar datos abiertos y recursos educativos
- **Equipo GWOSC:** Por mantener el Centro de Ciencia Abierta de Ondas Gravitacionales
- **Colaboraciones LIGO/Virgo/KAGRA:** Por avanzar en la astronomía de ondas gravitacionales
- **Comunidad de Código Abierto:** Por desarrollar las herramientas utilizadas en este proyecto

## 📧 Contacto

**Ander DE ABRISQUETA RANGEL**

- GitHub: [guadalopensource](https://github.com/guadalopensource)
- ask.igwn.org: [Perfil](https://ask.igwn.org/)
- Repositorio: [guadalopensource/gw-learning](https://github.com/guadalopensource/gw-learning)


