# CFD Study of Blade Profiles for a Savonius Wind Turbine: Semi-circular vs. Involute vs. Spiral

> **Status:** Project in progress — 3-D CAD modelling and fluid domain setup completed; 3-D meshing and ANSYS CFD simulation in progress.

- **Project Summary Sheet (PDF):** [Savonius_VAWT_Blade_Profile_CFD_Study.pdf](Savonius_VAWT_Blade_Profile_CFD_Study.pdf)

---

## Overview

A 3-D CFD study in **ANSYS** comparing airflow, torque, and efficiency across three Savonius-type vertical-axis wind turbine (VAWT) blade geometries of identical size:
1. **Semi-circular** (baseline)
2. **Involute**
3. **Spiral**

## Turbine & Fluid Domain Parameters

| Parameter | Value |
| :--- | :--- |
| Rotor diameter ($D$) | `514 mm` |
| Turbine height (with end plates) | `646 mm` |
| Blade thickness | `2 mm` |
| Overlap ratio | `0.2` |
| End-plate diameter / thickness | `1.1 D ≈ 565 mm` / `2 mm` |
| Number of blades | `2` |
| Static domain cross-section | `10 D ≈ 5.14 m` |
| Static domain upstream / downstream | `5 D (2.57 m)` / `20 D (10.28 m)` |
| Rotor domain diameter / height | `622 mm` / `711 mm` |

## Workflow Status

- [x] **1 · 3-D Modelling** — Semi-circular, involute, and spiral rotors built with identical dimensions
- [x] **2 · Domain Set-up** — Static and cylindrical rotor domains defined; turbine subtracted
- [ ] **3 · 3-D Meshing** — Generate mesh for static and rotor domains *(Next)*
- [ ] **4 · Simulation** — Run `+z` airflow CFD for each profile and post-process velocity, pressure, torque, and efficiency *(Planned)*
