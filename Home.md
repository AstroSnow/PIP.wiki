Welcome to the (PIP) wiki (still under development)!

The (PIP) code is for performing numerical simulation of hydrodynamic (HD), magnetohydrodynamic (MHD) and partially-ionised two-fluid (PIP) equations. 

Key link are in the sidebar -------------------------------------------------------------------------------------------->

If you use the code, please cite Hillier+2016. If you use the ionisation routines, please cite Snow+2021.

***

## Partially ionised

The partially ionised solver is to investigate the interactions of a neutral fluid, and a charge-neutral ion electron plasma. These fluids are coupled using collisional terms that include thermal and velocity drift collisions (chosen in the settings file).

Details of the code and equations are available in Hillier et al 2016 (http://adsabs.harvard.edu/abs/2016A%26A...591A.112H).

***

## Required libraries

make

git

openmpi-bin

libopenmpi-dev

libhdf5-dev

libhdf5-openmpi-dev

gfortran

***

## HPC libraries

### DIRAC/COSMA7: 

module load gnu_comp/7.3.0

module load openmpi/3.0.1

module load parallel_hdf5/1.10.3

### ISCA

module load h5py/2.9.0-foss-2019a

module load foss/2019a

### NERSC/Perlmutter

module load cray-hdf5-parallel

module load cpu

_Note:_ when using the module `cray-hdf5-parallel`, the default compiler is `ftn`. The user must have `FC = ftn` in their `Makefile`, and add `DEBUG = -fallow-argument-mismatch -fopenmp` to compile correctly.

***

## List of publications

Murtas, Hillier & Snow (2024) _Kink instability of flux ropes in partially-ionised plasmas_
https://ui.adsabs.harvard.edu/abs/2024ApJ...977..108M/abstract

Murtas, Hillier & Snow (2022) _Collisional ionisation and recombination effects on coalescence instability in chromospheric partially ionised plasmas_  https://ui.adsabs.harvard.edu/abs/2022arXiv220511091M/abstract

Snow, Hillier, Murtas & Botha (2021) _Shock identification and classification in 2D MHD compressible turbulence -- Orszag-Tang vortex_ https://ui.adsabs.harvard.edu/abs/2021arXiv211102242S/abstract

Murtas, Hillier & Snow (2021) _Coalescence instability in chromospheric partially ionized plasmas_ https://ui.adsabs.harvard.edu/abs/2021PhPl...28c2901M/abstract

Snow & Hillier (2021), _Collisional ionisation, recombination, and ionisation potential in two-fluid slow-mode shocks: Analytical and numerical results_ https://ui.adsabs.harvard.edu/abs/2021A%26A...645A..81S/abstract

Snow & Hillier (2021) _Stability of two-fluid partially ionized slow-mode shock fronts_ https://ui.adsabs.harvard.edu/abs/2021MNRAS.506.1334S/abstract

Snow & Hillier (2020) _Mode conversion of two-fluid shocks in a partially-ionised, isothermal, stratified atmosphere_ https://ui.adsabs.harvard.edu/abs/2020A%26A...637A..97S/abstract

Hillier (2019) _Ion-neutral decoupling in the nonlinear Kelvin-Helmholtz instability: Case of field-aligned flow_ https://ui.adsabs.harvard.edu/abs/2019PhPl...26h2902H/abstract

Snow & Hillier (2019), _Intermediate shock sub-structures within a slow-mode shock occurring in partially ionised plasma_ https://ui.adsabs.harvard.edu/abs/2019A%26A...626A..46S/abstract

Hillier, Takasao & Nakamura (2016), _The formation and evolution of reconnection-driven, slow-mode shocks in a partially ionised plasma_ https://ui.adsabs.harvard.edu/abs/2016A%26A...591A.112H/abstract