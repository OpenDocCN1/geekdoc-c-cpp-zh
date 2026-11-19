
```
∂_t (Ca[t] V[t]) = -kab Ca[t] Cb[t] V[t]
∂_t (Cb[t] V[t]) = - Ca qa
∂_t (Cd[t] V[t]) = + Ca qa
```

If the feed flow rate and concentration of A are constant, then we would find that the changes in the concentrations of B and D are linear in time and with oppositely signed slopes. We use "ss" to designate the steady state, time-dependent concentrations of B and D, here is that simple solution:

```
Clear["Global`*"]

Simplify[DSolve[
 {∂_t (V[t]) == qa,
 ∂_t (Cbss[t] V[t]) == - Ca qa,
 ∂_t (Cdss[t] V[t]) == + Ca qa,
 V[0] == Vo,
 Cbss[0] == Cbo,
 Cdss[0] == Cdo},
 {V[t], Cbss[t], Cdss[t]},
 t]]
```

```
{ { V[t] -> qa t + Vo, Cbss[t] -> (-Ca qa t + Cbo Vo) / (qa t + Vo), Cdss[t] -> (Ca qa t + Cdo Vo) / (qa t + Vo) } }
```

We can write a new Module function that computes and graphs the solutions that we just derived for the steady state.

```
semi[tmax_]:=

Module[{CAf = 1., CAo = 0., CBo = .1, CDo = 0.,
 kab = .1, qA = .001, V = 100},

cbss[t_] := (CBo V - CAf qA t) / (qA t + V);

cdss[t_] := (CAf qA t + CDo V) / (qA t + V);

Plot[{cbss[t], cdss[t]},
 {t, 0, tmax},
 PlotRange -> All,
 PlotStyle -> {{Dashed, Hue[0.6]},
 {Dashed, Hue[0.9]}},
 AxesLabel -> {t, "Ci[t]"},
 PlotLabel -> "Blue=Cb,Purple=Cd"]
]
semi[20000]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_694_0.png)

And now we can compare the steady state to the full analytical solutions that we derived before.

```
Show[semi[20000], analytical[20000]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_695_0.png)

The results show that the steady state solutions (dashed) map well onto the transient solutions for the concentrations of B and D at early time. Beyond approximately 10 000 time units, the steady state concentrations begin to deviate noticeably from the full solutions. This is also the time at which the concentration of A begins to rise above near-zero values. So the usefulness of the steady state solutions is that they allow us to compute the flow rate of reagent A and the time dependence of the systems with very simple equations, but we cannot push such an analysis too far beyond its region of applicability. From the perspective of analysis, the pseudo-steady state is important to us in that it explains the behavior of the more complex and complete model in a very straightforward way and it is much easier mathematically, which is why it was used in the past.

## Numerical analysis of the fed-batch reactor

Instead of seeking an analytical solution, or imposing the pseudo-steady state, we can analyze the system of equations using numerical methods and NDSolve. Here is the code for doing so:

```
CAf = 1.;
CAo = 0;
CBo = .1;
CDo = 0;
kab = .1;
qAf = .001;
tmax = 20000;
Vr = 100;
fbsol1 = NDSolve[
 {CAn'[t] == - CAn[t] CBn[t],
 CBn'[t] == -kab CAn[t] CBn[t],
 CDn'[t] == CAn[t] CBn[t],
 CAn[0] == CAo,
 CBn[0] == CBo,
 CDn[0] == CDo},
 {CAn[t], CBn[t], CDn[t]},
 {t, 0, tmax}];
cAn[t_] := Evaluate[CAn[t] /. fbsol1]
cBn[t_] := Evaluate[CBn[t] /. fbsol1]
cDn[t_] := Evaluate[CDn[t] /. fbsol1]
numerical = Plot[{cAn[t], cBn[t], cDn[t]},
 {t, 0, tmax},
 PlotRange -> All,
 PlotStyle -> {{Dashed, Hue[0.2]}, {Dashed, Hue[0.5]},
 {Dashed, Hue[.8]}},
 AxesLabel -> {t, "Ci[t]"},
 PlotLabel -> "blue=Cb, purple=Cd, green=Ca"
 ]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_697_0.png)

By contrast with the analytical solution, this solution is stable throughout the ranges of times. The two sets of solutions are shown together. It is usually the case that an analytical solution is preferred for its stability over a numerical solution, but that is not the case for this problem.

```
Show[analytical, numerical]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_697_1.png)

## Constant volume batch reactor (CVBR) versus the fed-batch reactor (FBR)

Here is another schematic of a fed-batch reactor with constant volume. The concentration of A and D in the reactor at time zero will be zero; the concentration of B is non-zero initially. As A is introduced into the reactor D will be formed. If the rate of reaction is very fast, as it is in many reactions of inorganic chemicals, such as a precipitation, then the concentration of A will be very small and close to zero until all of B is used. On the other hand, if the kinetics are not nearly instantaneous, as is the case with many reactions of organic molecules, there may be A present shortly after it is admitted, and then that level will go to zero over time as D is formed. This may lead to the addition of A intermittently being preferred.

![](img/569f825c09fd7a09537e25a7bcf35cf2_698_0.png)

Firstly, we can build a model for these kinetics as if they were taking place in a constant volume batch reactor (CVBR). We have second order kinetics for A and B reacting to generate D. The species D reacts along two pathways, the first leads to P by first order kinetics and the second leads to OP by second order kinetics. The reaction to P could be envisioned as a ring-closure reaction, while that to OP is oligomer (chain) formation. Product P would be the preferred product and the other product, OP would not be preferred. We have made this into a Module function with the initial concentrations of A and B, the volume and the final time as the parameters. Outputs include the relevant graphs, as well as the conversion, the selectivities and the yields of P and OP.

```
Clear["Global`*"]

(* CVBR stands for constant volume batch reactor *)
CVBR[Cao_, Cbo_, V_, tf_]:=
Module[{k1 = .01, k2 = 0.02,
k3 = 1},
sln = NDSolve[
{CA'[t] V == -CA[t] CB[t] V,
CB'[t] V == -CA[t] CB[t] V,
CD'[t] V == +k1 CA[t] CB[t] V - k2 CD[t] V - k3 CD[t]^2 V,
CP'[t] V == +k2 CD[t] V,
COP'[t] V == +k3 CD[t]^2 V,
CA[0] == Cao, CB[0] == Cbo, CD[0] == 0., CP[0] == 0.,
COP[0] == 0.},
{CA[t], CB[t], CD[t], CP[t], COP[t]},
{t, 0, tf}];

ca[t_]:=Evaluate[CA[t]/.sln];
cb[t_]:=Evaluate[CB[t]/.sln];
cd[t_]:=Evaluate[CD[t]/.sln];
cp[t_]:=Evaluate[CP[t]/.sln];
cop[t_]:=Evaluate[COP[t]/.sln];

Print["Conversion =", Round[(1 - cb[tf]/Cbo), 0.001]*100, "%"];
Print["Selectivity to D =", Round[(cd[tf]/(cd[tf] + cp[tf] + cop[tf])), 0.0001]*100, "%"];
Print["Selectivity to P =", Round[(cp[tf]/(cd[tf] + cp[tf] + cop[tf])), 0.01]*100, "%"];
Print["Selectivity to OP =", Round[(cop[tf]/(cd[tf]+cp[tf]+cop[tf])),0.01]*100, "%"];
Print["Yield of P =", Round[((1-(ca[tf]/Cao))*(cp[tf]/(cd[tf]+cp[tf]+cop[tf])),0.01]*100, "%"];
Print["Yield of OP =", Round[((1-(ca[tf]/Cao))*(cop[tf]/(cd[tf]+cp[tf]+cop[tf])),0.01]*100, "%"];

Plot[{ca[t]/V, cb[t]/V, cd[t]/V, cp[t]/V, cop[t]/V},
{t, 0, tf}, PlotRange -> All,
PlotStyle -> {Hue[0.1], Hue[0.1], Hue[0.4],
Hue[0.5], {Dashed, Hue[0.6]}},
PlotLabel -> {"ca", Hue[0], "cb", Hue[0.1],
"cd", Hue[0.4], "cp", Hue[0.5], "cop", Hue[0.6]},
AxesLabel -> {"t,sec", "C[t]"}],

Plot[{ca[t]/V, cb[t]/V}, {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Hue[0.1]},
PlotLabel -> {"ca", Hue[0], "cb", Hue[0.1]},
AxesLabel -> {"t,sec", "Ca,b[t]"}],

Plot[{cd[t]/V}, {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Hue[0.4]},
PlotLabel -> {"cd", Hue[0.4]},
AxesLabel -> {"t,sec", "Cd[t]"}],

Plot[{cp[t]/V}, {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Hue[0.5]},
PlotLabel -> {"cp", Hue[0.5]},
AxesLabel -> {"t,sec", "Cp[t]"}],

Plot[{cop[t] V}, {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Dashed, Hue[0.6]},
PlotLabel -> {"cop", Hue[0.6]},
AxesLabel -> {"t,sec", "Nop[t]"}]}
]
```

The first run of this model will be done with the concentrations of A and B fixed at 1 M and the volume at 1000 L. The conversion is 95.2% the yield of P is 38% and of OP its 57%. If P is preferred, then this is not a good result (see below).

```
CVBR[1, 1, 1000, 2000]

Conversion = {95.2%}

Selectivity to D = {0.12%}

Selectivity to P = {40.%}

Selectivity to OP = {60.%}

Yield of P = {38.%}

Yield of OP = {57.%}
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_702_0.png)

Now, let's examine the dilution effect. If we dilute the concentrations of A and B in the feed and in the vessel, and increase the overall volume, then we will be using the same number of moles. Here the conversion is lower, but the yields to P are much better. Remember yield is the product of conversion and selectivity. We also have much less yield loss to OP (see below.)

```
CVBR[1, .1, 10000, 2000]
Conversion = {66.7%}
Selectivity to D = {0.84%}
Selectivity to P = {90.%}
Selectivity to OP = {9.%}
Yield of P = {60.%}
Yield of OP = {6.%}
```
