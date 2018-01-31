The ``1d_pimc`` program can be used in a multi-thread mode using OPENMP. Parallelization is applied to the update algorithm which represent the core of the MC simulation. Indeed, most of the running time is devoted to the MC steps, jumping from a configuration to another in the definition of the chain.

The mode is activated by using the flag ``-fopenmp`` when compiling the code. In the ``makefile`` provided, this option is not commented out, so remove it if needed. Otherwise, the ``_OPENMP`` variable is defined through the code. Notice that, in this program, all the OPENMP pragmas and modifications appears only in the ``pimcclass.*`` files. Once activated, the program needs to know how many threads must be used. This setting is placed in the ``pimcclass.h`` header

```c++
#ifdef _OPENMP
  // compiled with -fopenmp _OPENMP is defined
  #include <omp.h>
  #define omp_num_threads 2 // max used number_of_threads
#else
  #define omp_get_thread_num() 0
  #define omp_get_max_threads() 1
#endif
```
by default, the number of threads is set to 2 if multi-thread mode is selected. Choose the number you want and re-compile the code in order to make the change effective (this is quite unhandy but I plan to upgrade the code and handle this parameter in a different way very soon, using environmental variable in the makefile).