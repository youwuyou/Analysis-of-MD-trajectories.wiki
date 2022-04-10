This wiki contains the documentation of the student project “MD Simulation of the liquid film”, which is a course project for the undergraduate course ⚗️ *[FS22 Statistical Physics and Computer Simulation [529-0483-00L]](https://gitlab.ethz.ch/stat-phys-cse-2022/chapters_4-5)* provided in FS22 at the ETHZ.

## Task Description


💡**Task 1: Surface structure of a liquid**

A study of the structure of a liquid film can be found in Ref. [1]. An initial configuration of a periodic liquid film (in the x-, y-direction) can be obtained from a homogeneous liquid configuration in a box with lengths a, b, and c by enlarging c such that the atoms do not interact with periodic images in the z-direction.

Monitor the atom density in the z-direction as a function of time in order to determine
the stability of the film. Is the stability dependent on the temperature T or the
Lennard-Jones parameters ε and σ

[[1] M. Rao and D. Levesque. Surface structure of a liquid film](assets/paper/1.433495.pdf)

💡**Task 2: Surface tension of a liquid film**

Determine the surface tension of liquid Lennard-Jonesium as a function of temperature by direct simulation of a vapor-liquid coexistence region. Use the formula

![Untitled](assets/images/surfaceTension.png)

where Lz is the length of periodic box in the z-direction, perpendicular to the vaporliquid surface, and pxx, pyy and pzz are the diagonal elements of the pressure tensor.
Literature: Ref. [2].

[[2] I. G. Tironi, P. Fontana, and W. F. van Gunsteren. A molecular dynamics
simulation study of liquid carbon tetrachloride](assets/paper/A_Molecular_Dynamics_Simulation_Study_of_Liquid_Carbon_Tetrachloride.pdf)

## Meeting Schedule

