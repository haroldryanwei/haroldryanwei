# PFC Notes

Use PFC3D or PFC2D when the research target is particle-scale behavior, bonded-particle fracture, contact-force evolution, crack growth, force chains, or micro-parameter calibration.

## Contact Model Selection

- `linear`: basic particle contact and granular assembly response.
- `linearpbond`: bonded-particle representation of cemented soils or rock-like materials.
- `smoothjoint`: discontinuity or joint behavior where sliding along a prescribed plane matters.
- `flatjoint`: rock-like grain boundary behavior and more realistic crack paths in bonded assemblies.

Verify exact property names and command syntax against PFC 7.0 documentation or installed examples before finalizing scripts.

## Common Tests

- Uniaxial compression for UCS, elastic modulus, peak and post-peak response.
- Brazilian splitting for tensile strength.
- Triaxial compression for confining-pressure-dependent strength.
- Direct shear for joint or interface shear response.
- Calibration loops comparing macro response with lab data.

## Common Outputs

- stress-strain curves,
- force chains,
- crack evolution and bond breaks,
- particle displacement and velocity,
- coordination number,
- porosity and fabric indicators,
- failure mode images or movies.

## Research Cautions

- Calibrate micro-parameters to multiple macro targets, not a single curve.
- Report particle-size distribution, specimen size, particle count, damping, and boundary loading mode.
- Run sensitivity checks for particle radius, contact stiffness ratio, bond strength, friction, and damping.
