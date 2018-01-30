**1DPIMC** is a C++ program allowing to perform a Path Integral Quantum Monte-Carlo simulation of a one-dimensional system made up by impenetrable particles. In this section an overview of the program is presented, together with relevant details about the physical system, its discretization, the update algorithm, the implementation and the structure of the code.

## General remarks
The key point of the Path Integral (PI) formulation of Quantum Mechanics lies in the equivalence with the statistical mechanics of a quantum system. The partition function of the system, rotated in the Euclidean space (imaginary time) is written in terms of the integral over all the possible paths followed by the system in its evolution, while system configurations are weighted by the Boltzmann factor. The imaginary-time paths are closed by periodic boundary conditions and have length _~~h~~/kT_, where _T_ is the temperature of the system. Monte-Carlo (MC) simulations are performed by discretizing the imaginary-time direction in _Nt_ steps with a finite small length _tau_, so that the system temperature is given by _tau*Nt=1/T_ (with _k=~~h~~=1_ from now on). The action of the system is therefore discretized as well. In this program the discretization adopted is that presented in [Creutz and Freedman (1981)][1], using a simple left derivative in the kinetic term. Time independent potential terms can be added in a straightforward way since they do not need to be discretized. For details about the discretization used in this program, but also  brief and concise review of the PI method in QMC, we refer [Creutz and Freedman (1981)][1]


[1]: https://doi.org/10.1016/0003-4916(81)90074-9


