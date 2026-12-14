# Wearable Robotics Research

## Simulation-Based Evaluation of Hip-Assistance Timing and Magnitude During Rescue-Pulling Tasks

**Research Program:** CAHSI LREU 2026–2027  
**Last Updated:** November 25, 2026

### Project Overview

This CAHSI LREU research project investigates how robotic hip-assistance timing, assistance magnitude, and pulling conditions influence estimated hip-joint torque during simulated rescue-pulling tasks.

The project uses Python and a simplified biomechanical model to evaluate hypothetical wearable robotic assistance without requiring physical hardware.

### Research Objectives

- Develop and verify a simplified biomechanical model of rescue-pulling tasks.
- Estimate hip-joint torque under different postures and pulling conditions.
- Investigate how assistance timing and magnitude affect residual hip torque.
- Compare assisted and unassisted simulation results.
- Explore comparisons with publicly available experimental biomechanics datasets.

### Methodology

The current model uses a two-dimensional, quasi-static representation of the torso and hip joint.

| Parameter | Value |
|---|---|
| Torso length | 0.50 m |
| Torso mass | 30 kg |
| Pulling force | 100 N |
| Gravitational acceleration | 9.81 m/s² |
| Constant assistance magnitude | 10 N·m |
| Simulation duration | 5 seconds |
| Simulation time step | 0.01 seconds |

The simulation evaluates hypothetical forward and backward torso movements between 10° and 45° of lean.

The assistance model limits applied assistance to the required torque magnitude to prevent overcompensation.

Model verification includes analytical calculations, force-geometry checks, limiting cases, and assistance-control verification.

### Simulation Results

#### Time-Based Constant-Assistance Comparison

| Condition | Peak Torque (N·m) | Mean Absolute Torque (N·m) | Integrated Absolute Torque (N·m·s) |
|---|---:|---:|---:|
| Forward — Unassisted | 36.46 | 15.38 | 76.88 |
| Forward — Assisted | 26.46 | 7.22 | 36.09 |
| Backward — Unassisted | 87.38 | 77.11 | 385.56 |
| Backward — Assisted | 77.38 | 67.11 | 335.56 |

#### Percentage Reductions

| Metric | Forward Lean | Backward Lean |
|---|---:|---:|
| Peak absolute torque | 27.42% | 11.44% |
| Mean absolute torque | 53.05% | 12.97% |
| Integrated absolute torque | 53.05% | 12.97% |

Preliminary exploratory experiments also include early, middle, and late assistance timing, assistance magnitudes from 0 to 20 N·m, and pulling forces from 50 to 150 N.

These experiments will be expanded and standardized during the next research phase.

### Experimental Biomechanics Data

The Utah Manipulation and Locomotion (MeLLO) Data Library was identified as a potential source of experimental human-object interaction measurements.

Dataset repository: https://github.com/nluttmer1/MeLLO-Data-Library

Preliminary analysis focuses on Subject 1, Shopping Cart Trial 1, and includes:

- AddBiomechanics joint-angle and movement data.
- VICON motion-capture marker trajectories.
- dSpace force and torque signal extraction.
- Experimental sampling frequency and data-quality checks.
- Identification of synchronization pulses.

#### Synchronization Results

Three corresponding synchronization pulses were identified in the VICON and dSpace recordings.

| Measurement | Result |
|---|---:|
| Matching synchronization pulses | 3 |
| VICON motion-capture frequency | 100 Hz |
| VICON analog sampling frequency | 1,000 Hz |
| Estimated synchronization offset | 3.745057 s |
| Offset standard deviation | 1.162 ms |

These findings support preliminary temporal alignment between the motion-capture and force recordings.

Experimental measurements have not yet been incorporated into the hip-torque model or used to validate its predictions.

### Repository Structure

- `notebooks/` — Baseline simulations, model verification, and experimental data analysis.
- `results/` — Exported CSV files, quantitative results, and simulation figures.
- `src/` — Reserved for reusable Python modules.
- `data/raw/` — Experimental datasets maintained locally and excluded from Git tracking.
- `papers/` — Research literature and reference materials maintained locally.

### Software and Dependencies

- Python
- JupyterLab
- NumPy
- pandas
- Matplotlib
- SciPy
- h5py
- ezc3d

### Limitations

The current model uses assumed biomechanical parameters and prescribed movement trajectories. It does not incorporate detailed musculoskeletal dynamics, inertial effects, or experimentally validated exoskeleton behavior.

Numerical reductions in residual hip torque should not be interpreted as demonstrated reductions in muscle effort, metabolic expenditure, fatigue, or injury risk.

The experimental dataset requires further investigation of force calibration, coordinate conventions, trial alignment, and potential clock drift before integration into the simulation.

Shopping cart manipulation is also not directly equivalent to a rescue-pulling task.

### Future Work

| Timeline | Research Activities |
|---|---|
| January 18–25, 2027 | Implement phase-dependent assistance profiles. |
| January 25–February 1, 2027 | Conduct parameter sweeps for assistance timing, magnitude, pulling force, and slope. |
| February 1–8, 2027 | Perform sensitivity analysis of uncertain model assumptions. |
| February 8–15, 2027 | Finalize figures, documentation, research report, and poster. |

Additional work will investigate the integration of experimental movement and force measurements into the biomechanical model.

### Research Program

CAHSI Local Research Experience for Undergraduates (LREU), 2026–2027.

<<<<<<< HEAD
**Current Status:** Fall baseline simulation and verification completed. Preliminary experimental data analysis and synchronization offset estimation completed. Phase-dependent assistance evaluation and experimental data integration remain in development.
=======
**Status:** Preliminary simulation development and analysis.
### Research Progress — December 14, 2026

#### Experimental Data Analysis

- Processed experimental motion capture and force sensor
  data from the MeLLO dataset.
- Identified synchronization pulses between VICON and dSpace.
- Calculated a synchronization offset of approximately 3.745 seconds.
- Extracted and processed force signals from Shopping Cart Trial 1.
- Estimated experimental torso inclination using motion capture data.
- Aligned experimental movement and force signals for comparison.

#### Phase-Dependent Assistance

- Implemented eight assistance strategies across forward
  and backward leaning postures.
- Evaluated rectangular and smooth assistance profiles.
- Established a common assistance effort of 7 N·m·s.
- Completed numerical verification of all 16 conditions.

#### Latest Findings

- Constant assistance reduced forward peak torque by 3.94%.
- Middle-phase assistance reduced backward peak torque by 5.24%.
- Smooth middle assistance reduced backward peak torque by 4.74%.

These preliminary simulation results suggest that assistance
timing effectiveness depends on posture and torque distribution.

Experimental force units and coordinate conventions still
require verification before quantitative hip-torque validation.

**Current Status:** Baseline simulation, preliminary experimental
data processing, and phase-dependent assistance comparisons completed.

**Last Updated:** December 14, 2026.
>>>>>>> 1e1b133 (Complete experimental data processing and equal-effort assistance comparisons)
