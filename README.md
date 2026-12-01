# Tri-Rotor Six-Stroke Engine — Concept Workspace

A collaborative, simulation-first concept model for a 3-bay, 9-stack, 27-rotor architecture.

## Open in Google Colab

[Open the notebook in Colab](https://colab.research.google.com/github/spenc302/Engine/blob/main/Tri_Rotor_Engine_Collaboration_Workspace.ipynb)

Run the notebook from top to bottom in a fresh runtime. The notebook is the current working design document and contains editable parameters, layout generation, conceptual 3D views, timing placeholders, and packaging checks.

## Agreed architecture

- 3 radial bays around a central axis.
- 3 rotor stacks per bay, arranged as a triangular group.
- 3 rounded-triangular rotor layers per stack: 9 stacks and 27 rotor symbols.
- 3 stationary casing bridges per bay: 9 bridges total.
- Each bridge has 3 isolated axial passage levels.
- Each level has 2 separate, oppositely directed passage routes: 54 directional routes total.
- Fixed bridge openings conceptually interface with moving ports on rotor side/perimeter surfaces.
- The central hub/shaft is separate; no rotor stack occupies the central shaft location.
- Six-stage concept sequence: Power, Exhaust 1, Air/charge admission, Exhaust 2, Intake, Compression.

## Vehicle packaging reference

The donor application is a **2005 Ford F-150 5.4L 4x4 Lariat**. The design does not need to resemble the stock V8. Its overall dimensions and vehicle interface zones should be assessed against the available truck packaging.

The notebook intentionally leaves the vehicle envelope and model-unit-to-millimetre scale unset until verified dimensions are supplied. Do not interpret current model units as measured engine-bay dimensions.

## Model status and limitations

This repository is a conceptual visualization and geometry-coordination project, not validated engineering CAD. The 3D bridge routes are schematic centre-lines. The angular timing score is a simplified proxy, not geometric port overlap or flow efficiency. Pressure, displacement, and torque worksheets are illustrative assumptions, not performance predictions.

No manufacturing specifications, material selections, operating procedures, or real-world test guidance are provided.