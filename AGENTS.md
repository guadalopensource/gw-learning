# AGENTS.md — gw-learning

This file is the single source of truth for anyone (human or AI agent) working on this
repository. It records the project conventions and the running log of what has been built.

---

## 1. What this repository is

`gw-learning` is a personal learning journal for **gravitational-wave astronomy and data
science**. Each week produces a self-contained Jupyter notebook plus a bilingual README
inside `notebooks/`. The long-term goal is to reach IGWN / GWOSC community contribution.

- **Primary language of code and variables:** English.
- **Documentation language:** bilingual English / Spanish (every section appears in both).
- **License:** MIT.

---

## 2. Repository layout (actual)

```
gw-learning/
├── AGENTS.md                  # this file — conventions + progress log
├── CHANGELOG.md               # release-style history of the repo
├── README.md                  # project overview (English)
├── README_ES.md               # project overview (Spanish)
├── LICENSE                    # MIT
├── requirements.txt           # pinned dependencies (generated from gw-env)
├── .gitignore
├── gw-env/                    # Python virtual environment (do not commit)
└── notebooks/                 # one subdirectory per week
    ├── week01_trigonometry/
    │   ├── week01_trigonometry.ipynb
    │   └── README.md
    ├── week02_vectors/
    │   ├── week02_vectors.ipynb
    │   └── README.md
    ├── week03_calculus_diff/
    │   ├── week03_calculus_diff.ipynb
    │   └── README.md
    └── week04_integration/
        ├── week04_integration.ipynb
        └── README.md
```

> Note: the directory is `notebooks/` (not `notebooks/`). Older commits may still
> reference the misspelled name — always use `notebooks/` going forward.

---

## 3. Week conventions

### 3.1 Directory and file naming

- Directory: `notebooks/weekNN_topic/` where `NN` is the zero-padded week number
  (`01`, `02`, …) and `topic` is a short English slug with underscores
  (e.g. `week04_integration`).
- Notebook: `weekNN_topic.ipynb` — same name as the directory.
- README: `README.md` inside the week directory.

### 3.2 Exercise numbering

Exercises are numbered continuously across weeks, prefixed `1.`:

| Week | Exercises |
|------|-----------|
| 01   | 1.1 – 1.2 |
| 02   | 1.3 – 1.5 |
| 03   | 1.6 – 1.8 |
| 04   | 1.9 – 1.10 |
| 05+  | continue from the last number used |

### 3.3 Notebook structure

Every notebook follows the same cell pattern:

1. **Markdown** — title (bilingual), topic intro, libraries used.
2. **Code** — imports (`numpy`, `matplotlib.pyplot`, plus week-specific ones like `scipy.integrate`).
3. For each exercise:
   - **Markdown** — exercise heading (bilingual), theory block (EN / ES), given data, tasks.
   - **Code** — computation with bilingual inline comments.
   - **Code** — visualization (`plt.show()`), with bilingual title/labels where it adds value.
4. **Markdown + Code** — reusable functions defined and tested at the end.

### 3.4 README template (per week)

Every week README must contain these sections, in this order, all bilingual (EN / ES):

1. `# Week NN: Title / Semana NN: Título`
2. `## Description / Descripción`
3. `## Learning Objectives / Objetivos de Aprendizaje`
4. `## Exercises / Ejercicios` — one subsection per exercise with Given / Tasks / Formulas / Visualization
5. `## Prerequisites / Requisitos Previos`
6. `## How to Use / Cómo Usar` — path must reference `notebooks/weekNN_topic/weekNN_topic.ipynb`
7. `## Visualizations / Visualizaciones` — table of plots
8. `## Key Concepts / Conceptos Clave`
9. `## Mathematical Foundations / Fundamentos Matemáticos` (optional but recommended)
10. `## Notes / Notas`
11. `## Educational Resources / Recursos Educativos` (optional)
12. `## License / Licencia`
13. Footer: `**File:** …  **Last Updated:** YYYY-MM-DD  **Author:** gw-learning`

### 3.5 Code style

- Variables, functions, and comments in **English** (comments may be bilingual ES/EN).
- Use `snake_case` for variables and functions.
- Imports at the top of the first code cell only.
- Print statements should be bilingual or Spanish-first since the user reads Spanish.
- Always close plots with `plt.show()`.

---

## 4. Environment

- Virtual environment lives in `gw-env/` (already created, git-ignored).
- Activate with `source gw-env/bin/activate` (Linux/macOS) or `gw-env\Scripts\activate` (Windows).
- To run a notebook's code headlessly:
  ```bash
  ./gw-env/bin/python -c "
  import json, matplotlib; matplotlib.use('Agg')
  nb = json.load(open('notebooks/weekNN_topic/weekNN_topic.ipynb'))
  exec('\n'.join(''.join(c['source']) for c in nb['cells'] if c['cell_type']=='code'))
  "
  ```
- After adding a dependency: `./gw-env/bin/pip freeze > requirements.txt`.

---

## 5. Git conventions

- Default branch for PRs: `main`. Current working branch: `dev`.
- Commit messages in English, imperative mood, short.
- Always commit the week directory (`notebook + README`) together.
- Update `CHANGELOG.md` in the same commit when a week is added.
- Update this `AGENTS.md` progress log (section 6) in the same commit.

---

## 6. Progress log / Registro de progreso

This table is the running record of what has been delivered. **Update it every time a
new week is added.**

| Week | Directory | Topic | Exercises | Status | Date |
|------|-----------|-------|-----------|--------|------|
| 01 | `notebooks/week01_trigonometry/` | Trigonometry & Vector Operations | 1.1 – 1.2 | done | 2026-08-31 |
| 02 | `notebooks/week02_vectors/` | Vectors in Physics & Gravitational Motion | 1.3 – 1.5 | done | 2026-09-15 |
| 03 | `notebooks/week03_calculus_diff/` | Differential Calculus & Wave Propagation | 1.6 – 1.8 | done | 2026-09-24 |
| 04 | `notebooks/week04_integration/` | Integral Calculus & Numerical Integration | 1.9 – 1.10 | done | 2026-11-26 |
| 05 | — | (next) | 1.11+ | planned | — |

---

## 7. Checklist: adding a new week

When asked to create week NN:

- [ ] `mkdir notebooks/weekNN_topic/`
- [ ] Create `weekNN_topic.ipynb` with the cell pattern from section 3.3.
- [ ] Create `README.md` with the template from section 3.4.
- [ ] Verify the notebook runs end-to-end with `gw-env` (section 4).
- [ ] Update this file's progress log (section 6).
- [ ] Update `CHANGELOG.md`.
- [ ] Update the week table in `README.md` and `README_ES.md` (Phase 1 table).
- [ ] Commit everything together on `dev`.
