# Complex physics

Two computational projects explore collective behavior in lattice models. The first tracks magnetization as temperature and interaction structure change. The second studies avalanche statistics in a driven sandpile.

## 1. Ising model

[Read the Ising model report](reports/ising_model.pdf)

| Experiment | What to look for |
| --- | --- |
| [Magnetization over time](notebooks/ising/01_magnetization.ipynb) | Initial transients and average magnetization at different temperatures |
| [System size](notebooks/ising/02_system_size.ipynb) | Magnetization curves across lattice sizes |
| [Random neighbors](notebooks/ising/03_random_neighbors.ipynb) | The effect of adding random connections |
| [Next-nearest neighbors](notebooks/ising/04_next_nearest_neighbors.ipynb) | The effect of extending local interactions |

## 2. Self-organized criticality

[Read the sandpile report](reports/self_organized_criticality.pdf)

1. [Compare lattice sizes](notebooks/sandpile/01_lattice_sizes.ipynb) to see how avalanche size distributions change with the grid.
2. [Inspect a larger lattice](notebooks/sandpile/02_large_lattice.ipynb) to examine the simulation at a side length of 400.
3. [Add grains at the edge](notebooks/sandpile/03_edge_driving.ipynb) to study how the driving location affects the results.

## Running the simulations

The Jupyter notebooks use Python, NumPy, Matplotlib and Numba. The sandpile analysis also uses SciPy. For a quick first run, start with the smaller lattice sizes before running the full sweeps.
