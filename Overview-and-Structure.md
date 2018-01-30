**1DPIMC** is a C++ program allowing to perform a Path Integral Quantum Monte-Carlo simulation of a one-dimensional system made up by impenetrable particles. In this section an overview of the program is presented, together with relevant details about the physical system, its discretization, the update algorithm, the implementation and the structure of the code.

## General remarks
The key point of the Path Integral (PI) formulation of Quantum Mechanics lies in the equivalence with the statistical mechanics of a quantum system. The partition function of the system, rotated in the Euclidean space (imaginary time) is written in terms of the integral over all the possible paths followed by the system in its evolution, while system configurations are weighted by the Boltzmann factor. The imaginary-time paths are closed by periodic boundary conditions and have length ~~h~~/kT, where T is the temperature of the system.

Monte-Carlo (MC) simulations are performed by discretizing t


