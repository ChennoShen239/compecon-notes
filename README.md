# Computational Economics (Spring 2026)

Lecture slides, notes, and runnable Python/JAX notebooks for graduate **Computational Economics** at the School of Economics, Peking University (Spring 2026).

- **Course website:** <https://chennoshen239.github.io/compecon-notes/>
- **Lecturer:** Bo Li (Peking University)
- **Teaching Assistant:** Chen Gao

## Topics and JAX Implementations

| Module | Topic | Code & Slides |
| --- | --- | --- |
| 01 | Python and vectorization | [`materials/lec01/`](materials/lec01/) |
| 02 | Brock-Mirman growth model and dynamic programming | [`materials/lec02/Lecture2.ipynb`](materials/lec02/Lecture2.ipynb) |
| 03 | Real business cycle model in JAX | [`materials/lec03/lecture3.ipynb`](materials/lec03/lecture3.ipynb) |
| 04 | Aiyagari model and the endogenous grid method (EGM) | [`materials/lec04/aiyagari_jax.ipynb`](materials/lec04/aiyagari_jax.ipynb) |
| 05 | Krusell-Smith method | [`materials/lec05/KSMethod.ipynb`](materials/lec05/KSMethod.ipynb) |
| 06 | Quantitative public finance and overlapping generations | [`materials/lec06/`](materials/lec06/) |
| 07 | Structural estimation | [`materials/lec07/`](materials/lec07/) |
| 08 | Continuous-time heterogeneous-agent models (HACT) | [`materials/lec08/`](materials/lec08/) |
| 09 | Sequence-space Jacobians (SSJ) | [`materials/lec09/`](materials/lec09/) |
| 10 | Deep-learning solution methods for heterogeneous-agent models | [`materials/lec10/DLMethods.ipynb`](materials/lec10/DLMethods.ipynb), [`DLMethodsKS.ipynb`](materials/lec10/DLMethodsKS.ipynb) |
| Extras | HANK and parallel computing | [`materials/extras/`](materials/extras/) |

## Environment Setup

The Python/JAX environment is pinned in [`materials/env/pyproject.toml`](materials/env/pyproject.toml) (`uv.lock` included):

```bash
cd materials/env
uv sync
```

See the [online setup guide](https://chennoshen239.github.io/compecon-notes/setup.html) for details.

## Attribution

Course materials prepared by Bo Li and Chen Gao at Peking University for non-commercial educational use. All rights in the lecture slides and course materials remain with their authors.
