# Data analysis scripts

This directory contains Jupyter notebooks and corresponding LAMMPS outputs that demonstrate the data analysis workflow, taking the Al–OH surface of kaolinite as an example.

- [Density](Density/) contains notebooks for average water density and local density profiles, with LAMMPS density outputs for six pore widths.
- [Diffusivity](Diffusivity/) contains notebooks for average and local in-plane diffusivity from mean-square displacement (MSD), with losslessly compressed water trajectories.
- [PMF_WHAM](PMF_WHAM/) contains the notebook for reconstructing the potential of mean force (PMF) using the weighted histogram analysis method (WHAM), with data from all 41 umbrella-sampling windows.

## Running the notebooks

Download or clone the repository and keep the folder structure intact. Open a notebook in Jupyter and run all cells in order. The default `INPUT_DIR = None` automatically locates the included data. The notebooks read the compressed files directly and save results to `outputs/`.

The notebooks require Python with Jupyter, NumPy, pandas, Matplotlib, and openpyxl.
