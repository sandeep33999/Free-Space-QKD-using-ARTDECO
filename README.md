ARTDECO | Atmospheric Radiative Transfer & QKD Channel Analysis

<p align="center">
<strong>Atmospheric Optical Channel Modeling for Free-Space Optics, QKD & Telecom</strong>
<br>
<sub>Powered by ARTDECO v1.2.0 · Native Fortran Radiative Transfer · Molecular & Aerosol Physics</sub>
</p>

Project Overview

A portable, standalone integration of ARTDECO v1.2.0 (ARTDECO_V1.2.0) with ARTDECO_ALL_RESULTS.ipynb for comprehensive atmospheric radiative transfer and optical channel analysis.

The framework evaluates atmospheric transmission across five practical free-space optical and quantum communication wavelengths:

785 nm · 808 nm · 850 nm · 1310 nm · 1550 nm

It also supports broadband spectral analysis from 300–2550 nm, covering molecular gas absorption, Rayleigh scattering, aerosol extinction, atmospheric sensitivity, and polarization effects.

Key Capabilities
Module	Functionality
Atmospheric Modeling	Rayleigh scattering and molecular absorption
Gas Absorption	Native k-distribution libraries (gamesw_1–gamesw_5)
Aerosol Modeling	Built-in OPAC opac_waso70 aerosol model
QKD & Telecom	Five-channel optical depth, transmission and loss analysis
Broadband Analysis	Spectral transmittance from 300–2550 nm
Sensitivity Studies	CO₂, CH₄, O₂, H₂O and PWV variations
Polarization	Vector radiative transfer using the doad solver
Visualization	Publication-ready spectral and decomposition plots
Standalone implementation: Uses ARTDECO's native atmospheric, k-distribution and OPAC aerosol libraries. No libRadtran dependency and no synthetic optical-property overrides.
Repository Structure
text
ARTDECO_b23ph1019/
│
├── ARTDECO_ALL_RESULTS.ipynb
│   └── Main analysis notebook
│
├── ARTDECO_V1.2.0/
│   └── Fresh ARTDECO v1.2.0 installation
│
├── data/
│   ├── csv/
│   │   └── Generated numerical results
│   │
│   └── plots/
│       └── Generated PNG figures
│
└── README.md

Installation & Compilation
1. Python Environment

Requirements:

Python 3.7+
NumPy (1.x / 2.x)
Pandas
Matplotlib
Jupyter Notebook

Tested with Python 3.11 / 3.12.

2. ARTDECO v1.2.0 Compilation

For modern gfortran versions (GCC 10+), apply two compatibility fixes before compilation.

Fix 1 — Update the Makefile

File: ARTDECO_V1.2.0/src/Makefile

Add the following compiler flag to FFLAGS:

makefile
FFLAGS += -fallow-argument-mismatch


Fix 2 — Correct the comp_Bl argument list

File: ARTDECO_V1.2.0/src/trunc/trunc_deltafit.f90

Around line 227, correct the CALL comp_Bl(...) argument list to pass 8 arguments, matching the corresponding subroutine signature.

Compile ARTDECO:

bash
cd ARTDECO_V1.2.0/src
make


Verify successful compilation:

text
ARTDECO_V1.2.0/src/artdeco


The executable must exist before running the notebook.

Running the Notebook

Open:

text
ARTDECO_ALL_RESULTS.ipynb


Use Jupyter Notebook or VS Code.

Cell 1 — Path Configuration

Set the absolute path to your local ARTDECO installation:

python
ARTDECO_DIR = r"/path/to/your/ARTDECO_V1.2.0"


An empty or invalid path raises an error.

The notebook automatically creates:

text
data/csv/
data/plots/

Cell 2 — Execution Helpers

Initializes:

TARGET_CHANNELS
execute_artdeco()

The execution helper includes:

ARTDECO execution using -B and PYTHONDONTWRITEBYTECODE=1.
Removal of stale out/<run>/ outputs before rerunning.
Removal of duplicate .log files from the ARTDECO root directory.
Preservation of individual execution logs inside ARTDECO_V1.2.0/out/<run>/log/.
Analysis Workflow
Preliminary Check — Rayleigh Optical Depth Verification

Before the main analysis, the notebook performs a fresh ARTDECO mono simulation.

Configurable parameters:

python
CUSTOM_WAVELENGTHS_NM = [785.0, 808.0, 850.0, 1310.0, 1550.0]
CUSTOM_SZA_DEG = 10


The notebook:

Executes ARTDECO mono for each wavelength.
Reads Tot. Ray. Opacity directly from the generated .log file.
Calculates atmospheric transmittance.
Prints the results without saving any files.

Output parameters:

Parameter	Description
Wavelength (nm)	Optical channel wavelength
Optical Depth (τ)	Rayleigh optical depth
Transmittance (T)	Atmospheric transmission
Section 1 — QKD & Broadband Atmospheric Analysis
1A. Three-Condition QKD & Telecom Benchmark

Output: artdeco_qkd_three_conditions.csv

Evaluates optical depth, transmittance and atmospheric loss (dB) across all five QKD and telecom wavelengths.

Three atmospheric conditions:

Condition 1 — Pure Rayleigh Scattering

ARTDECO mono + disort.
Isolates Rayleigh scattering effects.

Condition 2 — Rayleigh + Molecular Gas Absorption

ARTDECO kdis.
gamesw_1 k-distribution.
Includes H₂O, CO₂, O₂ and O₃ absorption.

Condition 3 — Full Atmosphere with OPAC Aerosols

Built-in opac_waso70 water-soluble aerosol model.
Native mie3 solver.
interp = False.
H-G = False.
dm truncation.
TMS_correction = True.
Aerosol optical depth: τ₅₅₀ = 0.16.
Aerosol vertical distribution: 0–2 km.
1B. Broadband Transmittance Streaming

Output: artdeco_solar_spectrum_transmittance.csv

Computes broadband atmospheric transmittance across the 300–2550 nm spectral region.

Configurable spectral parameters:

python
WVL_MIN_NM = 300.0
WVL_MAX_NM = 2550.0
WVL_STEP_NM = 0.5


Execution workflow:

Ensures the native opac_waso70 mie3 anchor grid.
Computes each selected gamesw_1 wavelength.
Evaluates all three atmospheric conditions.
Streams each completed result directly into the CSV file.

This approach allows results to be written incrementally rather than waiting for the entire broadband calculation to finish.

1C. Broadband Visualization

Output directory: data/plots/

Generates two spectral visualization figures:

Figure	Description
artdeco_solar_spectrum_transmission.png	Broadband atmospheric transmission overlay
artdeco_three_panel_decomposition.png	Three-panel atmospheric physical decomposition

Plots are generated using the CSV outputs from Sections 1A and 1B.

Section 2 — Individual Gas Spectral Sensitivity

Task 1

Evaluates the individual spectral sensitivity of atmospheric absorption components.

Gas components:

CO₂
CH₄
O₂ / H₂O

Simulation configuration:

Spectral range: 700–1700 nm.
k-distribution: gamesw_2.

Produces individual spectral sensitivity plots for investigating the influence of atmospheric gas absorption on optical communication channels.

Section 3 — PWV Sweep & Atmospheric Profile Comparison

Task 2A

Investigates the influence of precipitable water vapor (PWV) on atmospheric optical transmission.

Includes:

Smooth PWV parameter sweep.
AFGL atmospheric climate profile comparison.
Evaluation across all five QKD and telecom wavelengths.
Section 4 — Continuous Spectral Transmittance vs. PWV

Task 2B

Computes continuous spectral transmittance curves over:

700–1700 nm

Compares atmospheric transmission across five different PWV levels to investigate water-vapor-dependent absorption features.

Section 5 — k-Distribution Parameterization Comparison

Task 3

Compares all five built-in ARTDECO k-distribution parameterizations:

text
gamesw_1
gamesw_2
gamesw_3
gamesw_4
gamesw_5


Evaluates differences in atmospheric spectral transmittance resulting from the selected k-distribution parameterization.

Section 6 — Vector Polarized Radiative Transfer

Task 4

Uses ARTDECO's native doad solver for vector polarized radiative transfer.

Investigated quantities:

Degree of Linear Polarization (DoLP).
Downward sky radiance.

This section extends the atmospheric analysis beyond scalar transmittance to investigate polarization-dependent radiative transfer.

Technology Stack
Component	Technology
Radiative Transfer	ARTDECO v1.2.0
Computational Engine	Fortran
Compiler	gfortran
Atmospheric Absorption	gamesw_1–gamesw_5
Aerosol Database	OPAC opac_waso70
Aerosol Scattering	Native mie3
Radiative Transfer Solvers	disort, doad
Data Processing	Python, NumPy, Pandas
Visualization	Matplotlib
Execution Environment	Jupyter Notebook

<p align="center">
<strong>ARTDECO v1.2.0 | Atmospheric Radiative Transfer & Optical Channel Analysis</strong>
<br>
<sub>Free-Space Optical Communication · Quantum Key Distribution · Telecom · Atmospheric Physics</sub>
</p>
