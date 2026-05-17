# Calibration Workflow

Parameter calibration links laboratory or field data to model inputs. Always distinguish direct measurements from inverse-calibrated parameters.

## FLAC3D Macro Parameters

From triaxial, uniaxial, direct shear, oedometer, permeability, and water-retention tests:

- density or unit weight,
- Young's modulus and Poisson's ratio,
- cohesion and friction angle,
- dilation angle,
- tensile strength if relevant,
- permeability and porosity,
- SWCC or unsaturated parameters,
- creep parameters when time-dependent tests exist.

## PFC Micro Parameters

Calibrate iteratively against multiple macro targets:

- contact stiffness and stiffness ratio -> elastic modulus and Poisson ratio,
- friction coefficient -> residual and post-peak behavior,
- bond tensile/cohesive strength -> UCS, tensile strength, crack initiation,
- bond radius or contact model details -> peak strength and failure mode,
- particle-size distribution -> density, porosity, fabric, computational cost.

## Recommended Calibration Sequence

1. Match density, porosity, and specimen geometry.
2. Match elastic modulus and Poisson ratio.
3. Match UCS and tensile strength.
4. Match triaxial strength envelope under multiple confining pressures.
5. Match post-peak behavior and failure mode if required.
6. Run sensitivity analysis and report non-uniqueness.

## Minimum Validation Statement

Report the target experiments, calibrated parameters, error metrics, sensitivity checks, and why the calibrated set is acceptable for the research question.
