
is critical to making the measurements accurate and precise. It also makes it possible to use only a small volume of the dye, which is important so that the steady state is maintained with respect to volume. Finally, small volume, high concentration injections can be done fast.

How can we model such a problem? To do the analysis we need to introduce and become comfortable with two new functions: the Dirac Delta function and the UnitStep (or Heaviside) function. The Dirac Delta function is infinitely intense and infinitesimally narrow – like a pulse of laser light. We can imagine arising in the following way. We begin by considering a pulse that is quite broad, such as the function that is plotted below:

```
f[t_] = \frac{1}{\theta \pi} \text{Exp} \left[ - \left( \frac{t}{\theta} \right)^2 \right]

\theta = 2;

Plot[Sqrt[1/(\theta \text{Pi})]Exp[-(t/\theta)^2], {t, -5, 5},

PlotRange -> All]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_297_0.png)

We can sharpen this function in time by decreasing the value of the “time constant” $\theta$, as shown below in the three graphs:

```
Clear[θ, f, a]

f[θ_, t_] := N[Sqrt[1/(π θ)] Exp[-(t/θ)^2]]
```

```
θ = {1., .5, .1};
a = Table[
 Plot[f[θ, t], {t, -2, 2},
  PlotRange -> All,
  PlotStyle -> Hue[2n + .1],
  AxesLabel -> {t, "f[t]"}
 ][[n]],
 {n, 1, Length[θ]}];
Grid[{a}]
Show[a]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_298_0.png)

As θ decreases and as the function sharpens, more of the values of this function become zero in the range from -∞ to +∞.

```
Clear[θ, f, a]
f[θ_, t_] := N[Sqrt[1/(θ Pi)] Exp[-(t/θ)^2]]
θ = {.1, .05, .01};
a = Table[
 Plot[f[θ, t], {t, -2, 2},
  PlotRange -> All,
  PlotStyle -> Hue[2n + 1],
  AxesLabel -> {t, "f[t]"}
 ][[n]],
 {n, 1, Length[θ]}];
Grid[{a}]
Show[a]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_299_0.png)

As we decrease the time constant, the function becomes more intense in and around the t = 0. Doing this in the limit of θ -> 0 transforms this into the infinitely intense pulse of infinitely short time duration. We can use this Dirac Delta function, once we know more about its properties and how it is implemented in Mathematica.

If we begin with a simple Table function, we see that if we ask for "i" in the interval from -5 to 5, we get a simple vector of those integers back:

```
Clear[t, x]
Table[t, {t, -2, 2}]
```

{-2, -1, 0, 1, 2}

Taking f[t] over the same interval leads to the vector of elements each one of which is f[t] evaluated at the integer:

```
Clear[t, x, f]
```

```
Table[f[t], {t, -2, 2}]
```

{f[-2], f[-1], f[0], f[1], f[2]}

When we let f[t] be the distribution function and use a small value of θ ~ 0.1, then

```
f[t_]:=Sqrt[1/(0.01 Pi)]Exp[-(t/(0.1))^2]
```

```
Table[f[t], {t, -2, 2}]
```

{1.0805187371933992 x 10^-173,
 2.0988281156772085 x 10^-43,
 5.6419,
 2.0988281156772085 x 10^-43,
 1.0805187371933992 x 10^-173}

We see that the values of f[t] are close to zero for each value of t tested, except at t = 0.
Next, look at what happens when we use the DiracDelta[t] over the same range of t values.
The values of DiracDelta[t] are identically zero, except at t = 0, where the result DiracDelta[0.] is formally left unevaluated:

```
Table[N[DiracDelta[t]], {t, -2, 2, 1}]
```

{0., 0., DiracDelta[0.], 0., 0.}

The only element that is non-zero is that which falls at the point t = 0, this is because at every other point the DiracDelta function is identically zero by definition. This is the consequence of being infinitely intense and infinitely short in duration. We can display the position of this pulse by placing another integer in the argument of the DiracDelta as follows:

```
Table[N[DiracDelta[t - 5]], {t, -5, 5}]
```

{0., 0., 0., 0., 0., 0., 0., 0., 0., 0., DiracDelta[0.]}

In this case the non-zero value of the function has been pushed to the positive extremum of this interval on t. If we integrate the product of the dye mass, m_dye and the DiracDelta, we obtain this:

```
Clear[t, m_dye]
```

```
Integrate[DiracDelta[t] m_dye, {t, -5, 5}]
```

m_dye

The integration returns just m_dye when integrated over time. Now, we can use this technique to find how the concentration of dye changes as a function of time in well-stirred vessel. We need to write and integrate the component balance on the dye to have the answer, since the volume of the tank is assumed not to change with time. We will use the following equation for the rate of change of the dye mass:

```
\frac{dc_{dye}[t]}{dt} = \frac{m_{dye} DiracDelta[t] - c_{dye}[t] qex}{V}
```

Notice how we used the DiracDelta in the balance, it has the dimensions of inverse time. [This is because the integral of the DiracDelta function over time from negative infinity to positive infinity is 1 and unity is dimensionless. Therefore, the DiracDelta function has dimensions of inverse time in this case.] At time t = 0, theoretically, all the mass of the dye is injected and it is done "instantaneously." At all other times, the term for dye mass input is identically zero. We can integrate this analytically:

```
Clear[qex, t, r, t0, V, cdye]
```

```
Simplify[
 DSolve[
  {cdye'[t] == (m_dye DiracDelta[t] - cdye[t] qex)/V,
   cdye[t0] == 0}, cdye[t], t
 ]
]
```

{{cdye[t] -> \frac{e^{-\frac{qex t}{V}}(HeavisideTheta[t] - HeavisideTheta[t0]) m_{dye}}{V}}}

We find that the integration looks like an exponential decay except that we now have a new function that has appeared – the HeavisideTheta function. The indefinite integral of the DiracDelta function is the HeavisideTheta function and it is dimensionless. To see how the HeavisideTheta function behaves in time, we can plot it:

```
Plot[HeavisideTheta[t], {t, -5, 5},
 AxesLabel -> {t, "Heaviside[t]"}, PlotStyle -> Hue[0]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_302_0.png)

The Heaviside step function is everywhere zero until it comes to t = 0 and then it goes to a value of unity that it maintains ad infinitum. We can rewrite the solution as a function of time:

```
Clear[qex, t, t0, V, cdye, m]
```

```
cdye[t_] := (m_dye/V) Exp[-qex t/V] (HeavisideTheta[t] - HeavisideTheta[t0])
```

```
m_dye = 10;
qex = 1;
V = 100;
t0 = -5;
```

```
pl1 = Plot[cdye[t], {t, -100, 500],
 AxesLabel -> {t, "cdye[t]"}, PlotStyle -> Hue[0.8]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_303_0.png)

Here the pulse is injected at time "zero", the concentration instantaneously jumps discontinuously to a magnitude of 0.1 and then begins to descend exponentially as a function of time. This is the characteristic curve we should see if the unit is well-mixed.

To make this result more general we can non-dimensionalize both of the axes i.e. concentration and time. The concentration of dye can be referenced to the maximum concentration at time zero, cdye[0]. But what of the time axis? How shall we non-dimensionalize this? We will use the "holding time" as the reference time. The holding time is the time required for a volume of liquid equal to the volume of the unit to pass entirely through the unit. The holding time is the ratio of the volume to the volume flow rate i.e. \(\tau = \frac{V}{q_{ex}}\). We can remake the graph in non-dimensional form:

```
m_dye = 10;
qex = 1;
V = 100;
tro = -1;
tau = V/qex;
```

```
cdye[0] = 1;

ndcdye[tr_] := E^(-tr) (UnitStep[tr] - UnitStep[tro])

Plot[
 ndcdye[tr],
 {tr, -1, 5},
 AxesLabel -> {"tr", "n.d.cdye[tr]"},
 PlotStyle -> Hue[0.4]
]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_304_0.png)

The time axis is the “reduced” time, which is the ratio of real time to the holding time, \(t_r = \frac{t}{\tau}\), and the y-axis is the non-dimensionalized dye concentration. If we were to plot the experimental change in non-dimensionalized concentration versus reduced time, it should fall very near this curve. The extent to which the real system deviates, is a measure of the degree to which the system veers from the ideally “well-mixed” limit.

## Mixing

Consider the following case. In this experiment everything is the same as in the last one, except that there are two well-mixed tanks rather than one. The same overall flow, qex, is di-
