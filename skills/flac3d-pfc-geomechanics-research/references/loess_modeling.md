# Loess Modeling

Loess simulations usually need special care because structure, collapsibility, water sensitivity, suction, and wetting-induced strength loss may matter.

## Rainfall Loess Slope

Recommended route: FLAC3D seepage or fluid-mechanical coupling plus strength reduction.

Key processes:

- rainfall infiltration,
- saturation and pore-pressure evolution,
- suction or apparent cohesion loss when modeled,
- wetting front migration,
- displacement and plastic-zone development,
- safety-factor change over time.

Required data:

- slope geometry and stratigraphy,
- dry density, water content, porosity, unit weight,
- cohesion, friction angle, modulus, Poisson ratio, dilation angle,
- saturated/unsaturated permeability,
- SWCC or water-retention parameters if unsaturated flow is modeled,
- rainfall intensity, duration, and boundary drainage conditions.

Validation:

- compare deformation, wetting-front depth, pore pressure, or failure time with monitoring, tests, or literature;
- run mesh, boundary, rainfall intensity, permeability, and strength sensitivity analyses.

## Loess Specimen Tests

Use PFC when the question focuses on microstructure, particle bonding, crack evolution, or laboratory-scale failure. Calibrate to UCS, triaxial, direct shear, or collapsibility tests.
