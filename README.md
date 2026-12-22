
# Parametric Design of a NACA 2412 Tapered Wing

**Author:** Bharathram P  
**Institution:** Manipal Institute of Technology, Manipal  
**Discipline:** B.Tech Mechanical Engineering  
**Software:** Autodesk Fusion | Microsoft Excel  
**Project Type:** Independent Engineering Portfolio Project

## 1. Project Overview

This project presents the conceptual parametric CAD design of a NACA 2412 tapered aircraft wing, incorporating an external aerodynamic profile, internal structural framework, dual spars, lightening holes and wing skin.

The project integrates CAD modelling, engineering drawings, geometric calculations and material-based mass assessment into a documented engineering design workflow.

![External Wing](images/01_External_Wing.png)

## 2. Design Specifications

| Parameter | Value |
|---|---:|
| Airfoil | NACA 2412 |
| Root chord | 300 mm |
| Tip chord | 150 mm |
| Modelled span | 1000 mm |
| Taper ratio | 0.50 |
| Planform area | 0.225 m² |
| Mean aerodynamic chord | 233.333 mm |
| Trailing-edge angle | 8.531° |
| Number of ribs | 6 |
| Number of spars | 2 |
| Number of lightening holes | 18 |
| Nominal rib thickness | 2 mm |
| Nominal skin thickness | 1 mm |
| Selected material | Aluminium 6061-T6 |

## 3. Airfoil Geometry

The NACA 2412 airfoil features:

- Maximum camber of 2% of the chord.
- Maximum camber located at 40% of the chord.
- Maximum thickness of 12% of the chord.

Root and tip airfoil profiles were used to generate the tapered three-dimensional wing geometry.

![Airfoil Profile](images/08_Airfoil_Profile.png)

![Wing Planform](images/05_Top_View.png)

## 4. Internal Structural Design

The internal framework consists of six spanwise-distributed ribs and two longitudinal spars.

Three circular lightening holes were incorporated into each rib to reduce material volume.

![Internal Framework](images/02_Internal_Framework.png)

### Root Rib

![Root Rib](images/04_Root_Rib.png)

### Individual Structural Bodies

The original multi-body CAD model retains the six ribs and two spars as separate bodies.

![Individual Bodies](images/07_Individual_Bodies.png)

## 5. Wing Skin and Assembly

A nominal 1 mm wing skin was modelled around the external aerodynamic geometry.

The transparent visualization illustrates the relationship between the wing skin and internal framework.

![Transparent Wing](images/03_Transparent_Wing.png)

### Sectional Visualization

![Section Analysis](images/06_Section_Analysis.png)

## 6. Engineering Design Methodology

1. Generate root and tip NACA 2412 airfoil profiles.
2. Construct the tapered wing using loft geometry.
3. Establish nominal rib stations along the span.
4. Model six internal ribs.
5. Create front and rear spars.
6. Incorporate 18 circular lightening holes.
7. Develop the external wing skin.
8. Preserve individual-body and unified-framework CAD versions.
9. Assign physical materials and extract CAD mass properties.
10. Prepare engineering drawings and analytical calculations.
11. Export native Fusion and neutral STEP files.
12. Document engineering results and design limitations.

## 7. Engineering Results

| Metric | Result |
|---|---:|
| Taper ratio | 0.500 |
| Segment planform area | 0.225 m² |
| Mean aerodynamic chord | 233.333 mm |
| Segment aspect ratio | 4.444 |
| Assumed mirrored full-wing aspect ratio | 8.889 |
| Aluminium framework mass | 394.601 g |
| Steel framework mass | 1147.266 g |
| Aluminium skin mass | 1216.891 g |
| Nominal combined mass | 1611.492 g |
| Solid aluminium reference mass | 11591.962 g |
| Nominal mass reduction | 86.10% |
| Framework material mass saving | 65.61% |

The nominal mass reduction is calculated relative to a solid aluminium reference wing. Possible overlapping volume between the skin and framework has not been deducted.

The material comparison represents a mass assessment for unchanged framework geometry, not equivalent structural performance.

## 8. Engineering Drawings

Two A3 engineering drawings were prepared:

- External wing geometry, including planform dimensions and orthographic views.
- Internal structural arrangement, including ribs, spars and sectional details.

[View Engineering Drawings](engineering_drawings/)

## 9. Project Deliverables

| Resource | Link |
|---|---|
| Airfoil DXF profiles | [Airfoil Data](airfoil_data/) |
| Native Fusion and STEP models | [CAD Files](CAD/) |
| Formula-driven Excel calculations | [Calculations](calculations/) |
| Engineering drawings | [Drawings](engineering_drawings/) |
| CAD visualizations | [Image Gallery](images/) |
| Engineering results | [Results PDF](results/NACA2412_Engineering_Results.pdf) |
| Complete technical report | [Technical Report PDF](report/NACA2412_Final_Technical_Report.pdf) |

## 10. Technical Skills Demonstrated

- Parametric CAD modelling
- Airfoil geometry interpretation
- Loft and extrusion operations
- Multi-body structural modelling
- Rib and spar design
- Lightening hole modelling
- Boolean operations
- Sectional visualization
- Engineering drawing preparation
- Physical material assignment
- CAD mass property assessment
- Analytical wing geometry calculations
- Excel-based engineering calculations
- STEP and native CAD export
- Technical documentation

## 11. Limitations and Future Scope

This project is a conceptual educational engineering model.

- Skin-to-framework fit and interference remain unresolved.
- The nominal combined mass does not account for overlapping volume.
- Structural strength, stiffness and buckling resistance have not been validated.
- No CFD or FEA simulations are claimed.
- Manufacturing tolerances and joining methods have not been established.
- The model is not intended for manufacturing or flight use.

Future development may include interference resolution, structural load analysis, mesh convergence studies, aerodynamic simulation and manufacturing feasibility assessment.

## 12. Conclusion

This project demonstrates an integrated conceptual wing design workflow, from airfoil geometry and parametric CAD modelling to structural layout, engineering drawings and quantitative mass assessment.

The project establishes a foundation for further learning in aerospace structures, computational engineering and mechanical design.

---

**Bharathram P**  
B.Tech Mechanical Engineering  
Manipal Institute of Technology, Manipal
