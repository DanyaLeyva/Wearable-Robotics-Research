# Wearable Robotics Research

## Simulation-Based Evaluation of Hip Assistance During Rescue-Pulling Tasks

### Project Overview

This CAHSI LREU research project investigates how robotic hip-assistance timing, assistance magnitude, and pulling conditions influence estimated hip-joint torque during simulated rescue-pulling tasks.

The project uses Python and a simplified biomechanical model to evaluate hypothetical wearable robotic assistance without requiring physical hardware.

### Research Objectives

- Develop a simplified biomechanical model of a rescue-pulling task.
- Estimate hip-joint torque under different pulling conditions.
- Investigate how assistance timing and magnitude affect residual hip torque.
- Compare assisted and unassisted simulation results.
- Explore comparison with publicly available biomechanics datasets.

### Methodology

The initial model uses a two-dimensional, quasi-static representation of the torso and hip joint.

Current assumed parameters include:

| Parameter | Value |
|---|---|
| Torso length | 0.50 m |
| Torso mass | 30 kg |
| Pulling force | 100 N |
| Gravitational acceleration | 9.81 m/s² |
| Initial assistance magnitude | 10 N·m |

The simulation also models a hypothetical five-second torso movement between 10° and 45° of forward lean.

### Preliminary Results

Initial experiments include:

1. Baseline assisted versus unassisted hip-torque comparison.
2. Five-second time-based movement simulation.
3. Early, middle, and late assistance timing comparisons.
4. Assistance magnitude comparisons from 0 to 20 N·m.
5. Pulling-force sensitivity analysis from 50 to 150 N.

Under the initial time-based model, peak absolute unassisted hip torque was approximately 36.46 N·m.

These results are preliminary and depend on the model assumptions.

### Repository Structure

- `notebooks/` — Jupyter notebooks containing model calculations and simulations.
- `results/` — Exported CSV files and simulation figures.
- `src/` — Reserved for reusable Python modules.
- `data/` — Reserved for future biomechanics datasets.
- `papers/` — Research literature and notes maintained locally.

### Limitations

The current model uses hypothetical parameters and prescribed movement trajectories. It does not yet incorporate measured human movement, detailed musculoskeletal dynamics, or experimentally validated exoskeleton behavior.

Numerical reductions in residual torque should not be interpreted as demonstrated reductions in muscle effort, fatigue, or injury risk.

### Future Work

- Refine model assumptions and force geometry.
- Standardize assistance-control strategies.
- Evaluate assistance timing and magnitude across additional conditions.
- Identify suitable experimental biomechanics datasets.
- Compare model predictions with relevant measured data.
- Document findings and prepare final research deliverables.

### Research Program

CAHSI Local Research Experience for Undergraduates (LREU), 2026–2027.

**Status:** Preliminary simulation development and analysis.