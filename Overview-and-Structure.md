The code is structured so that it should be (I hope) very easy to see what's going on. In the directory ``src/`` there is the main code ``1d_pimc.cc`` and the needed ``*.cc`` libraries, while the required corresponding headers are placed in the ``include`` directory. Final executable file will compiled by the ``makefile`` and put into the ``bin`` folder. The ``data`` directory is intended to contain both the ``init`` file needed by the simulation program as well the outputs that will be produced. Here the structure:

```
├── 1d_pimc
    ├── LICENSE.txt
    ├── makefile
    ├── README.md
    ├── bin
    │   └── 1d_pimc
    ├── src
    │   ├── 1d_pimc.cc
    │   ├── iostruct.cc
    │   ├── pathclass.cc
    │   ├── pimcclass.cc
    │   └── potentials.cc
    ├── include
    │   ├── iostruct.h
    │   ├── pathclass.h
    │   ├── pimcclass.h
    │   └── potentials.h
    └── data
        └── init
```