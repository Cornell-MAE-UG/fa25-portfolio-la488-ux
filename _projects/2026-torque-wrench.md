---
layout: project
title: Torque Wrench Design & Finite Element Analysis
description: Mechanical design optimization, material selection, fracture and fatigue analysis, and finite element validation of a torque wrench.
category: Academic
technologies: [ANSYS, MATLAB, CAD, Granta EduPack]
hide_header_image: true
permalink: /projects/torque-wrench/
---

**MAE 3270 — Mechanics of Materials | Fall 2026**

## Project Overview

The objective of this project is to design a non-ratcheting, 3/8-inch drive horizontally indicating torque wrench rated for 600 in-lbf. The primary design objective is to maximize the deflection of the wrench handle at the rated torque, thereby improving the sensitivity of the torque wrench, while satisfying static strength, fracture, and fatigue requirements.

Analytical calculations were used to evaluate the baseline design and guide the selection of improved geometry and material properties. Finite element analysis was performed using ANSYS Mechanical to evaluate the performance of the designs.

**Collaborators:** TBD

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

The baseline design was analyzed in ANSYS Mechanical under an applied torque of 600 in-lbf, corresponding to a lateral force of 37.5 lbf applied 16 inches from the center of the drive.

The upper 0.4 inches of the drive were subjected to clamped boundary conditions.

<!-- Insert baseline FEM stress contour -->

<!-- Insert baseline FEM displacement contour -->

| Parameter | FEM Result |
|---|---:|
| Maximum normal stress | TBD |
| Load point deflection | TBD |

### 5.1.2 Questions

#### 1. Comparison of Maximum Normal Stresses

TBD

#### 2. Comparison of Displacements

TBD

---

## 5.2 Your Design

### 5.2.1 Results

#### 1. CAD Model and Dimensions

<!-- Insert dimensioned CAD model -->

| Parameter | Value |
|---|---:|
| Length to load point, L | TBD |
| Total wrench length | TBD |
| Handle width, h | TBD |
| Handle thickness, b | TBD |
| Fillet radius | TBD |
| Square drive | 3/8 in |

#### 2. Material Selection

The material selected for the redesigned torque wrench was TBD.

| Material Property | Value |
|---|---:|
| Young's modulus | TBD |
| Poisson's ratio | TBD |
| Yield strength | TBD |
| Ultimate tensile strength | TBD |
| Fracture toughness | TBD |
| Fatigue strength at 100,000 cycles | TBD |
| Density | TBD |
| Material cost per pound | TBD |

**Material Selection Justification**

TBD

#### 3. Loads and Boundary Conditions

<!-- Insert FEM boundary condition diagram -->

The redesigned wrench was analyzed under its rated torque of 600 in-lbf. The lateral force was determined by dividing the applied torque by the distance from the center of the drive to the load point.

The upper 0.4 inches of the drive were subjected to clamped boundary conditions.

#### 4. Maximum Normal Stress Contour

<!-- Insert redesigned wrench FEM stress contour -->

#### 5. Finite Element Analysis Results

| Parameter | Result |
|---|---:|
| Applied torque | 600 in-lbf |
| Applied lateral force | TBD |
| Maximum normal stress | TBD |
| Load point deflection | TBD |

**Design Requirements Verification**

| Design Criterion | Result | Requirement | Status |
|---|---:|---:|---|
| Load point deflection | TBD | ≥ 1 in | TBD |
| Static strength safety factor | TBD | ≥ 2 | TBD |
| Crack growth safety factor | TBD | ≥ 2 | TBD |
| Fatigue safety factor | TBD | ≥ 1.5 | TBD |

**Discussion**

TBD

#### 6. Weight, Cost, and Material Considerations

| Parameter | Result |
|---|---|
| Weight (lb) | TBD |
| Material cost (USD) | TBD |
| Recyclability | TBD |
| Machinability | TBD |
| Fresh water corrosion resistance | TBD |

TBD

---

### 5.2.2 Reflection

#### 1. Additional Design Considerations

What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?

TBD

#### 2. Additional Knowledge and Skills

What additional information, knowledge, and skills would you need to acquire to fully design, cost, and manufacture such a torque wrench?

TBD

#### 3. Acquiring Engineering Knowledge

Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills, and where might you find the needed information?

TBD

#### 4. Lifelong Learning

Why is lifelong learning essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

TBD
