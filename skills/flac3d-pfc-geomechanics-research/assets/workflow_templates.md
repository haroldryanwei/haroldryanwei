# Workflow Templates

## Generic Research Flow

```mermaid
flowchart TD
  A["Research question"] --> B["Physical process identification"]
  B --> C["FLAC3D / PFC / coupling selection"]
  C --> D["Data and parameter checklist"]
  D --> E["Model construction"]
  E --> F["Calibration"]
  F --> G["Validation and sensitivity analysis"]
  G --> H["Production simulations"]
  H --> I["Mechanism interpretation and paper figures"]
```

## Rainfall Slope Flow

```mermaid
flowchart TD
  A["Initial slope equilibrium"] --> B["Initial hydraulic state"]
  B --> C["Rainfall boundary"]
  C --> D["Transient pore pressure and saturation"]
  D --> E["Deformation and plastic zone"]
  E --> F["Strength reduction at key times"]
  F --> G["Safety factor and failure mechanism"]
```
