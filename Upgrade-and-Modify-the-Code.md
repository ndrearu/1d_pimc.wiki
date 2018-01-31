The code itself is very simple and structured so that it should be very easy to modify and improve it. Here there is a discussion about some modifications and upgrades that may be needed, some of them planned in the TODO. Any suggestion is very appreciated!

- **Computation of new observables**: The code as it is involves only the computation of the action of the system. Any other observable can be defined and its natural place would be in the ``PIMCClass`` as member function, just as the provided ``get_Action()``. Then, in the MC loop in ``1d_pimc.cc``, it must be added to the print in the ``meas`` file as new column. This modification can be viewed as an alternative to, instead, use the data in ``confs`` and compute the observables from scratch with other codes.

- 