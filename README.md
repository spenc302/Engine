# Tri-Rotor Six-Stroke Engine — Concept Workspace

A collaborative, simulation-first concept model for the agreed **3-tower / 9-rotor** architecture.

## Open in Google Colab

[Open the notebook in Colab](https://colab.research.google.com/github/spenc302/Engine/blob/main/Tri_Rotor_Engine_Collaboration_Workspace.ipynb)

Run the notebook from top to bottom in a fresh runtime. It contains the canonical architecture, editable schematic layout, top and 3D views, passage-route visualization, timing hypotheses, and vehicle packaging context.

## Canonical architecture

- **3 rotor towers total**, each with its longitudinal axis parallel to the central longitudinal shaft. Their axes are positioned around the central shaft at nominal 120° intervals when viewed in cross-section.
- **3 axial rotor layers per tower**: 9 individual rotors total.
- The central chamber and longitudinal output shaft are separate; there is no central rotor tower.
- A continuous outer casing surrounds the assembly and incorporates **3 stationary bridge structures**, connecting A–B, B–C, and C–A.
- Each bridge has 3 axial passage levels, one per rotor layer.
- Each level has 2 physically separate passages in opposite directions.
- Total: **3 bridges × 3 levels × 2 directions = 18 directional passage routes**.
- Bridge openings are angled toward adjacent towers. Moving ports are on rotor side/perimeter surfaces and register with stationary openings as the rotors turn.
- Layer timing is independently adjustable; phase offsets remain hypotheses and are not finalized.
- The bridges are timing/transfer structures, not separate combustion chambers by default.


## Combined layout reference

The intended overall arrangement is read as one design: all three rotor towers run lengthwise in the same direction as the central longitudinal shaft. Their parallel axes are arranged around the central shaft at 120° intervals in transverse end view. The top view/end view establishes this radial positioning; the side/cutaway view establishes the three axial rotor layers and bridge passage levels. The bridges are **integrated structures between neighbouring tower housings within the continuous casing**, not external pipework.

Each bridge connects one neighbouring pair (A–B, B–C, or C–A) across the space between the parallel tower axes. At each of its three axial levels it contains two separate, oppositely directed passage routes. The passage openings face/angle toward the adjacent tower sides, where the rotor-side moving ports are intended to register with the stationary openings during rotation. The exact passage shape, cross-section, and port geometry remain open conceptual details.
## Six-stage concept sequence

1. Power
2. Exhaust 1
3. Air/charge admission
4. Exhaust 2
5. Intake
6. Compression

## Vehicle packaging reference

The donor reference is a **2005 Ford F-150 5.4L 4×4 Lariat, SuperCrew, 5.5-ft bed**, with a user-reported BDS574H 6-inch lift. The engine concept need not resemble the stock V8. The replacement transmission identity is unconfirmed, and no verified usable engine-bay envelope is stored. Model units are schematic and are not inches or millimetres.

## Model status and limitations

This repository is a conceptual visualization and geometry-coordination project, not validated engineering CAD. The 3D passage lines are schematic visual representations, not detailed passage geometry or validated flow paths. Timing values are editable hypotheses, not optimized results. The model does not establish pressure, displacement, torque, power, efficiency, durability, manufacturability, or vehicle fit.

No manufacturing specifications, material selections, operating procedures, or real-world test guidance are provided.

## HTML workspace

[Open the combined timing simulator and canonical end-view/longitudinal design workspace](tri_rotor_engine_and_timing_workspace.html). The HTML uses the transverse end view as the master geometry reference and preserves the abstract three-tower transfer timing simulator.
