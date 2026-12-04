# Molecular Simulations of Mineral Nanopores

Code and data for the manuscript *Water Potential Reveals an Intrinsic Density–Diffusivity Relation in Porous Minerals* by Lingyun Gou, William J. Likos, and Ning Lu.

The study examines water density and in-plane diffusivity in nanopores formed by Na-montmorillonite, Ca-montmorillonite, and the Al–OH and Si–O surfaces of kaolinite.

## Repository contents

- [Atomic structures](Atomic%20structures/) — LAMMPS data files containing the starting configurations for the four mineral systems.
- [LAMMPS input files](LAMMPS%20input%20files/) — Input scripts and supporting files for hybrid GCMC/MD hydration, NVT molecular dynamics, and umbrella sampling.
- [Data analysis script](Data%20analysis%20script/) — Jupyter notebooks and corresponding LAMMPS outputs for calculating water density and in-plane diffusivity and reconstructing the potential of mean force (PMF) using the weighted histogram analysis method (WHAM). The notebooks use the Al–OH surface of kaolinite as a worked example.
- [Figure source data](Figure%20source%20data/) — Excel workbooks containing numerical data plotted in Fig. 2d and Figs. 3–6, with one workbook per figure.

## Getting started

To run a simulation, follow the [LAMMPS input instructions](LAMMPS%20input%20files/README.md) to match the input script with its starting configuration.

To run an analysis notebook, download or clone the repository and keep the folder structure intact so the notebook can locate the included data. Open the notebook in Jupyter and run all cells in order. The notebooks use NumPy, pandas, Matplotlib, and openpyxl.
