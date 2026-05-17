# Example: Jointed Triaxial

User request: 我想模拟含节理黄土或岩样三轴试验。

Recommended response:

1. Recommend PFC3D when microcrack and joint-controlled failure are central; use PFC2D only for fast mechanism exploration or 2D assumptions.
2. Consider smoothjoint or flatjoint after checking the target joint behavior.
3. Build a cylindrical specimen, generate particle assembly, assign bonds/joints, equilibrate, then apply confining pressure and axial loading.
4. Calibrate micro-parameters with UCS, Brazilian splitting, and triaxial data.
5. Outputs: stress-strain curves, crack evolution, force chains, bond breaks, failure mode.
6. Validation: particle-size sensitivity, damping sensitivity, specimen-size effect, and comparison with laboratory curves.
