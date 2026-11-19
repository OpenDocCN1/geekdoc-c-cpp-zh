
![](img/569f825c09fd7a09537e25a7bcf35cf2_428_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_428_1.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_428_2.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_429_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_429_1.png)

Starting with the first two graphs, we note that the partial pressure of gas i drops very rapidly from 1.1 atm to 1 atm. The partial pressure of the adsorbate, j, shows s-curve behavior. Early on, it exits the system with a very low pressure that begins to rise with time. When the adsorbent nears full capacity, the adsorbate “breaks through,” in the exit stream and rises in partial pressure until it matches that in the feed stream. The last two graphs are the change in concentration of the adsorbate on the adsorbent. Notice that the rise is mostly linear until the concentration approaches its limit. This is because we chose a very highly favorable equilibrium and a large rate constant for the adsorption process. While all this behavior is typical, the details are very much a result of our particular choices of parameter values.

To see how the behavior of this system changes with changes in the values of the parameters, it is useful to build a function from the code that we have produced to this point. We will choose to vary the adsorption rate constant and the maximum time and we will wrap the code in a Module and give the function the name ads. The two parameters are named inside the function this way:

```
ads[ka_, tmax_]:=
```

Then we create the Module to wrap all the other parameters and their values along with the names of all the variables that will be use locally in the code:

```
Module[{
 kd = 1/10^5, Cstot = 1/10^9, qf = 1500, q = 1500, Mw = 16, Pfi = 1.1,
 R = 82.05, T = 300, ε = 0.4, V = 2 * 10^6, ρs = 2., As = 1.2 * 10^7
}].
```

Parameter values may also be calculated on the fly, and this is useful if they involve one of the input parameters. In this case they don't, but the point is made.

```
ρgo = MwPfi / RT      ρfi = 0.9MwPfi / RT      ρfj = 0.1MwPfi / RT
```

The differential equations can be treated as a set and we will name it eqs inside the code. When we create the numerical solution, we will name this set as the first term, followed by the initial conditions, the functions for which we are solving and the time domain over which the solution will be determined:

```
res=NDSolve[{eqs,ρi[0]==ρgo,ρj[0]==0,cj[0]==0},{ρi[t],ρj[t],cj[t]},{t,0,tmax}];
```

We will create a set of solutions directly by calling them out of the results from NDSolve. We called the results “res”. Inside res are the three interpolating functions that we want to use. They are inside a set of brackets; the first 1, the second number is the number of the actual function, of which there are three and, then we want the second term of those functions in each case. Therefore, we have:

```
{res[[1,1,2]],res[[1,2,2]],res[[1,3,2]]};
```

Lastly, to observe behavior, we will observe the graphs of these functions. We create one for each, that is one for the pressure of the non-adsorbed gas, another for the pressure of the adsorbed species in the gas phase and the last for the ratio of the actual surface concentration of the adsorbed species to the maximum possible concentration on the surface.

```
{
    Plot[res[[1, 1, 2]] RT/Mw, {t, 0, tmax},
    AxesLabel -> {t (s), Pi (atm)},
    Epilog -> Line[{{0, (ρfi RT)/Mw}, {tmax, (ρfi RT)/Mw}}],
    PlotRange -> {{0, tmax}, {0, (1 ρfi RT)/Mw}},
    PlotStyle -> {Dashed, Hue[0]}],
    Plot[res[[1, 2, 2]] RT/Mw, {t, 0, tmax},
    AxesLabel -> {t (s), Pj (atm)},
    Epilog -> Line[{{0, (ρfj RT)/Mw}, {tmax, (ρfj RT)/Mw}}],
    PlotRange -> {{0, tmax}, {0, (1 ρfj RT)/Mw}},
    PlotStyle -> {Dashed, Hue[0]}],
    Plot[res[[1, 3, 2]]/Cstot, {t, 0, tmax},
    AxesLabel -> {t (s), CCs[t]/Cstot (g/cm^2)},
    Epilog -> Line[{{0, 1}, {tmax, 1}}],
    PlotRange -> {{0, tmax}, {0, 1.1}},
    PlotStyle -> Dashed]
}
```

We also elaborate the graphs for readability. Thus, we add axes labels, horizontal lines for the maximum values of the functions, and we set the plot range rather than having Mathematica choose it. Finally, we end the code with a closed square bracket. This closes the whole of the Module:

```
Module[{..... ....}]
```

This is all shown in the following input cell:

```
ads[ka_, tmax_]:=
Module[
[{kd = 1/10^5, Cstot = 1/10^9, qf = 1500, q = 1500,
Mw = 16, Pfi = 1.1, R = 82.05, T = 300, ε = 0.4,
V = 2 * 10^6, ρs = 2., As = 1.2 * 10^7, b, ρgo, ρfi,
ρfj, ρi, ρj, cj, res},
ρgo = MwPfi / RT;
ρfi = 0.9MwPfi / RT;
ρfj = 0.1MwPfi / RT;
eqs = {ρi'[t] == ρfi qf - ρi[t] q / (ε V),
ρj'[t] == ρfi qf - ρj[t] q / (ε V) -
(1 - ε) ρs As (ka ρj[t] R (Cstot - cj[t]) - kd cj[t]) / ε,
cj'[t] == ka ρj[t] (Cstot - cj[t]) - kd cj[t]} ;
res = NDSolve[{eqs, ρi[0] == ρgo, ρj[0] == 0,
cj[0] == 0}, {ρi[t], ρj[t], cj[t]}, {t, 0, tmax}];
{res[[1, 1, 2]], res[[1, 2, 2]], res[[1, 3, 2]]};
Plot[res[[1, 1, 2]] RT/Mw, {t, 0, tmax},
AxesLabel -> {"t (s)", "Pi (atm)"},
Epilog -> Line[{{0, ρfi RT/Mw}, {tmax, ρfi RT/Mw}}],
PlotRange -> {{0, tmax}, {0, ρfi RT/Mw}}],
PlotStyle -> {Dashed, Hue[0]}].

Plot[res[[1, 2, 2]] RT/Mw, {t, 0, tmax},
AxesLabel -> {"t (s)", "Pj (atm)"},
Epilog -> Line[{{0, ρfj RT/Mw}, {tmax, ρfj RT/Mw}}],
PlotRange -> {{0, tmax}, {0, ρfj RT/Mw}}],
PlotStyle -> {Dashed, Hue[0.6]}].

Plot[res[[1, 3, 2]]/Cstot, {t, 0, tmax},
AxesLabel -> {"t (s)", "CCs[t]/Cstot (g/cm^2)"},
Epilog -> Line[{{0, 1}, {tmax, 1}}],
PlotRange -> {{0, tmax}, {0, 1.1}}],
PlotStyle -> Dashed}]
```

That is the code and we have now created a unique function. We can use this function to produce many different cases and we can learn how this system behaves with variations in parameters. It is as if we can do many different experiments, but they are all simulations. This is the very essence of building learning models. Remember that any or all of the parameters of the system could be made function variables. To use this code, we call the function with the two parameters, ka and tmax specified and hit shift return as we always do. Let's choose ka = 1 and tmax = 500,000 again. This should be similar to the results we generated with ka = 10, but we expect the transitions may be less sharp:

```
ads[1, 500000]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_434_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_434_1.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_434_2.png)

As we expected the change in adsorbate pressure and surface concentration are smoother and the surface equilibrium point is lower, all as it should be. We note that the graph of the pressure of the non-adsorbed gas is not interesting, so let's drop it from the output. Let's also add to the plots the value of ka. We can do that by adding this phrase to the plotting code:

```
PlotLabel -> "= ka" ka
```

For ease of understanding this phrase has been added to the new code for the function ads2:

```
ads2[ka_, max_]:=
Module [{
kd = 1/10^5, Cstot = 1/10^7, qf = 1500, q = 1500,
Mw = 16, Pfi = 1.1, R = 82.05, T = 300, ε = 0.4,
V = 2 * 10^6, ρs = 2., As = 1.2 * 10^7, b, ρgo, ρfi,
ρfj, ρi, ρj, cj, res},
ρgo = MwPfi / RT;
ρfi = 0.9MwPfi / RT;
ρfj = 0.1MwPfi / RT;
eqs = {
ρi'[r] == ρfi qf - ρi[r] q / (ε V),
ρj'[r] == ρfj qf - ρj[r] q / (ε V) -
(1 - ε) ρs As (ka ρj[r] (Cstot - cj[r]) - kd cj[r]) / (ε V),
cj'[r] == ka ρj[r] (Cstot - cj[r]) - kd cj[r] ;
res = NDSolve[{eqs, ρi[0] == ρgo, ρj[0] == 0,
cj[0] == 0}, {ρi[r], ρj[r], cj[r]}, {r, 0, max}];
{res[[1, 1, 2]], res[[1, 2, 2]], res[[1, 3, 2]]};
Plot[res[[1, 2, 2]] RT/Mw, {r, 0, max},
AxesLabel -> {"t (s)", "Pj (atm)"},
Epilog -> Line[{{0, ρfj RT/Mw}, {max, ρfj RT/Mw}}],
PlotRange -> {{0, max}, {0, ρfj RT/Mw}},
PlotStyle -> {Dashed, Hue[0]} ,
```
