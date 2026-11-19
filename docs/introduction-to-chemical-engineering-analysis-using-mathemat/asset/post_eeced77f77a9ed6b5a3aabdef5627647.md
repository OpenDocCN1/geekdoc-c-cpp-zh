
```
ViewPoint->{-1, -2, 2},
PlotRange -> {{0, zmax}, {0, tmax}, {0, 1}},
PlotPoints->20, PlotRange -> All,
Ticks -> {Automatic, Automatic, {0, 0.5, 1}}];
```

```
b = Plot3D[cB[z, t], {z, 0, zmax}, {t, 0, tmax},
AxesLabel->{"z", "t", "cB"},
ViewPoint->{-1, -2, 2},
PlotRange -> {{0, zmax}, {0, tmax}, {0, 1}},
PlotPoints->20, PlotRange -> All,
Ticks -> {Automatic, Automatic, {0, 0.5, 1}}];
```

```
d = Plot3D[cD[z, t], {z, 0, zmax}, {t, 0, tmax},
AxesLabel->{"z", "t", "cD"},
PlotRange -> {{0, zmax}, {0, tmax}, {0, 1}},
PlotPoints->20, PlotRange -> All,
Ticks -> {Automatic, Automatic, {0, .5, 1}}];
```

```
e = Plot3D[cE[z, t], {z, 0, zmax}, {t, 0, tmax},
AxesLabel->{"z", "t", "cE"},
PlotRange -> {{0, zmax}, {0, tmax}, {0, 1}},
PlotPoints->20, PlotRange -> All,
Ticks -> {Automatic, Automatic, {0, .5, 1}}];
```

```
Show[GraphicsGrid[{{a, b}, {d, e}}]]
```

```
{{ca[z, t] -> InterpolatingFunction [] [z, t],
cb[z, t] -> InterpolatingFunction [] [z, t],
cd[z, t] -> InterpolatingFunction [] [z, t],
ce[z, t] -> InterpolatingFunction [] [z, t]}}
```

Interestingly, the results are about the same, except that the instabilities are evident at short times. The functions for concentrations of A, B, and D smooth out, but the function for E does not. We can see this even more clearly by creating two-dimensional plots of the concentration of E along the z-axis at different times. We do this by using the Table function to first create the functions for E at different times, and then again to create the separate and combined plots.

```
Table[cE[z, t], {t, {100, 500, 100}}]
{InterpolatingFunction [ ] [z, 100],
InterpolatingFunction [ ] [z, 200],
InterpolatingFunction [ ] [z, 300],
InterpolatingFunction [ ] [z, 400],
InterpolatingFunction [ ] [z, 500]}
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_821_0.png)

```
Table[Plot[cE[z, t], {z, 0, 100},
AxesLabel -> {z, {"cE(z)"}}, {t, 100, 500, 100}]
Show[%]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_822_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_822_1.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_822_2.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_822_3.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_822_4.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_822_5.png)

All-in-all the series network in a transient PFR appears to follow the trends that we would expect in evolving to the steady state condition. The time to reach the steady state is a function of the rate constants, the inlet concentrations, and the holding time, i.e. of the volume flow rate and reactor volume.

## Conclusion

This chapter has been devoted to continuous reactors and their analyses. We have moved from the fed-batch system to the powerful idealizations of the CSTR and PFR. Pseudo-steady states and steady states have been covered as well as chemical equilibrium. We must remember that the steady state condition can be far from the equilibrium condition, and the two time independent situations must not be confused. The time dependent CSTR and PFR are interesting problems, but they are less often used than the steady state solutions.

We have seen how the kinetics fit into a reactor equation as a constitutive relationship. Flow and reaction come together in these systems to effect the rate of accumulation. Hence when one refers to the “rate” we must be careful to be specific about the reactor – if it is a batch reactor, then rate means the chemical rate. If the reactor is a transient CSTR or PFR, then the rate of change of the concentration at the exit of the reactor is not the chemical rate alone. Mixing effects are important and we have seen how to begin to account for the fluid mechanics in a reactor through the empirical measure of the r.t.d. The r.t.d. does affect the outcome from the reactor, but the sensitivity to the r.t.d. depends upon the kinetics and their functional form.

Finally, we have taken our Mathematica skills up another level by writing not just Module functions, but actual Packages. By writing Packages in the Global context we implement them immediately. We can, however, write and save packages to another context and then call them from our own library as we need them, either as stand alone computations, or as imbedded functions in another package.

## Additional examples

The following are exercises and examples that have been used with honors students and that seem to be both interesting and challenging. In many cases just the rudimentary coded solution is given. From this one can build much more sophisticated code and in many cases create Module functions that can be used repeatedly with different parameter values. Note: all of these separate problems were run as if the Kernel had been restarted with each computation. Running sequentially without adding statements to clear variables will result in incorrect output.

### Another look at the level-controlled tank

The filling or draining of a tank is a relatively simple situation to model. If the tank has both input and output then it is a combination of the two previous cases and the differential equation for the rate of change of the level in the tank is as follows:

$$\partial_t h[t] = - \frac{(qf - q)}{A}$$

When the input flow rate is equal to the output flow rate, the system is at steady state and the level remains constant since $\frac{dh[t]}{dt} = 0$.

A tank could be operated in such a way that the inlet was always equal to the outlet when the two were at their designed magnitudes. So if q* were the designed flow rate in a CSTR for example, then the system could be maintained at some specific design level h* and design volume V*. As long as the inlet or outlet rates did not change, the system would remain at this condition. From our study of kinetics, we know that maintaining V* a constant would be desirable in order to keep the holding time, $\tau = V*/q$, constant, and to remain at the design level of production.

### Perturbation of the inlet flow rate & control

Suppose that the inlet flow rate was mostly a constant, but from time to time it suffered an upset. The upset would either increase the inlet flow, or decrease it. If this were to occur, then the level in the tank would either increase or decrease, unless there was some attempt made to change the outlet flow rate. A simple control algorithm would be one in which the exit flow rate is adjusted automatically when there is an upset, either above or below, the design flow rate. To do this analysis we need to specify the upset and the system's response to it.

Let the upset be some additional flow rate over, or below the design value. Stated in simple mathematical terms:

$$qf = q^* + qp$$

where q* is the designed magnitude and qp is either a positive or negative perturbation. We will say more about the upset flow rate momentarily, but first we shall describe the controlled outlet flow rate. The outlet flow rate is typically at the setpoint, q*, until the upset qp takes place. At that point the flow rate must be adjusted to compensate for the change in the inlet flow rate. We describe this by setting the adjusted flow rate equal to the set point plus a new flow with a rate that is proportional to the difference between the set point level, h*, and the actual level at that time h[t]:

$$q = q^* - K (h^* - h[t])$$

Clearly, for this to be dimensionally consistent, the proportionality constant must have dimensions of area per time so that its product with h*- h(t) is in dimensions of volume per time. Putting all this together, during the upset the system responds transiently, that is it goes away from steady state. The governing equation is:

$$\partial_t h[t] = \frac{(q^* + q_p) - (q^* - K(h^* - h[t]))}{A}$$
$$\partial_t h[t] = \frac{(q_p) + K(h^* - h[t]))}{A}$$

This equation is the one that must be integrated and to do so we must know how the upset behaves in time. Before the upset from t=0 until some time just below t1, qp is zero and h* = h[t]:

$$0 < t < t1 \quad \partial_t h[t] = \frac{(0) + K(h^* - h[t]))}{A} = 0 \implies h* = h[t]$$

The upset begins at time t1, and it instantaneously rises to a value of qp. The upset stays at the level qp from t1 until a time just less than t2. At t2 it falls instantaneously back to zero. This kind of function is called a Unit Step. For the sake of making a graph of this type of disturbance, we plot the UnitStep function and 1 - UnitStep function using the parameters 1 and 6 in order to have a pulse of unit height that is five time-units wide:

```
a = Plot[UnitStep[x - 1], {x, -3, 6}]
b = Plot[1 - UnitStep[x - 6], {x, 1, 10}]
```
