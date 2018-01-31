For starters, compile the code through the ``makefile``. In this version there is no particular settings or environmental variable to be set but the ``-fopenmp`` flag which will activate the multi-thread mode with OPENMP. If you are not interested, just comment out this flag; conversely, take a look to the page [Settings OPENMP](https://github.com/ndrearu/1d_pimc/wiki/Settings-OPENMP) of this Wiki for details about the parallelization of the code.

The executable file ``1d_pimc`` is placed into the ``bin/`` directory. From now on, lets suppose the ``init`` file to be in the ``data/`` directory. Then, the program runs via the following command:

```
~$ ./bin/1d_pimc data/
```

where the ``init`` file prototype is the following

```
Nparticle # The numbers of particle in the system
Ntau      # Number of imaginary-time slices
tau       # Dimensionless length of the discretized time step 
mass      # Dimensionless mass of the particles
boxlength # Full size of the box containing the system centered at the origin

V1form    # The name of the one-particle potential
V1pars    # Integer number of constants of the potential followed by their value
V2form    # The name of the interaction potential
V2pars    # Same as before

MCsteps   # Number of MC steps performed by the simulation
MCeach    # How often configurations and measures be computed and printed
MCstart	  # Boolean with 0 if cold start and 1 if saved configuration must be loaded
```

The first parameters are quite self-explanatory, but some important remarks are needed for the others.

- The system will live in a box with size ``boxlength`` centered at the origin, i.e. in the range [_-L/2_,+_L/2_] where _L_ is the boxlegth value. Finite size effects should become negligible if the box is large enough with respect to the relevant physical scale of the system. 

- The ``V1form`` and ``V2form`` must be chosen among the potentials defined in ``potentials.h``. Then, one must enter the number of constants needed in the definition of the potential and assign their values. For example, if we want to set the harmonic potential, we have
  ```c++
  // this is wrote in potentials.cc where all the potentials are defined
  double V1harmonic(double* par, double x){
    return par[0]*(x-par[1])*(x-par[1]);
  }
  
  // this is a part of the V1 wrapper in which the name of the potential is defined
  ...
  else if(V1form=="harmonic") V1 = std::bind(V1harmonic,V1par,_1);
  ...
  ```
  hence it is a function of a position (being a one-particle potential) and of two constant parameters, so in the ``init`` file it must be called in the following way
  ```
  V1form harmonic
  V1pars 2 1.0 0.5
  ```
  where we set the potential to be centered at _x=0.5_ with harmonic constant _1.0_. The same remarks hold also for the interaction potential selected by ``V2form`` and ``V2pars``.

- The last three parameters are all related to the MC simulation. The ``MCeach`` value can be chosen in order to avoid collecting too autocorrelated configurations for a subsequent analysis and measure of the data. This is obviously strongly related to the nature of the physical system one is studying.

- If a cold start is selected via ``MCstart`` equal to 0, then the simulation will start using a completely ordered first configuration: each particle trajectory is set as straight path, the particle separated by a given amount (which is reduced automatically if the boxlength is not big enough). In the case of hot start, the program will look for a ``confs`` file in the working directory and will read the last one (an integrity check is performed). This configuration will be used as start in the MC chain, and the outputs will be appended to the existing files. If it is not the case, the old files in the working directory will be overwritten by the new simulation.