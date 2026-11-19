code in a Module and give the function the name ads. The two parameters are named inside the function this way:

```
ads[ka_tmax_]:=
```

Then we create the Module to wrap all the other parameters and their values along with the names of all the variables that will be use locally in the code:

```
Module[{
 kd = 1/10^5, Cstot = 1/10^9, qf = 1500, q = 1500, Mw = 16, Pfi = 1.1,
 R = 82.05, T = 300, ε = 0.4, V = 2 10^6, ρs = 2., As = 1.2 10^7
}].
```

Parameter values may also be calculated on the fly, and this is useful if they involve one of the input parameters. In this case they don't, but the point is made.

```
ρgo = MwPfi / RT      ρfi = 0.9MwPfi / RT      ρfj = 0.1MwPfj / RT
```

The differential equations can be treated as a set and we will name it eqs inside the code. When we create the numerical solution, we will name this set as the first term, followed by the initial conditions, the functions for which we are solving and the time domain over which the solution will be determined:

```
res=NDSolve[{eqs,ρi(0)=ρgo,ρj(0)=0,cj(0)=0},{ρi(t),ρj(t),cj(t)},{t,0,tmax}];
```

We will create a set of solutions directly by calling them out of the results from NDSolve. We called the results “res”. Inside res are the three interpolating functions that we want to use. They are inside a set of brackets; the first 1, the second number is the number of the actual function, of which there are three and, then we want the second term of those functions in each case. Therefore, we have:

```
{res[[1,1,2]],res[[1,2,2]],res[[1,3,2]]};
```

Lastly, to observe behavior, we will observe the graphs of these functions. We create one for each, that is one for the pressure of the non-adsorbed gas, another for the pressure of the adsorbed species in the gas phase and the last for the ratio of the actual surface concentration of the adsorbed species to the maximum possible concentration on the surface.