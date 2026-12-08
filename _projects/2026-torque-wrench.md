---
layout: project
title: Torque Wrench Design & Finite Element Analysis
description: Mechanical design optimization, material selection, fracture and fatigue analysis, and finite element validation of a torque wrench.
category: Academic
technologies: [ANSYS, MATLAB, CAD, Granta EduPack]
image: /assets/images/torque-wrench/TotalStress.png
hide_header_image: true
permalink: /projects/torque-wrench/
category: Academic
priority: 30
---

<p><strong>MAE 3270 — Mechanics of Materials | Fall 2026</strong></p>

## Project Overview

The objective of this project is to design a non-ratcheting, 3/8-inch drive horizontally indicating torque wrench rated for 600 in-lbf. The primary design objective is to maximize the deflection of the wrench handle at the rated torque, thereby improving the sensitivity of the torque wrench, while satisfying static strength, fracture, and fatigue requirements.

Analytical calculations were used to evaluate the baseline design and guide the selection of improved geometry and material properties. Finite element analysis was performed using ANSYS Mechanical to evaluate the performance of the designs.

**Collaborators:** NA

### Design Requirements

| Requirement | Target |
|---|---:|
| Rated torque | 600 in-lbf |
| Minimum load point deflection | 1 in |
| Static strength safety factor | 2 |
| Crack growth safety factor | 2 |
| Fatigue stress safety factor | 1.5 |
| Assumed crack depth | 0.04 in |
| Fatigue loading | Fully reversed |
| Fatigue life | 100,000 cycles |

Additional design considerations include weight, material cost, machinability, recyclability, and corrosion resistance.

---

## 5.1 The Baseline Design

### 5.1.1 Results

#### 1. Hand Calculations

The provided baseline design has the following geometry and loading conditions.

| Parameter | Value |
|---|---:|
| Length to load point, L | 16 in |
| Handle width, h | 0.45 in |
| Handle thickness, b | 0.5 in |
| Square drive | 3/8 in |
| Clamped drive length | 0.4 in |
| Applied torque | 600 in-lbf |
| Applied lateral force | 37.5 lbf |

The baseline design uses M42 tool steel with the following material properties.

| Material Property | Value |
|---|---:|
| Young's modulus | 32 Msi |
| Poisson's ratio | 0.29 |
| Ultimate tensile strength | 370 ksi |
| Fracture toughness | 15 ksi√in |
| Fatigue strength at 100,000 cycles | 150 ksi |
| Density | 0.29 lb/in³ |
| Material cost | $6/lb |

**Analytical Results**

| Parameter | Result | Requirement |
|---|---:|---:|
| Maximum normal stress | 35.56 ksi | — |
| Load point deflection | 0.421 in | ≥ 1 in |
| Static strength safety factor | 10.4 | ≥ 2 |
| Crack growth safety factor | 1.06 | ≥ 2 |
| Fatigue safety factor | 4.22 | ≥ 1.5 |

The baseline design satisfies the static strength and fatigue requirements but fails to meet the minimum deflection and crack growth safety factor requirements.


#### 2. Finite Element Analysis

![Baseline normal stress]({{ '/assets/images/torque-wrench/TotalStress_OG.png' | relative_url }})

*Figure 1. Normal stress distribution along the baseline torque wrench.*

![Baseline local normal stress]({{ '/assets/images/torque-wrench/LocalStress_OG.png' | relative_url }})

*Figure 2. Normal stress at node 2886 along the baseline wrench handle.*

![Baseline deformation]({{ '/assets/images/torque-wrench/DeflectionOG.png' | relative_url }})

*Figure 3. Total deformation of the baseline torque wrench.*

| Parameter | FEM Result |
|---|---:|
| Maximum tensile normal stress | 74.878 ksi |
| Maximum compressive normal stress | -74.879 ksi |
| Selected nodal normal stress | 34.217 ksi |
| Maximum total deformation | 0.46653 in |

### 5.1.2 Questions

#### 1. Comparison of Maximum Normal Stresses

The hand-calculated maximum normal stress was 35.56 ksi, while the maximum tensile normal stress obtained from FEM was 74.878 ksi. The FEM result is approximately 111% higher than the analytical result. This difference can primarily be attributed to the localized stress concentration at the interface between the square drive and the wrench handle, which is not accounted for in the simplified analytical beam model.

When examining the normal stress along the wrench handle outside this localized region, a stress of 34.217 ksi was obtained at node 2886. This differs from the analytical result by approximately 3.78%, demonstrating close agreement between the analytical bending model and the FEM results away from the stress concentration.

#### 2. Comparison of Displacements

The hand-calculated load point deflection was 0.421 inches, while the FEM analysis yielded a maximum total deformation of 0.46653 inches. The FEM result is approximately 10.81% greater than the analytical result.

This difference may be attributed to the simplified geometry and idealized boundary conditions assumed in the analytical beam model. The FEM model accounts for the three-dimensional geometry of the wrench, including deformation near the drive and handle interface.


## 5.2 Your Design

### 5.2.1 Results

#### 1. CAD Model and Dimensions

![Redesigned wrench CAD model]({{ '/assets/images/torque-wrench/Torque Wrench Materials.png' | relative_url }})

*Figure 4. Isometric CAD view of the redesigned torque wrench.*

![Dimensioned torque wrench schematic]({{ '/assets/images/torque-wrench/Engineering Wrench Drawing with 0.050-Inch Fillets.png' | relative_url }})

*Figure 4b. Dimensioned schematic of the redesigned torque wrench. All dimensions are in inches.*

| Parameter | Value |
|---|---:|
| Length to load point, L | 20.500 in |
| Total handle length | 20.875 in |
| Drive center to rear edge | 0.375 in |
| Clearance behind drive | 0.1875 in |
| Handle width, h | 0.400 in |
| Handle thickness, b | 0.400 in |
| Fillet radius (verify in CAD) | 0.010 in |
| Square drive | 0.375 × 0.375 in |
| Drive height | 0.500 in |

#### 2. Material Selection

The selected material for the redesigned torque wrench is AISI 4340 quenched and tempered steel.

| Material Property | Value |
|---|---:|
| Young's modulus | 29.8 Msi (room temperature) |
| Poisson's ratio | 0.3265 |
| Yield strength | 217 ksi (lower bound) |
| Ultimate tensile strength | Not provided in captured record |
| Fracture toughness | Not verified |
| Fatigue strength at 100,000 cycles | Not verified |
| Fatigue strength at 10 million cycles | 75.3–87 ksi |
| Density | 0.283 lb/in³ |
| Material cost per pound | $0.7595/lb |

**Material Selection Justification**

The material was selected to balance strength, fracture toughness, fatigue resistance, and elastic stiffness. Compared with the baseline, the longer lever arm and smaller handle cross section increase deflection, while the selected steel is intended to provide sufficient resistance to fracture and repeated loading. The selected modulus, yield strength, density and price are based on the Granta EduPack record. Fracture toughness and fatigue strength at the specified life remain to be verified.

#### 3. Loads and Boundary Conditions

![Boundary conditions]({{ '/assets/images/torque-wrench/BoundaryConditions.png' | relative_url }})

*Figure 5. Applied boundary conditions in ANSYS Mechanical. Boundary condition A constrains the upper 0.4 inches of the square drive to zero displacement in all three coordinate directions. Boundary condition B applies a lateral force of 29.268 lbf at the end of the handle, producing a torque of 600 in-lbf.*

The upper 0.4 inches of the square drive were clamped. A lateral force was applied at the end of the handle, 20.5 inches from the center of the drive. The force required to produce the rated torque is F = T/L = 600/20.5 = 29.2683 lbf. The fatigue loading condition is fully reversed at ±600 in-lbf.

#### 4. Maximum Normal Stress Contour

![Redesigned wrench normal stress]({{ '/assets/images/torque-wrench/TotalStress.png' | relative_url }})

*Figure 6. Z-direction normal stress distribution under the rated torque of 600 in-lbf.*

![Redesigned wrench local normal stress]({{ '/assets/images/torque-wrench/LocalStress.png' | relative_url }})

*Figure 7. Representative handle normal stress of 55.117 ksi at node 1126.*

#### 5. Finite Element Analysis Results

![Redesigned wrench deformation]({{ '/assets/images/torque-wrench/Deflection.png' | relative_url }})

*Figure 8. Total deformation of the redesigned torque wrench under the rated torque.*

| Parameter | Analytical Result | FEM Result |
|---|---:|---:|
| Applied torque | 600 in-lbf | 600 in-lbf |
| Applied lateral force | 29.2683 lbf | 29.2683 lbf |
| Maximum tensile normal stress | 56.250 ksi | 105.880 ksi |
| Maximum compressive normal stress | -56.250 ksi | -103.750 ksi |
| Representative handle normal stress | 56.250 ksi | 55.117 ksi |
| Deflection | 1.3221 in | 1.3839 in |

The analytical bending stress remains 56.250 ksi because the rated torque and handle cross section are unchanged. Using the selected modulus of 29.8 Msi and the corrected lever arm, the beam deflection is 1.3221 in. The FEM deflection is 4.67% greater.

The FEM analysis yielded a maximum total deformation of 1.3839 inches at the loaded end, exceeding the minimum deflection requirement by 38.39%. This represents an increase of approximately 196.6% relative to the baseline FEM result.

The localized maximum tensile normal stress of 105.880 ksi occurs near the drive-to-handle interface. The representative handle stress of 55.117 ksi is approximately 2.01% lower than the analytical bending stress of 56.250 ksi. The difference between the localized peak and the beam prediction reflects the stress concentration near the drive, which is not represented in the simplified beam model.

Following the guidance provided in class, the representative handle bending stress was used for the first-cut safety factor assessment. The localized peak remains an important consideration for further design refinement.

| Design Criterion | Result | Requirement | Status |
|---|---:|---:|---|
| Deflection (FEM) | 1.3839 in | ≥ 1 in | Pass |
| Static strength safety factor | 3.94 | ≥ 2 | Pass |
| Crack growth safety factor | ≈2.79 | ≥ 2 | Provisional pass |
| Fatigue stress safety factor | ≈1.98 | ≥ 1.5 | Provisional pass |

The static safety factor is 217/55.117 = 3.94. The fracture and fatigue safety factors are provisional estimates obtained by scaling the previous nominal-stress safety factors by the ratio 56.495/55.117. They require confirmation using the final material properties and MATLAB calculations. Under this nominal-stress assessment, the redesigned wrench is expected to meet all four requirements. This does not independently establish safety at the localized stress concentration.

#### 6. Weight, Cost, and Material Considerations

| Parameter | Result |
|---|---|
| Weight (lb) | 0.965 (estimated) |
| Material cost (USD) | $0.73 (raw material) |
| Recyclability | Steel is recyclable |
| Machinability | Machining speed 31 sfm (Granta) |
| Fresh water corrosion resistance | Verify selected material condition and finish |

The estimated volume is 3.4103 in³, neglecting the small fillet volume. Using the selected density and price gives a weight of 0.965 lb and raw material cost of $0.73. Relative to the baseline estimates of 1.04 lb and $6.26, these represent reductions of approximately 7.2% and 88.3%. Manufacturing costs would additionally depend on machining, heat treatment, finishing, and inspection.

---

### 5.2.2 Reflection

#### 1. Additional Design Considerations

What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?

I would consider the environmental impact of material production and heat treatment, manufacturing waste, and the ability to recycle the wrench at the end of its life. Economically, I would evaluate machining time, tooling, finishing, and production volume rather than only raw material cost. Safety considerations would include overload behavior, fatigue cracking near the drive, grip comfort, and the accuracy and readability of the torque indication. A corrosion-resistant finish and comfortable handle would also improve durability and appearance.

#### 2. Additional Knowledge and Skills

What additional information, knowledge, and skills would you need to acquire to fully design, cost, and manufacture such a torque wrench?

I would need a better understanding of manufacturing tolerances, heat treatment, surface finishing, and how these processes affect material properties and fatigue life. I would also need to learn more about torque wrench calibration, applicable standards, and experimental testing. A more detailed analysis of the drive stress concentration, including mesh convergence and physical testing, would be necessary before finalizing the design. Supplier quotes and manufacturing process estimates would help establish a realistic production cost.

#### 3. Acquiring Engineering Knowledge

Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills, and where might you find the needed information?

I would consult engineering handbooks, applicable torque tool standards, material supplier data, and published research. I would also seek advice from experienced design engineers, machinists, and manufacturing specialists. Working with them to produce and test prototypes would help me understand practical limitations that may not be apparent in analytical calculations or simulations. I would use experimental results to validate assumptions and refine the design.

#### 4. Lifelong Learning

Why is lifelong learning essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

Engineering tools, manufacturing processes, and design methods continually evolve. Engineers need to keep learning to make informed decisions and recognize the limitations of their existing knowledge. Throughout my career, I plan to develop my skills through hands-on projects, technical literature, collaboration with engineers from different disciplines, and continued training. I also want to use feedback from testing and design failures to improve my approach to future engineering problems.
