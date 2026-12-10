---
layout: project
title: Torque Wrench Design
description: 3/8" drive horizontally indicating torque wrench
technologies: [Autodesk Fusion, Ansys Mechanical, MATLAB, Granta EduPack]
image: /assets/images/torque-wrench/wrench.jpg
---

## Overview

For the MAE 3270 design project, I designed a non-ratcheting, 3/8" drive, horizontally indicating torque wrench rated for 600 in-lbf. A wrench like this has no springs or electronics. Torque is read directly from how far the handle bends: the handle flexes as a cantilever beam, while a separate indicator bar carries no load and stays straight, so the gap between them on a scale shows the applied torque. My goal was to get as much deflection as possible, which makes the scale easier to read, without the wrench yielding, growing a crack, or failing in fatigue.

I started by analyzing a provided baseline design by hand and in Ansys. I then used hand calculations in MATLAB to iterate on the material and dimensions, modeled the final design in Autodesk Fusion, and checked it with finite element analysis in Ansys Mechanical.

| Requirement | Target |
|---|---|
| Load-point deflection at 600 in-lbf | ≥ 1 in |
| Safety factor, yield | ≥ 2 |
| Safety factor, crack growth (0.04 in crack) | ≥ 2 |
| Safety factor, fatigue (±600 in-lbf, 10⁵ cycles) | ≥ 1.5 |

Individual work by Sean Djojonegoro

## Baseline Design

The baseline handle is M42 tool steel, 0.45 in wide by 0.5 in thick, loaded 16 in from the drive. Treating it as a cantilever gives a maximum stress of 35.56 ksi and a load-point deflection of only 0.421 in. It fails two requirements. The deflection is less than half the 1 in target, and the crack-growth safety factor is just 1.06, because M42 is a very hard but brittle tool steel (K<sub>IC</sub> = 15 ksi√in).

| Quantity | Hand calculation | FEM (Ansys) | Difference |
|---|---|---|---|
| Max normal stress | 35.56 ksi | 67.17 ksi (at the drive shoulder) | +89% |
| Load-point deflection | 0.421 in | 0.4667 in | +11% |

**How do the FEM and hand-calculated stresses compare? If they differ significantly, why?**
They differ a lot: the FEM maximum (67.17 ksi) is about 89% higher than the hand calculation (35.56 ksi). The FEM peak occurs at the drive shoulder, the sharp inside corner where the square drive meets the handle. The cross-section changes abruptly there, which creates a stress concentration that simple beam theory does not capture. Beam theory assumes a uniform, prismatic beam with a perfectly rigid support at the drive. At a perfectly sharp corner, the FEM peak also keeps rising as the mesh is refined. Away from the shoulder, the FEM bending stress along the handle agrees well with σ = Mc/I.

**How do the FEM and hand-calculated displacements compare? If they differ, why?**
The FEM deflection (0.4667 in) is about 11% larger than the hand calculation (0.421 in). The hand calculation treats the handle as perfectly clamped at the drive centerline. In the FEM model, only the upper 0.4 in of the drive is fixed, so the drive itself bends and the joint between the drive and the handle rotates slightly, adding flexibility that the hand calculation ignores. The FEM model also includes shear deformation. The difference is larger for the baseline than for my design (+4%) because the baseline's thick 0.45 × 0.5 in handle is very stiff, so the extra flexibility at the drive makes up a bigger share of the total deflection.

## My Design

To fix the baseline, I needed a material that is much tougher than M42, so it can run at a higher stress without cracking, together with a geometry that bends more. I chose **AISI 4340 quenched-and-tempered steel**. I lengthened the handle to 20 in, which puts the load 19.75 in from the drive center and lowers the hand force from 37.5 lbf to 30.4 lbf. I also narrowed the cross-section to 0.40 in wide by 0.45 in thick.

![Fusion CAD model of the torque wrench](/fa25-portfolio-scd232/assets/images/torque-wrench/fusion-model-1.png)
*Fusion CAD model of the final design.*

![Fusion CAD model with key dimensions](/fa25-portfolio-scd232/assets/images/torque-wrench/fusion-model-2.png)
*Fusion CAD model showing the key dimensions.*

| Feature | Dimension |
|---|---|
| Overall handle length | 20.00 in |
| Drive center to load point, L | 19.75 in |
| Handle width, h (bending direction) | 0.40 in |
| Handle thickness, b | 0.45 in |
| Square drive | 0.375 × 0.375 in, 0.50 in tall |

### Material: AISI 4340 Steel (Q&T)

4340 is a nickel-chromium-molybdenum alloy steel commonly used for tools, shafts and gears. Its fracture toughness is nearly five times that of M42, which solves the crack-growth problem, and it is far cheaper. The values below are lower bounds from Granta EduPack.

| Property | Value |
|---|---|
| Young's modulus, E | 29.7 × 10⁶ psi |
| Poisson's ratio | 0.29 |
| Yield strength | 178 ksi |
| Fracture toughness, K<sub>IC</sub> | 71.9 ksi√in |
| Fatigue strength (10⁵ cycles, R = −1) | 89.4 ksi |
| Density | 0.284 lb/in³ |
| Price | $0.63–0.889 /lb |

### Hand Calculations

I wrote a MATLAB script to run the hand calculations. It first runs the baseline design and reproduces the sample results from the assignment, which checks the equations. It then runs my design.

| Requirement | Target | Baseline (M42) | My design (4340) |
|---|---|---|---|
| Deflection | ≥ 1 in | 0.421 in ✗ | **1.094 in ✓** |
| Yield safety factor | ≥ 2 | 10.4 ✓ | **3.56 ✓** |
| Crack-growth safety factor | ≥ 2 | 1.06 ✗ | **3.62 ✓** |
| Fatigue safety factor | ≥ 1.5 | 4.22 ✓ | **1.79 ✓** |
| Max bending stress | – | 35.56 ksi | 50.0 ksi |
| Weight | – | 1.04 lb | 1.04 lb |
| Material cost | – | $6.26 | $0.93 |

<details>
<summary><b>MATLAB code</b></summary>

```matlab
% Torque Wrench Hand Calculations
M = 600;          % max torque (in-lbf)
a = 0.04;         % crack depth (in)

%% ---------------- BASELINE: M42 Steel ----------------
L = 16;           % length from drive to load (in)
h = 0.45;         % width (in)
b = 0.5;          % thickness (in)
E = 32e6;         % Young's modulus (psi)
su = 370e3;       % tensile strength (psi)
KIC = 15e3;       % fracture toughness (psi sqrt(in))
sf = 150e3;       % fatigue strength at 10^5 cycles (psi)
rho = 0.29;       % density (lb/in^3)
cost = 6;         % $/lb

F = M/L;
I = b*h^3/12;
sigma = M*(h/2)/I;
delta = F*L^3/(3*E*I);
W = rho*b*h*L;

fprintf('BASELINE (M42 Steel)\n')
fprintf('Force             = %.1f lbf\n', F)
fprintf('Max stress        = %.2f ksi\n', sigma/1e3)
fprintf('Deflection        = %.3f in\n', delta)
fprintf('SF strength       = %.2f\n', su/sigma)
fprintf('SF crack growth   = %.2f\n', KIC/(1.12*sigma*sqrt(pi*a)))
fprintf('SF fatigue        = %.2f\n', sf/sigma)
fprintf('Weight            = %.2f lb\n', W)
fprintf('Material cost     = $%.2f\n\n', W*cost)

%% ---------------- MY DESIGN: AISI 4340 Steel ----------------
L = 19.75;        % length from drive center to load (end of handle) (in)
Ltot = 20;        % overall length (in)
h = 0.40;         % width (in)
b = 0.45;         % thickness (in)
E = 29.7e6;       % Young's modulus (psi)
sy = 178e3;       % yield strength (psi)
KIC = 71.9e3;     % fracture toughness (psi sqrt(in))
sf = 89.4e3;      % fatigue strength at 10^5 cycles (psi)
rho = 0.284;      % density (lb/in^3)
cost = 0.889;     % $/lb (upper Granta value, conservative)

F = M/L;
I = b*h^3/12;
sigma = M*(h/2)/I;
delta = F*L^3/(3*E*I);
W = rho*(b*h*Ltot + 0.375^2*0.5);   % handle + drive

fprintf('MY DESIGN (AISI 4340 Steel)\n')
fprintf('Force             = %.1f lbf\n', F)
fprintf('Max stress        = %.2f ksi\n', sigma/1e3)
fprintf('Deflection        = %.3f in\n', delta)
fprintf('SF yield          = %.2f\n', sy/sigma)
fprintf('SF crack growth   = %.2f\n', KIC/(1.12*sigma*sqrt(pi*a)))
fprintf('SF fatigue        = %.2f\n', sf/sigma)
fprintf('Weight            = %.2f lb\n', W)
fprintf('Material cost     = $%.2f\n', W*cost)
fprintf('Recyclable        : yes\n')
fprintf('Fresh water       : acceptable\n')
fprintf('Machinability     : below average (machining speed 34 sfm)\n')
```
</details>

### Finite Element Analysis

I imported the Fusion model into Ansys Mechanical as three bodies (the handle and the upper and lower parts of the drive), joined by bonded contacts.

- **Fixed support:** the four side faces of the upper 0.40 in of the square drive, where a socket grips it
- **Load:** 30.4 lbf in +Y on the end face of the handle, 19.75 in from the drive center, giving 600 in-lbf
- **Mesh:** tetrahedral elements, [element size 0.25 in, 3254 elements]
- **Material:** AISI 4340, E = 29.7 × 10⁶ psi, ν = 0.29

![Ansys model geometry](/fa25-portfolio-scd232/assets/images/torque-wrench/ansys-geometry.png)
*Fusion model imported into Ansys Mechanical.*

![Ansys normal stress contour](/fa25-portfolio-scd232/assets/images/torque-wrench/ansys-normal-stress.png)
*Normal stress along the handle axis (psi). The maximum is 61,230 psi in tension and −59,809 psi in compression, both at the junction of the drive and the handle.*

![Ansys load-point deflection](/fa25-portfolio-scd232/assets/images/torque-wrench/ansys-deflection.png)
*Directional deformation in Y on the loaded end face: the load-point deflection is 1.138 in.*

![Ansys loads and boundary conditions](/fa25-portfolio-scd232/assets/images/torque-wrench/ansys-loads.png)
*Fixed support on the upper 0.40 in of the drive (A) and the 30.4 lbf force on the end face (B).*

| Quantity | Hand calculation | FEM (Ansys) | Difference |
|---|---|---|---|
| Max normal stress | 50.0 ksi | 61.2 ksi | +22% |
| Load-point deflection | 1.094 in | 1.138 in | +4% |

The FEM deflection is about 4% larger than beam theory predicts, because the drive and the joint add a little flexibility that the ideal cantilever ignores. That makes the wrench slightly more sensitive than designed: about **0.19 in of indicator travel per 100 in-lbf**.

The FEM peak stress is 22% above the beam-theory value because of the stress concentration at the sharp corner where the drive meets the handle. Using that peak, the yield and crack-growth safety factors still pass (2.91 and 2.96), but the fatigue safety factor drops to 1.46, just under the 1.5 target. Fatigue cracks start at stress concentrations, so my next design change would be a fillet of about 0.06 in at the base of the drive. That would bring the local stress back toward the nominal 50 ksi, where the fatigue safety factor is 1.79.

### Weight, Cost and Environmental Factors

| Factor | My design (4340) |
|---|---|
| Weight | 1.04 lb |
| Material cost | $0.66–0.93 (vs. $6.26 for the M42 baseline) |
| Recyclability | Yes |
| Fresh-water corrosion | Acceptable (salt water: limited use), so a chrome-plated finish like commercial wrenches is recommended |
| Machinability | Below average when hardened (34 sfm). Machine it in the annealed state, then quench and temper. Hot and cold forming are rated excellent, so the handle could also be forged. |

## Reflection

**What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**
I would consider ergonomics, such as the grip and how much force a typical user can comfortably apply, and how easy the scale is to read in poor lighting. I would also want the reading to stay accurate over the tool's life. On the economic side, manufacturing cost at volume, the choice of finish (chrome plating versus a stainless material), and packaging all matter. For safety, the wrench should fail visibly rather than suddenly and would need to meet standards such as ISO 6789 for torque tools. Environmentally, I would weigh the impact of plating processes and design the wrench to be easy to recycle.

**What additional information, knowledge and skills would you need to fully design, cost and manufacture such a torque wrench?**
I would need to learn more about manufacturing processes and their real costs (forging versus machining, heat treatment, plating), tolerancing and inspection, and how torque tools are calibrated and certified. I would also need data on real usage loads and abuse cases, more experience with FEM practices such as mesh convergence and modeling stress concentrations, and an understanding of supplier quotes and product testing.

**Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills, and where might you find needed information?**
I would read the relevant standards (ISO 6789, ASME), materials handbooks such as the ASM Handbooks and MIL-HDBK-5, and textbooks on machine design and manufacturing. I would talk to experienced engineers, machinists and heat-treat suppliers, ask vendors directly for quotes and technical data, take apart and test competitors' wrenches, and build and test prototypes.

**Why do you think lifelong learning is essential for engineers, and how do you envision yourself approaching continuous learning throughout your career?**
This project showed that even a simple-looking product draws on materials, fracture, fatigue, FEM, manufacturing, cost and sustainability, and each of those fields keeps changing. An engineer who stops learning quickly falls behind. I plan to keep learning by taking on projects outside my comfort zone, as I do with Combat Robotics at Cornell, finding mentors, reading technical literature, and treating every design review and failure as a chance to learn something new.