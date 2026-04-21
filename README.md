# discrete-class-ab-amplifier
Three-stage discrete power amplifier design with iterative hardware validation and thermal stabilization.

## Project Overview
This repository contains the design, simulation, and 4-layer PCB layout for a three-stage discrete audio power amplifier. The project focused on achieving stability in the feedback loop and resolving DC offset issues identified during the transition from theoretical modeling to physical layout.

## Guide for Review
To navigate the technical documentation based on your available time, I recommend the following entry points:

**The Technical Narrative (Recommended)**
Start with the documentation in folder `03_Project_Documentation`. The *Design Narrative* provides the engineering context, the evolution of the circuit architecture, and the hardware validation plan used to stabilize the design.

**Technical Deep Dive**
To review the engineering files in chronological order, please follow the numerical directory structure:
1. **01_Schematics_and_Simulation:** LTspice circuit models and transient/FFT analysis.
2. **02_PCB_Design:** KiCad 4-layer layout files and signal integrity considerations.
3. **03_Project_Documentation:** Design calculations, Bill of Materials (BOM), and project reports.

## PCB Design
The final layout was optimized for thermal management of the output stage and parasitic mitigation.

![PCB 3D Render](02_PCB_Design/3D_Render_Front.jpg)
*Figure 1: 3D render of the production-ready 4-layer PCB.*

---
Thank you for reviewing this project.
