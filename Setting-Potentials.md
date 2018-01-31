Here it is explained how to add or modify a potential. The procedure is the same both in the case of a one-particle potential or a interaction term. Lets suppose we want to add a time-independent potential term called ``mexicanhat``.  Lets go through the steps needed to implement it:

1) Add the function prototype to the header ``potential.h``. It must take as arguments the parameters entering the potential as type ``double*`` and the position of the particle as remaining ``double`` variable (in the case of a two-particles interaction potential, there will be just two of them).
   ```c++
   // this is a part of potential.h
   double V1nopotential(double*,double);
   double V1harmonic(double*,double);
   double V1mexicanhat(double*,double); // here the new potential
   ```
2) Define the function in the library ``potential.cc``, just below the other. Notice that in this version there is a maximum number of parameters that can be set in the ``PIMCParams`` structure (now it is set to 9).
   ```c++
   // this is a part of potential.cc
   double V1nopotential(double*, double){
      return 0.;
   }
   
   double V1harmonic(double* par, double x){
      return par[0]*(x-par[1])*(x-par[1]);
   }

   double V1mexicanhat(double* par, double x){
      return par[0]*(x**2-par[1])**2
   }
   ```
