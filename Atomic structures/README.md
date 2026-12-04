# Atomic structures

This directory contains LAMMPS structure data files for Na-montmorillonite (`Na_MMT`), Ca-montmorillonite (`Ca_MMT`), and kaolinite with Al–OH (`Kaolinite_Al_OH`) or Si–O (`Kaolinite_Si_O`) surfaces facing the pore. These files can be opened directly in OVITO for visualization.

- **`GCMC/`** contains the initial configurations for hybrid GCMC/MD hydration.
- **`MD/`** contains the hydrated configurations used to start fixed-water-population NVT simulations (T=300 K). For Na-MMT, `data.04.lammps` starts the standard 300 K NVT run, and `equilibrated_300K.data.lammps` starts the subsequent high-frequency run for diffusivity analysis. For Ca-MMT and both kaolinite systems, high-frequency sampling was included in the original NVT production runs, so a single MD starting configuration is provided per pore width.
- **`PMF/`** contains single-surface substrate files and window-specific initial configurations (`windows/init.*.lammps`) for umbrella sampling of one water molecule.

For montmorillonite, `basal_15A_H_8.57A` denotes a nominal basal spacing of 15 Å and a surface-to-surface pore width H of 8.57 Å. For kaolinite, `H_12A` denotes a surface-to-surface pore width of 12 Å.

The `timestep` entry in a data-file header records the simulation step at which the file was written. For example, a kaolinite structure written after 6 ns of GCMC/MD hydration is used as the initial configuration for the subsequent 5 ns NVT simulation.
