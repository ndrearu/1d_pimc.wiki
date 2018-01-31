For starters, compile the code through the ``makefile``. The executable file ``1d_pimc`` is placed into the ``bin/`` directory. From now on, lets suppose the ``init`` file to be in the ``data/`` directory. Then, the program runs via the following command:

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

Some of the parameters are quite self-explanatory, but some important remarks are needed. First, the system will live in a box with size ``boxlength`` centered at the origin, i.e. in the range [_-L/2_,+_L/2_] where _L_ is the boxlegth value. The boundaries effects should become negligible if the size of the box turns out to be large with respect to the relevant physical scale of the system. 