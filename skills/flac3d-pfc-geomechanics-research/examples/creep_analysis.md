# Example: Creep Analysis

User request: 我想研究隧道围岩或边坡长期蠕变变形。

Recommended response:

1. Recommend FLAC3D unless the creep mechanism is explicitly particle-scale.
2. Choose a creep constitutive model only when time-dependent test data or literature parameters are available.
3. Establish initial equilibrium before switching to creep or long-term calculation.
4. Required data: short-term strength and stiffness, creep test curves, time scale, boundary and groundwater conditions.
5. Outputs: displacement-time curves, creep strain, plastic/creep zone, support force evolution, long-term safety margin.
6. Validation: compare with laboratory creep curves, field monitoring, and parameter sensitivity for creep constants.
