---
title: 'SALOME: Bridging CAD, Meshing, and Visualization in Numerical Simulations'

tags:
  - numerical simulation
  - CAD
  - meshing
  - visualization
  - Python

authors:
  - name: Mohd Afeef Badri
    orcid: 0000-0002-4646-8309
    corresponding: true
    affiliation: 1
  - name: Christophe Bourcier
    affiliation: 1
  - name: Nicolas Crouzet
    affiliation: 1
  - name: Nabil Ghodbane
    affiliation: 1
  - name: Alejandro Ribes-Cortes
    affiliation: 2
  - name: Anthony Geay
    affiliation: 2
  - name: Jean-Philippe Argaud
    affiliation: 2
  - name: Eric Fayolle
    affiliation: 2

affiliations:
 - name: Université Paris-Saclay, CEA, Service de Génie Logiciel pour la Simulation, 91191, Gif-sur-Yvette, France
   index: 1
 - name: EDF R&D, 91120, Palaiseau, France
   index: 2

date: 13 May 2026

bibliography: paper.bib

# Optional fields if submitting to a AAS journal too, see this blog post:
# https://blog.joss.theoj.org/2018/12/a-new-collaboration-with-aas-publishing
# aas-doi: 10.3847/xxxxx <- update this with the DOI from AAS once you know it.
# aas-journal: Astrophysical Journal <- The name of the AAS journal.
---

# Summary

SALOME[^1] is an open-source platform that offers researchers and engineers a comprehensive environment for numerical simulation pre- and post-processing tasks. Primarily developed by the French Alternative Energies and Atomic Energy Commission (CEA) and Électricité de France (EDF), SALOME is composed of different modules that provide Computer Aided Design (CAD), meshing, mesh adaptation, data visualization, calculation supervision, and uncertainty quantification services. It supports complete computational workflows across a wide range of scientific and engineering domains, including computational fluid dynamics (CFD), structural mechanics, thermal analysis, and multiphysics coupling. Users can interact with these modules either through an intuitive graphical user interface (GUI) or through Python scripts, with full interoperability between both modes of operation. This dual-interface approach improves accessibility for novice users while providing flexibility for advanced practitioners, and enables efficient automation of complex workflows. A key feature of SALOME is its extensibility, allowing researchers and software developers to construct domain-specific applications by assembling and customizing its modules. This capability facilitates the development of tailored solutions for particular numerical simulation challenges, such as SALOME_CFD [@salomecfd] for fluid dynamics, SALOME_MECA [@AsterAster] for structural mechanics, and other domain-specific platforms that integrate custom solvers, visualization pipelines, or coupling strategies.

[^1]: SALOME stands for *Simulation numérique par Architecture Logicielle en Open source et à Méthodologie d'Évolution*, which translates to *Numerical Simulation using Open Source Software Architecture with Evolutionary Methodology*.

# Statement of need

Numerical simulations are widely used in science and engineering to study complex physical phenomena and optimize system designs. A typical simulation workflow involves several key steps: computational geometry creation or import, mesh generation, physical model setup, numerical solution, and post-processing the results for analysis. Each of these steps requires specialized tools and expertise. While powerful specialized tools exist for individual steps, integrating them into a seamless, automated pipeline remains challenging. Data exchange issues, inconsistent user interfaces, and limited scripting capabilities often lead to time-consuming manual work and reduced reproducibility. SALOME was developed to address this fragmentation by offering a unified, extensible open-source platform, hosting all these services under one roof.

# State of the Field

For numerical simulations, commercial platforms such as ANSYS, Abaqus, COMSOL Multiphysics,  offer integrated environments but are constrained by high licensing costs and limited customizability. In the open-source community, powerful individual tools have emerged, such as FreeCAD for parametric CAD, Gmsh and Netgen for meshing, ParaView for visualization, OpenFOAM, MOOSE, and FreeFEM for numerical solving, and preCICE [@chourdakis2022precice] and MUI [@tang2015multiscale] for multiphysics coupling. These components are powerful and widely adopted, yet combining them into automated workflows remains cumbersome due to interoperability and interface issues. SALOME addresses this gap and provides a tightly integrated open-source alternative that ranges from CAD modeling and mesh generation to data exchange, workflow orchestration, and results visualization. The individual modules of SALOME are described in detail in the following section.

# Software Design

SALOME is built on a modular architecture offering a comprehensive suite of tools for the entire simulation workflow.

![Modular architecture of the SALOME platform, with SALOME modules highlighted in magenta.\label{fig:examplesalome}](./images/salome-arc.png)

This modularity is a deliberate design choice in SALOME over a monolithic, single-purpose tool. Each module (CAD, meshing, visualization, etc.) is developed and maintained largely independently, each in its own repository. This makes it easier to add, update, remove, or replace individual capabilities of a module over time. Two foundational modules, KERNEL and GUI, provide the common infrastructure that brings these independently developed modules together into a single consistent platform. KERNEL manages the underlying application services and module integration, while GUI provides a unified Qt-based graphical interface through which users can access and interact with the available modules. At the scripting level, a common Python API lets objects (geometries, meshes, fields) created in one module be passed directly to another, so a workflow can move from CAD to meshing to visualization without manual data conversion between modules. Each module is found at runtime through environment variables lookup that dynamically builds the application with the selected modules. Figure \ref{fig:examplesalome} illustrates this architecture, highlighting how the independently developed functional modules are brought together through the common KERNEL and GUI infrastructure and interact with external files, solvers, and user interfaces.

Beyond integrating its core modules, this architecture allows developers to extend SALOME by creating custom modules and integrating external simulation tools without modifying its core components. To facilitate the development of new modules, SALOME provides PYHELLO, an example module implemented in Python that demonstrates how to develop and integrate additional functionalities using the services provided by KERNEL and GUI. PYHELLO serves as a practical starting point for developers wishing to create their own modules. A corresponding HELLO example is also available in C++.

This extensibility has been successfully demonstrated through several domain-specific applications built upon SALOME. A list of these applications is given in the [Research Impact Statement section](#research-impact-statement). These applications illustrate how SALOME's existing capabilities can be combined with specialized solvers and custom functionalities to develop tailored numerical simulation environments. 

The following subsections describe the main modules and capabilities provided by the SALOME platform.

## CAD

**SHAPER** and **GEOM** modules provide CAD capabilities built on top of Open Cascade [@occ]. While GEOM focuses on procedural, scripting-oriented geometry creation, SHAPER offers a modern, parametric, feature-based GUI. Key functionalities include:

- Interactive or Python-scripted creation of complex geometries

![Left: magnet system of a nuclear fusion synchrotron (tokamak) geometry detailed in GEOM, from [@tactics], right: complex geometry detailed with SHAPER.\label{fig:example1}](./images/shaper_geom.png)

- Import/export for standard CAD formats (e.g., XAO, STEP, IGES, STL) to ensure interoperability
- Advanced geometry cleaning, healing, and Boolean operations
- Parametric modeling for easy geometry updates and parametric studies

Figure \ref{fig:example1} displays industrial geometries generated by these modules, including a tokamak component constructed in GEOM and complex CAD in SHAPER.

## Mesh

**SMESH** is the meshing module of SALOME designed to produce meshes suitable for numerical simulation. For mesh generation, SMESH incorporates SALOME's in-house meshing algorithms, alongside open-source ones from Gmsh [@geuzaine2009gmsh] and NETGEN [@schoberl1997netgen], and commercial ones (MeshGems) from Spatial [@ds3]. SMESH provides:

- High-quality 0D–3D mesh generation, including high-order elements
- Diverse element types (hexahedral, tetrahedral, polyhedral) and hybrid meshes
- Algorithm mixing for versatile handling of complex geometry
- Quality analysis, automatic correction, and extensive format support (e.g., MED, CGNS)

![Left: hybrid mesh of a nuclear reactor component, from [@bottcher2024cfd], right: hexahedral-core mesh.\label{fig:example2}](./images/smesh-new.png)

Figure \ref{fig:example2} illustrates SMESH's interoperability, combining algorithms like MeshGems, native viscous layers, and extrusion to mesh complex reactor components.

**HOMARD** performs mesh adaptation based on solution fields and refinement strategies, supporting iterative workflows (Figure \ref{fig:example3}).

![An example of mesh adaptation in HOMARD.\label{fig:example3}](./images/homard.png)

**MEDCOUPLING** handles mesh/field data exchange, parallel interpolation, and co-simulation. Built on the MED format (a standardized data model for mesh and field data), it ensures interoperability between multiphysics codes (Figure \ref{fig:example}). Its mesh and field manipulation and interpolation capabilities complement dedicated coupling libraries such as preCICE [@chourdakis2022precice] and MUI [@tang2015multiscale], which focus on communication and data exchange between simulation codes.

![An example of mesh field interpolation using MEDCOUPLING.\label{fig:example}](./images/medcoupling.png)

## Simulation Workflow and Supervision

**YACS** is SALOME’s module for coordinating multidisciplinary simulations involving the interaction of multiple physical models or codes. It allows users to design, automate, and control simulation workflows through a graphical interface or Python scripts, and supports both sequential and coupled execution strategies.

**EFICAS** is a module in SALOME that serves to generate multi-code inputs and environments. It handles multiple versions of supported codes through developer-defined “Catalogue” files that specify available commands and parameters.

**JOBMANAGER** is a module for managing the execution of simulation jobs on local or remote computing resources. It provides functionalities for job submission, monitoring, and resource allocation, streamlining the integration of simulation workflows with batch or HPC environments.

## Visualization

**PARAVIS** is SALOME’s integrated module for advanced data visualization, built on ParaView [@ayachit2015paraview]. It is accessible through both the graphical interface and Python scripts, and is extended with specialized plugins for numerical simulation post-processing. Notable features include visualization of mechanical fields at quadrature points, support for loading MED files, a static-mesh filter to accelerate post-processing of transient simulations, and tools for remeshing slices into triangular meshes. Figure \ref{fig:example4} presents two examples of simulation results visualized with PARAVIS.

![Two examples of numerical solution field visualizations in PARAVIS.\label{fig:example4}](./images/paravis.png)

## Uncertainty Quantification

**PERSALYS**, the graphical user interface dedicated to uncertainty quantification (UQ) based on OpenTURNS [@openturns], is a native SALOME module developed by EDF and Phimeca. It provides an intuitive frontend for defining input distributions, generating design of experiments, building surrogate models, performing reliability and sensitivity analysis, and managing optimization or calibration workflows. It enables robust parametric studies and uncertainty propagation through simulation chains with minimal setup effort.

# Research Impact Statement

SALOME is widely used in academia and industry, supporting research and development across multiple engineering disciplines. Below is a non-exhaustive list of recent solvers and platforms that integrate SALOME:

- [code_aster](https://code-aster.org/): state-of-the-art finite element solver for mechanics, relying on SALOME for geometry, meshing, and post-processing via SALOME_MECA [@AsterAster].
- [code_saturne](https://www.code-saturne.org) [@codesaturn]: a parallel finite-volume CFD solver integrated into SALOME_CFD [@salomecfd].
- [Kratos Multiphysics](https://kratosmultiphysics.github.io/Kratos/): a parallel, multi-disciplinary FEM framework [@kartos] ported to SALOME [@kartosplugin].
- [AZTLAN platform](https://inis.iaea.org/search/searchsinglerecord.aspx?recordsFor=SingleRecord&RN=46065134): a Mexican platform for nuclear reactor analysis and design [@torres2015aztlan].
- DRAGON5/DONJON5 [@hebert2013dragon5]: platforms for fission reactor simulation, including space applications, integrated into SALOME [@hebert2014integration].
- ALAMOS: a geometry and meshing tool for neutron physics in nuclear reactors [@tomatis2022overview]. 
- SMARDDA: a plasma–surface interaction module for tokamak design using SALOME for GUI, CAD, meshing, and visualization [@kos2019smiter]. 
- McCAD: a geometry conversion tool for Monte Carlo simulations that uses SALOME for CAD manipulation and material assignment [@jne4020031].

SALOME has also been used as a component in numerical simulations reported in recent publications covering FEM–FVM coupling [@barbi2021femus; @zerkak2007lwr], molecular dynamics [@biagooi2020effects], nuclear engineering [@aydemir2019coupling; @zhang2021development], aerospace engineering [@ermakov2020generation], and magnet design [@nunio2011salome; @pirapakaran2023fft].

# Documentation and Availability

Comprehensive tutorials and detailed user and developer documentation are available for all SALOME modules [@salomedoc].

SALOME provides precompiled binaries for Linux and Windows, available from the official [SALOME website](https://www.salome-platform.org/), along with the SAT tool for building from source. Detailed instructions for installing and configuring SALOME, as well as building it from source using SAT, are provided in the [SALOME GitHub wiki](https://github.com/SalomePlatform/.github/wiki/SAT).

# AI Usage Disclosure

AI tools were used for minor editorial support and language polishing during the preparation of this manuscript. All software-related aspects, including source code, development, design, testing, and validation, were carried out and verified by human developers and contributors.

# Acknowledgements

We thank CEA and EDF for financing SALOME over the past 20 years. We also acknowledge Open CASCADE for their extensive development and support, alongside the many contributors who have shaped SALOME's evolution, listed in the [SALOME contributors list](https://github.com/SalomePlatform/salome-joss/blob/main/CONTRIBUTORS.md).

# References
