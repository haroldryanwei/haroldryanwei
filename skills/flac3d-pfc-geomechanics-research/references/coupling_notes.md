# FLAC3D-PFC Coupling Notes

Recommend coupling only when a continuum domain and a discrete particle domain are both scientifically necessary.

## Suitable Cases

- A slope or tunnel has broad continuum deformation but a local zone needs granular collapse or crack evolution.
- A continuum boundary condition drives a DEM specimen or local damage region.
- The research question needs both macroscopic displacement/stress redistribution and microscopic crack/particle evidence.

## Avoid Coupling When

- FLAC3D alone can answer the safety factor, deformation, or pore-pressure question.
- PFC alone can answer the specimen-scale fracture or calibration question.
- The user has no local damage zone, no interface question, and no data to validate the coupling.

## Key Coupling Checks

- Stress and displacement transfer at the interface.
- Interface stability and stress oscillation.
- Time-step compatibility and damping.
- Energy balance or qualitative energy transfer.
- Sensitivity to coupling-zone size and particle resolution.

## Output Logic

Use FLAC3D for global displacement, stress, pore pressure, support response, and safety factor. Use PFC for crack evolution, bond breaks, force chains, local deformation, and micro-mechanism figures.
