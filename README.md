# WingsFlip – Folding Heavy-Lift Quadrotor UAV

A mechanical engineering CAD design project focused on developing a compact, foldable heavy-lift quadrotor UAV with a mechanical arm-locking and folding mechanism.

## Project Overview

WingsFlip is a four-arm quadrotor designed to combine structural strength, lightweight construction, and compact transportation. The design features a mechanical folding mechanism that allows the four arms to transition between flight and stowed configurations.

The project includes complete 3D CAD assemblies, individual mechanical components, material selection, a Bill of Materials (BOM), and preliminary engineering calculations.

## Key Design Specifications

| Parameter | Specification |
|---|---|
| UAV Configuration | Quadrotor (4 arms) |
| Flying Weight | 9.23 kg |
| Propeller Diameter | 28 inches |
| Flying Dimensions | 1281 × 1245 × 172 mm |
| Folded Dimensions | 335 × 674 × 145 mm |
| Front Arm Length | 369.6 mm |
| Rear Arm Length | 396.5 mm |
| Main Frame Material | Carbon Fibre Reinforced Polymer (CFRP) |
| Arm Material | Carbon Fibre Square Tube |

## Main Features

- Four-arm folding mechanism for compact storage.
- Mechanical locking using spring-loaded indexing plungers.
- Aluminium hinge assemblies.
- Carbon fibre structural arms.
- Hollow pivot shaft design.
- Mechanical stops to control arm rotation.
- Complete folded and unfolded CAD configurations.
- Preliminary structural calculations.

## Materials and Components

| Component | Material |
|---|---|
| Top and Bottom Plates | CFRP – 3 mm |
| Arm Tubes | Carbon Fibre – 25 × 25 × 2 mm |
| Arm Hubs | Aluminium 7075-T6 |
| Hinge Ears | Aluminium 6061 |
| Pivot Shaft | 17-4PH Stainless Steel |
| Bushings | Bronze |
| Stop Pins | Hardened Steel |
| Motor Mounting Plates | Aluminium 6061 – 4 mm |
| Thrust Washers | PTFE-Bronze |

## CAD Files

The repository contains the following CAD configurations:

1. `WingsFlip_Quadrotor_Unfolded_Flight.step` – Complete UAV assembly in flight configuration.
2. `WingsFlip_Quadrotor_Folded_Stowed.step` – Folded assembly for storage.
3. `WingsFlip_Quadrotor_Folded_With_Props.step` – Folded assembly with propellers.

Individual STEP component files are organized by assembly and component category.

## Mechanical Design

The folding mechanism consists of:

- Aluminium arm hub.
- Hollow pivot shaft.
- Bronze bushing.
- Hardened stop pin.
- Spring-loaded indexing plunger.
- Mechanical hinge ears.
- Retaining ring and thrust washers.

The locking mechanism secures the arms in their intended flight and storage positions.

## Preliminary Engineering Calculations

The design documentation includes preliminary hand calculations for:

- Carbon fibre arm bending stress.
- Pivot shaft strength.
- Stop pin stress.
- Hinge slot bearing stress.
- Arm-tip deflection.
- Structural loading at elevated thrust conditions.

These calculations provide an initial assessment of the mechanical design and require further engineering validation.

## Engineering Analysis – Planned Work

The following analyses are intended as further development of the project:

- Static Structural Analysis using ANSYS Mechanical.
- Folding hinge stress and deformation analysis.
- Modal Analysis for vibration characteristics.
- Fatigue Analysis of critical mechanical components.
- Buckling Analysis of selected structural components.
- Design optimization and weight reduction.

*ANSYS simulations and physical testing are not included in the current project files.*

## Software and Tools

- 3D CAD software – STEP-based CAD assemblies.
- ANSYS Workbench / ANSYS Mechanical – Planned structural validation.
- Microsoft Excel – Bill of Materials.
- Microsoft Word – Engineering documentation.

## Repository Structure

```text
WingsFlip-Quadrotor/
│
├── README.md
├── CAD/
│   ├── Complete_Assembly/
│   ├── Folded_Configuration/
│   └── Individual_Parts/
│
├── Engineering_Calculations/
│
├── ANSYS/
│   ├── Static_Structural/
│   ├── Modal_Analysis/
│   └── Results/
│
├── Bill_of_Materials/
│
├── Documentation/
│
└── Images/
```

## Project Status

**CAD Design:** Completed as documented in the supplied parts register.

**Engineering Calculations:** Preliminary calculations available.

**FEA Validation:** Planned.

**Physical Prototype and Flight Testing:** Not documented.

## Disclaimer

This project is an engineering design study. The documented calculations are preliminary and do not establish flight safety or manufacturing readiness. Further structural analysis, component verification, manufacturing validation, and physical testing are required before operation.

## Author

**Shaik Mohammed Rehan**

Mechanical Engineering Project – Folding Quadrotor UAV

---

*This repository is intended to document the mechanical design, CAD assemblies, engineering calculations, and further structural analysis of the WingsFlip folding quadrotor.*
