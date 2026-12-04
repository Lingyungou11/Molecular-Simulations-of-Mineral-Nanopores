# LAMMPS input files

This directory contains the LAMMPS input scripts used for Na-montmorillonite, Ca-montmorillonite, and the Al–OH and Si–O surfaces of kaolinite. The corresponding starting configurations are provided in [Atomic structures](../Atomic%20structures/README.md).

## GCMC hydration

Match the mineral and pore-width folders in the two directories. Place the matching initial structure and the supplied `SPCE.lammps` molecule template in the case working directory. For montmorillonite, run the three hydration stages in order from that directory. The Ca-MMT cases with nominal basal spacings of 40 and 70 Å also include the restart scripts and checkpoints used in the original runs.

## NVT molecular dynamics

Place the matching hydrated structure in the MD working directory and retain its filename. For Na-MMT, `input_02.lmp` runs the standard 300 K simulation, and `in.highfreq.lmp` runs the subsequent high-frequency simulation for diffusivity analysis. The latter reads `equilibrated_300K.data.lammps` and includes `frozen_sodium.inc`. For the nominal 70 Å Na-MMT case, diffusivity was calculated from the first 500 ps of the saved high-frequency production trajectory.

## Umbrella sampling

Copy the matching `PMF/windows/` folder from Atomic structures into the PMF working directory. Each row in `windows.dat` gives the window index, target distance in Å, and harmonic force constant in kcal mol⁻¹ Å⁻². Pass these values to the window script as `-var idx`, `-var h`, and `-var k`.
