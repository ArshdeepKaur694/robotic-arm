# Parametric Design & Additive Manufacturing of a Robotic Arm

A dual-parallelogram arm designed in Autodesk Fusion 360 to keep the wrist level as the arm moves. The linkage handles wrist orientation mechanically, allowing both drive actuators to sit at the base. All nine printable components fit into a single FDM layout.

## Why a dual parallelogram?

The team compared **12 mechanisms** against printability, actuator placement and assembly constraints. A serial arm would carry a motor at the elbow, while a planar five-bar mechanism would need an additional way to keep the wrist level. The selected linkage uses three coupled loops to constrain the elbow and wrist.

The Fusion 360 assembly uses **8 revolute joints and 3 cylindrical joints**. Those 11 joints describe the assembly constraints, not 11 independently driven axes.

## Design changes

| Problem found in CAD | Design change |
| - | - |
| The rear coupler crossed the forearm link when folded | Shifted the coupler by 6.5 mm onto a separate plane |
| The primary arm needed clearance inside the clevis | Paired an 8.0 mm arm with an 8.8 mm opening, leaving 0.4 mm per side |
| Raised rear collars prevented links from lying flat | Removed the 2 mm collars to create flat print faces |
| A bearing pocket faced away from the shoulder axis | Reoriented the 10.15 mm pocket on the rear forearm crank |

Fusion 360 motion studies checked the wrist orientation and joint limits through the folding motion.

## Inspect the assembly and print layout

| File | Contents |
| - | - |
| `ROBOTIC_ARM_MAIN_ASSEMBLY cad.3mf` | Nine objects in their assembled positions. Use this view to inspect the linkage arrangement. |
| `ROBOTIC_ARM_MAIN_ASSEMBLY.stl` | Nine separate mesh bodies arranged for printing. Use this file to inspect the build layout. |

The two exports serve different purposes. The mesh files preserve the geometry. Editing the original parametric constraints or replaying the joint study requires the native Fusion 360 assembly.

## Prepare the print

1. Import the STL into a slicer using millimetres. The exported layout uses the XZ plane, with Y as the height axis. Rotate the full layout so the common flat faces rest on the bed.

2. Check the footprint of approximately **267 × 136 mm** before adding skirts or brims. If necessary, split the mesh into its nine bodies and rearrange them without scaling.

3. Start with the project settings of **5–6 perimeters** and **35–40% gyroid infill**. Preview each layer with supports disabled.

4. Check the hardware fit on a test piece before printing the full set. Nominal diameters are 10.15 mm for bearing pockets, 5.3 mm for shafts, 4.0 mm for inserts and 3.3 mm for pins.

## Validation

The CAD study addresses linkage motion and interference. The manufacturing layout demonstrates how the nine components can share one build plate. Physical wrist-level error, payload capacity and positioning repeatability remain unmeasured.

A useful next test is to measure the wrist angle at several arm positions, first unloaded and then under a known payload. The difference would help distinguish geometric alignment errors from deflection under load.

## Project team

Alliance University, Bengaluru · Alliance School of Applied Engineering

Arshdeep Kaur, Atikcha Thapa, Jeevan KS, Mithun M, Mohammed Zeeshan and Raj Kumar.
