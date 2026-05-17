# Constitutive Model Selection

Choose the simplest model that can express the mechanism being studied and can be supported by available parameters.

## FLAC3D

- Mohr-Coulomb: default for many soil and rock engineering studies when c, friction angle, dilation angle, modulus, and Poisson ratio are available.
- Strain-softening: use when post-peak degradation, progressive failure, or shear-band development is central.
- Ubiquitous-joint or jointed models: use when persistent weak planes dominate rock mass behavior.
- Creep models: use for long-term deformation, delayed failure, or time-dependent tunnel/slope response.
- Fluid-mechanical coupling: use when pore pressure and seepage affect effective stress and deformation.

## PFC

- Linear contact: granular flow and basic packing.
- Linear parallel bond: cemented soil or rock-like bonded particles.
- Smooth joint: explicit joint-plane sliding.
- Flat joint: rock-like fracture and grain-boundary behavior.

## Selection Principle

Do not upgrade model complexity unless the research question, data, and validation plan justify it. Always state which physical behavior the model can and cannot represent.
