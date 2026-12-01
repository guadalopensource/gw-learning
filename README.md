# 🌌 GW Learning: Gravitational Wave Data Science Journey

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Status: Active](https://img.shields.io/badge/status-active-brightgreen.svg)](https://ask.igwn.org/)

**🌍 Languages / Idiomas:** [English](README.md)   [Español](README_ES.md)

---

## 📌 About This Repository

This repository documents my personal learning journey into the fascinating world of **Gravitational Wave (GW) Astronomy and Data Science**, with the goal of contributing to the [IGWN (International Gravitational-Wave Observatory Network)](https://ask.igwn.org/) community.

### 🎯 Purpose

This is a **structured learning path** that combines:
- **Physics fundamentals** (from a custom astrophysics math course)
- **Data engineering skills** (Python, data analysis, machine learning)
- **Gravitational wave data science** (GWOSC, LIGO, Virgo, KAGRA)
- **Community contribution** (ask.igwn.org, open-source projects)

The journey is divided into **4 phases over 12 months**, with approximately **6 hours of weekly dedication**.

---

## 🚀 Project Structure

```
gw-learning/
├── AGENTS.md                 # Conventions, progress log, and agent instructions
├── CHANGELOG.md              # Release-style history of the repository
├── README.md                 # This file (English)
├── README_ES.md              # Spanish version
├── LICENSE                   # MIT License
├── requirements.txt          # Pinned dependencies (from gw-env)
├── .gitignore                # Git ignore rules
├── gw-env/                   # Python virtual environment (git-ignored)
│
└── notebooks/                # Jupyter notebooks by week (one folder per week)
    ├── week01_trigonometry/  # Week 1: Trigonometry & Vector Operations
    │   ├── week01_trigonometry.ipynb
    │   └── README.md
    ├── week02_vectors/       # Week 2: Vectors in Physics & Gravitational Motion
    │   ├── week02_vectors.ipynb
    │   └── README.md
    ├── week03_calculus_diff/ # Week 3: Differential Calculus & Wave Propagation
    │   ├── week03_calculus_diff.ipynb
    │   └── README.md
    └── week04_integration/   # Week 4: Integral Calculus & Numerical Integration
        ├── week04_integration.ipynb
        └── README.md

# Planned (not yet created):
#   modules/   — reusable Python modules (gravitation_utils.py, gw_utils.py, ...)
#   projects/  — integrator projects (level0_planetary_motion, level1_solar_system, ...)
#   data/      — sample datasets (gwosc/, simulations/)
#   references/ — curso-astrofisica.pdf, papers/
```

## 🎓 Learning Phases

### Phase 1: Mathematical and Physical Foundations (Weeks 1-12)
**Objective:** Refresh physics and mathematics fundamentals with computational applications.

| Week | Topic | Focus | Deliverables |
|------|-------|-------|--------------|
| 1 | Trigonometry & Vector Operations | Basic functions, dot product, Python implementation | `week01_trigonometry.ipynb` |
| 2 | Vectors in Physics | 2D/3D operations, circular motion, escape velocity | `week02_vectors.ipynb`, vector functions |
| 3 | Differential Calculus & Waves | Derivatives, wave propagation, numerical differentiation | `week03_calculus_diff.ipynb` |
| 4 | Integral Calculus & Numerical Integration | Integrals, kinematics, quadrature methods | `week04_integration.ipynb` |
| 5 | **Level 0 Project** | Planetary motion simulator | `proyecto_nivel0_simulador_planetario.ipynb` |
| 6-12 | Newtonian Gravitation, Kepler's Laws, Special Relativity | Physics fundamentals | Weekly notebooks + projects |

### Phase 2: Gravitational Wave Physics (Weeks 13-24)
- General Relativity fundamentals
- Gravitational wave theory
- Detection principles (LIGO, Virgo, KAGRA)
- Black holes and compact objects

### Phase 3: Data Engineering for GW (Weeks 25-36)
- GWOSC data access and analysis
- GWpy, Bilby, PyCBC tools
- Machine learning for signal detection
- Data visualization and pipelines

### Phase 4: Community Contribution (Weeks 37-48+)
- Participation in [ask.igwn.org](https://ask.igwn.org/)
- Contributions to open-source GW projects
- Collaboration with IGWN researchers
- Development of tools for the community

---

## 🛠️ Technical Stack

### Core Technologies
- **Language:** Python 3.8+
- **Notebooks:** Jupyter Notebook / JupyterLab
- **Version Control:** Git & GitHub

### Key Libraries

| Category | Libraries | Purpose |
|----------|-----------|---------|
| Numerical | NumPy, SciPy | Mathematical computations, ODE solving |
| Visualization | Matplotlib, Seaborn, Plotly | Data and function plotting |
| Data Analysis | Pandas | Data manipulation and analysis |
| GW Analysis | GWpy, Bilby, PyCBC | Gravitational wave data analysis |
| Machine Learning | Scikit-learn, TensorFlow | Signal detection, classification |
| Animation | Matplotlib Animation | Dynamic visualizations |

### Development Environment Setup
```
bash
# Create virtual environment
python -m venv gw-env

# Activate (Linux/Mac)
source gw-env/bin/activate

# Activate (Windows)
gw-env\Scripts\activate

# Install core dependencies
pip install numpy scipy matplotlib jupyter pandas

# Install GW-specific packages
pip install gwpy bilby pycbc astropy
```

## 📖 How to Use This Repository

### For Learners
1. **Clone the repository:**
   ```bash
   git clone https://github.com/guadalopensource/gw-learning.git
   cd gw-learning

---

## 🌍 Learning Resources

### Official Resources
- [IGWN Discussion Forum](https://ask.igwn.org/) - Community discussions
- [GWOSC (Gravitational Wave Open Science Center)](https://gwosc.org/) - Open data and tutorials
- [LIGO Scientific Collaboration](https://www.ligo.org/) - Official LIGO website
- [Virgo Collaboration](https://www.virgo-gw.eu/) - Official Virgo website
- [KAGRA](https://gwcenter.icrr.u-tokyo.ac.jp/en/) - Japanese detector

### Educational Resources
- [GWOSC Learning Paths](https://gwosc.org/tutorials/) - Step-by-step tutorials
- [LIGO Data Analysis Tutorials](https://www.ligo.caltech.edu/page/ligo-data) - Data analysis guides
- [Open Data Workshops](https://ask.igwn.org/c/open-data-workshop/5) - Community workshops

### Recommended Books
- "Gravitational-Wave Physics and Astronomy" - Jolien D.E. Creighton & Warren G. Anderson
- "Computational Physics" - Nicholas J. Giordano
- "Data Analysis for Scientists and Engineers" - Edward L. Robinson

## 🤝 Community and Support

### Join the Conversation
- **ask.igwn.org:** [Data Analysis Category](https://ask.igwn.org/c/data-analysis/6)
- **Twitter:** Follow [@LIGO](https://twitter.com/LIGO), [@ego_virgo](https://twitter.com/ego_virgo)

### Get Help
1. Check the documentation in this repository
2. Search ask.igwn.org for similar questions
3. Ask a new question in the appropriate category
4. Review GWOSC tutorials for data analysis questions

## 📜 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **IGWN Community:** For providing open data and educational resources
- **GWOSC Team:** For maintaining the Gravitational Wave Open Science Center
- **LIGO/Virgo/KAGRA Collaborations:** For advancing gravitational wave astronomy
- **Open Source Community:** For developing the tools used in this project

## 📧 Contact

**Ander DE ABRISQUETA RANGEL**

- GitHub: [guadalopensource](https://github.com/guadalopensource)
- ask.igwn.org: [Profile](https://ask.igwn.org/)
- Repository: [guadalopensource/gw-learning](https://github.com/guadalopensource/gw-learning)
