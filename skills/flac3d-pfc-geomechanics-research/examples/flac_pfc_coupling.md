# Example: FLAC3D-PFC Coupling

User request: 我想做一个边坡整体变形和局部颗粒破坏同时出现的模型。

Recommended response:

1. Recommend coupling only if local granular/fracture behavior is essential.
2. Use FLAC3D for the global slope and PFC for the local failure or damage zone.
3. Define the coupling interface, transfer quantities, and coupling-zone size.
4. Outputs from FLAC3D: global displacement, stress redistribution, safety factor, pore pressure if relevant.
5. Outputs from PFC: force chain, crack evolution, bond breaks, particle displacement.
6. Validation: interface stability, stress oscillation, displacement compatibility, energy transfer, particle resolution sensitivity.
