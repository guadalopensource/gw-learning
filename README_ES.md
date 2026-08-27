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
├── README.md                  # Versión en inglés
├── README_ES.md               # Versión en español (este archivo)
├── LICENSE                   # Licencia MIT
├── .gitignore                # Reglas de git ignore
│
├── docs/                     # Documentación y notas
│   ├── physics_notes.md       # Conceptos y fórmulas de física
│   ├── data_science_notes.md # Técnicas de análisis de datos
│   └── resources.md          # Recursos y referencias de aprendizaje
│
├── notebooks/                # Notebooks de Jupyter por semana
│   ├── week01_trigonometry/   # Semana 1: Trigonometría
│   │   ├── semana1_trigonometria.ipynb
│   │   └── README.md
│   ├── week02_vectors/        # Semana 2: Vectores
│   │   ├── semana2_vectores.ipynb
│   │   └── README.md
│   ├── week03_calculus_diff/  # Semana 3: Cálculo Diferencial
│   │   ├── semana3_calculo_diferencial.ipynb
│   │   └── README.md
│   ├── week04_calculus_int/   # Semana 4: Cálculo Integral
│   │   ├── semana4_calculo_integral.ipynb
│   │   └── README.md
│   ├── week05_project_level0/# Semana 5: Proyecto Integrador Nivel 0
│   │   ├── proyecto_nivel0_simulador_planetario.ipynb
│   │   └── README.md
│   ├── week06_gravitation/   # Semana 6: Gravitación Newtoniana
│   │   ├── semana6_gravitacion.ipynb
│   │   └── gravitation_utils.py
│   ├── week07_energy_momentum/ # Semana 7: Energía y Momento Angular
│   │   ├── semana7_energia_momento.ipynb
│   │   └── README.md
│   ├── week08_kepler/         # Semana 8: Leyes de Kepler
│   │   ├── semana8_kepler.ipynb
│   │   └── README.md
│   ├── week09_project_level1/# Semana 9: Proyecto Integrador Nivel 1
│   │   ├── proyecto_nivel1_sistema_solar.ipynb
│   │   └── README.md
│   ├── week10_relativity/     # Semana 10: Relatividad Especial
│   │   ├── semana10_relatividad_especial.ipynb
│   │   └── relativity_utils.py
│   ├── week11_lorentz/        # Semana 11: Transformaciones de Lorentz
│   │   ├── semana11_lorentz_efectos.ipynb
│   │   └── README.md
│   └── week12_energy_rel/     # Semana 12: Energía Relativista
│       ├── semana12_energia_relativista.ipynb
│       └── proyecto_nivel2_relatividad.ipynb
│
├── modules/                  # Módulos de Python
│   ├── gravitation_utils.py  # Cálculos de gravitación
│   ├── relativity_utils.py  # Funciones de relatividad especial
│   └── gw_utils.py          # Utilidades para ondas gravitacionales
│
├── projects/                # Proyectos integradores
│   ├── level0_planetary_motion/
│   │   └── ...
│   ├── level1_solar_system/
│   │   └── ...
│   └── level2_relativity_explorer/
│       └── ...
│
├── data/                    # Datasets de ejemplo
│   ├── gwosc/               # Datos de GWOSC
│   └── simulations/         # Datos de simulaciones
│
└── references/              # Materiales de referencia
    ├── curso-astrofisica.pdf # Curso original de astrofísica
    └── papers/              # Artículos de investigación

```

## 🎓 Fases de Aprendizaje

### Fase 1: Fundamentos Matemáticos y Físicos (Semanas 1-12)
**Objetivo:** Refrescar fundamentos de física y matemáticas con aplicaciones computacionales.

| Semana | Tema | Enfoque | Entregables |
|--------|------|---------|-------------|
| 1 | Trigonometría | Funciones básicas, implementación en Python | `semana1_trigonometria.ipynb` |
| 2 | Vectores | Operaciones 2D/3D, implementación computacional | `semana2_vectores.ipynb`, funciones vectoriales |
| 3 | Cálculo Diferencial | Derivadas, aplicaciones a física | `semana3_calculo_diferencial.ipynb` |
| 4 | Cálculo Integral | Integrales, cálculos de área | `semana4_calculo_integral.ipynb` |
| 5 | **Proyecto Nivel 0** | Simulador de movimiento planetario | `proyecto_nivel0_simulador_planetario.ipynb` |
| 6 | Gravitación Newtoniana | Ley de gravitación universal | `semana6_gravitacion.ipynb`, `gravitation_utils.py` |
| 7 | Energía y Momento Angular | Energía en órbitas, 2da Ley de Kepler | `semana7_energia_momento.ipynb` |
| 8 | Leyes de Kepler | Movimiento planetario, mecánica orbital | `semana8_kepler.ipynb` |
| 9 | **Proyecto Nivel 1** | Simulador completo del sistema solar | `proyecto_nivel1_sistema_solar.ipynb` |
| 10 | Relatividad Especial | Postulados, transformaciones de Lorentz | `semana10_relatividad_especial.ipynb`, `relativity_utils.py` |
| 11 | Efectos de Lorentz | Dilatación temporal, contracción espacial | `semana11_lorentz_efectos.ipynb` |
| 12 | Energía y Momento Relativistas | Relación energía-momento | `semana12_energia_relativista.ipynb`, Proyecto Nivel 2 |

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


