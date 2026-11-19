B, be equal to a constant for all times. The other concentrations will be zero. Here is how we express that:

```
Ca[0,t]===Cao
Cb[0,t]===Cbo
Cd[0,t]===0...
```

The first part of this problem is to write the set of component equations, the initial conditions, and the boundary conditions, including the kinetics. Call this set **eqns**. Next write out the set of variables that will be solved for calling it these **vars**.

```
eqns = { component equations, initial conditions, boundary conditions },
vars = { Ci[z,t],...}
```

We make a vertical list of parameter names, and values, and then we use NDSolve with the set of equations and variables as follows:

```
solns = NDSolve[eqns, vars, {t,0,tmax},{z,0,zmax}]
```

We know that NDSolve does the numerical integration and then it automatically fits a set of polynomials to the numerical values of each variable at each grid point in time and position and the output is an interpolation function. Per the usual we will assign these interpolation functions to function names and patterns. We will solve numerically and then plot the concentrations for A, D, and E in z and t. Since this is unlike the other problems we have done to this point, we will present it in a highly interactive, step-by-step fashion. Putting these pieces together into a Module or package, only makes sense to do once the computation and the implemented code are understood. Here is the code we have just described. We will let the results for each step flow to output so that we can see how this works in detail:

```
Clear[ca, cb, cd, ce, q, A, k1, k2, cao, cbo, cdo,
ceo, tmax, zmax, q, cA, cB, cD, cE, vz]
eqns = { vz == q/A,
D[ca[z, r, t]] ==
-vz*D[ca[z, r, t], z] == -k1*ca[z, r]*cb[z, t],
D[cb[z, r, t], r] ==
-vz*D[cb[z, r, t], z] == -k1*cb[z, r]*cb[z, r],
```