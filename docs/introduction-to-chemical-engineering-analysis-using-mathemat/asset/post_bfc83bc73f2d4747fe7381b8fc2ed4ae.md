
and for B we have:

\(\partial_t \phi b[\tau] = \frac{ka}{kb C_{A_0}} \phi a[\tau] - \phi b[\tau]^2\)

This makes the equations in complete dimensionless form. The group of constants, \(\frac{k_A}{k_B C_{A_0}}\) that make up the coefficient of the linear term in \(\Phi_A\) are worth looking at in more detail. Recall that \(k_B\) is a second order rate constant with dimensions of vol/ mol/ time, when this is multiplied by initial concentrations, \(C_{A_0}\), the resultant dimensions are 1/time, the same dimensions as that of \(k_A\), which is the other term in the numerator. These are also the dimensions of the product \(C_{A_0} k_B\) seen in the denominator. This makes sense and the overall group is dimensionless. When we provide the relative magnitudes of the rate constants and the initial concentration, then this term can be evaluated. We can solve these equations in their dimensionless concentrations and then compare these results to those obtained from the solutions of the fully dimensional equations and we already have derived. Here are those solutions:

```
Remove[ca, cb, Ca, Cb, Cd, ka, kb, Cao, Cbo, t]
Clear[ka, kB, C_Ao, C_Bo, phiA, phiB, phiAo, phiBo, PhiAo, PhiBo, do, ca, cb, Ca, Cb, Cd, ka, kb, Cao, Cbo, t]
ka=.
kb=.
CAo=.
phiAo=.
phiBo=.
```

```
ndrvrsol3 = FullSimplify[DSolve[
{ phiA'[r] == - ka / (kb CAo) phiA[r] + phiB[r]^2,
phiB'[r] == + ka / (kb CAo) phiA[r] - phiB[r]^2,
phiA[0] == phiAo, phiB[0] == phiBo },
{phiA[r], phiB[r], t}]]
```

```
Φb1[t_]:=Evaluate[φb[r]/.ndrvrsol3[[1, 1]]]
Φa1[t_]:=Evaluate[φa[r]/.ndrvrsol3[[1, 2]]]
Φb2[t_]:=Evaluate[φb[r]/.ndrvrsol3[[2, 1]]]
Φa2[t_]:=Evaluate[φa[r]/.ndrvrsol3[[2, 2]]]
```

```
{{φb[r] → −1/(2kb CAo) (ka + √ka √(ka + 4kb(φao + φbo) CAo)
  Tanh[ArcTanh[(ka + 2kb φbo CAo)/(√ka √(ka + 4kb(φao + φbo) CAo))] − √ka √(ka + 4kb(φao + φbo) CAo)/(2kb CAo)]),
 φa[r] → 1/(2kb CAo) (ka + 2kb(φao + φbo) CAo + √ka √(ka + 4kb(φao + φbo) CAo)
  Tanh[ArcTanh[(ka + 2kb φbo CAo)/(√ka √(ka + 4kb(φao + φbo) CAo))] − √ka √(ka + 4kb(φao + φbo) CAo)/(2kb CAo)]),
 {φb[r] → 1/(2kb CAo) (−ka + √ka √(ka + 4kb(φao + φbo) CAo)
  Tanh[ArcTanh[(ka + 2kb φbo CAo)/(√ka √(ka + 4kb(φao + φbo) CAo))] + √ka √(ka + 4kb(φao + φbo) CAo)/(2kb CAo)]),
 φa[r] → 1/(2kb CAo) (ka + 2kb(φao + φbo) CAo − √ka √(ka + 4kb(φao + φbo) CAo)
  Tanh[ArcTanh[(ka + 2kb φbo CAo)/(√ka √(ka + 4kb(φao + φbo) CAo))] + √ka √(ka + 4kb(φao + φbo) CAo)/(2kb CAo)]}}
```

These are the solutions of the dimensionless equations. Notice that these four solutions contain TangentHyperbolic and ArcTangentHyperbolic functions. That is expected and is consistent with the solutions we derived from the dimensionalized equations. When we plot these solutions, we see that they mimic the dimensionalized solution:

```
ka = 0.01;
kb = 30;
CAo = .001;
φao = 1;
```

```
phi0 = 0;
tmax = 150;
Table[{Φa1[τ], Φa2[τ]}, {τ, 0, kb Ca0 tmax, 1}]
Plot[{Φa1[τ], Φa2[τ]}, {τ, 0, kb Ca0 tmax},
PlotStyle -> Hue[0.6], PlotLabel -> "Φa1, Φa2",
PlotRange -> All]
Table[{Φb1[τ], Φb2[τ]}, {τ, 0, kb Ca0 tmax}]
Plot[{Φb1[τ], Φb2[τ]}, {τ, 0, kb Ca0 tmax},
PlotStyle -> Hue[0.1], PlotLabel -> "Φb1, Φb2"]
Plot[{Φa2[τ], Φb2[τ]}, {τ, 0, kb Ca0 tmax},
PlotStyle -> {Hue[0.6], Hue[0.1]},
PlotLabel -> "Φa2, Φb2", PlotRange -> All]
```

```
{{1.33333, 1.}, (0.982789, 0.740442), (0.731299, 0.624207),
{0.620821, 0.583937}, (0.582849, 0.57127)}}
```

### Φa1, Φa2

![](img/569f825c09fd7a09537e25a7bcf35cf2_537_0.png)

```
{{-0.333333, 2.891205793294679 × 10⁻¹⁷}, (0.017211, 0.259558), (0.268701, 0.375793),
{0.379179, 0.416063}, (0.417151, 0.42873)}}
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_538_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_538_1.png)

It is again obvious after plotting the solutions that the second set is the set that is physically realistic.

Though the shapes of the solutions look the same as the solutions derived originally, we can plot them in the following way to be sure. We compare the dimensional solutions to the non-dimensionalized solutions directly. We will convert those dimensionalized solutions to their non-dimensionalized forms. To do this we will convert ca2[t] and cb2[t] to $\Phi a[\tau]$ and $\Phi b[\tau]$ by dividing by Cao. We will compute the value of this function at 15 points from 0 to 150 in steps of ten. Then we will compute the corresponding dimensionless times from the product $k_B C_{A_0} t$ also from 0 to 150 in steps of ten. Then we merge the two dimensionless concentrations with the dimensionless times to create a set of points. Once we have done this for both Ca and Cb, we can overlay these points on the continuous plots of $\Phi a[\tau]$ and $\Phi b[\tau]$. Here it is:

```
ka = 0.01;
kb = 30;
Cao = C_Ao = 0.001;
Cbo = 0;
φao = 1;
φbo = 0;
ca2[t_] := 1/(2kb) (ka + 2(Cao + Cbo)kb -
    Sqrt[ka] Sqrt[ka + 4(Cao + Cbo)kb] *
    Tanh[1/2 Sqrt[ka] Sqrt[ka + 4(Cao + Cbo)kb] t +
      ArcTanh[(ka + 2Cbo kb)/(Sqrt[ka] Sqrt[ka + 4(Cao + Cbo)kb])]])
cb2[t_] := 1/(2kb) (-ka + Sqrt[ka] Sqrt[ka + 4(Cao + Cbo)kb] *
    Tanh[1/2 Sqrt[ka] Sqrt[ka + 4(Cao + Cbo)kb] t +
      ArcTanh[(ka + 2Cbo kb)/(Sqrt[ka] Sqrt[ka + 4(Cao + Cbo)kb])]])
Φb2[t_] := + 1/(2kb C_Ao)
(-ka + √ka √(ka + 4kb(φa₀ + φb₀) C_{Ao})
 Tanh[ArcTanh[(ka + 2kb φb₀ C_{Ao})/(√ka √(ka + 4kb(φa₀ + φb₀) C_{Ao}))] +
  (√ka √(ka + 4kb(φa₀ + φb₀) C_{Ao}))/(2kb C_{Ao})])
```

```
Φa2[t_] := 1/(2kb C_{Ao})
(ka + 2kb(φa₀ + φb₀) C_{Ao} −
 √ka √(ka + 4kb(φa₀ + φb₀) C_{Ao})
 Tanh[ArcTanh[(ka + 2kb φb₀ C_{Ao})/(√ka √(ka + 4kb(φa₀ + φb₀) C_{Ao}))] +
  (√ka √(ka + 4kb(φa₀ + φb₀) C_{Ao}))/(2kb C_{Ao})])
```

```
a = Plot[{Φa2[τ]}, {τ, 0, 150 k_B C_{Ao}},
AxesLabel -> {τ, "Φa"}];
```

```
b = Plot[{Φb2[τ]}, {τ, 0, 150 k_B C_{Ao}},
AxesLabel -> {τ, "Φb"}, PlotStyle -> Hue[0.8]];
```

```
cnca = Table[ca2[t] / C_{Ao}, {t, 0, 150, 10}];
```

```
tao = Table[k_B C_{Ao} t, {t, 0, 150, 10}];
```

```
Transpose[Partition[Join[%, %%], Length[tao]]];
capl = ListPlot[%, PlotRange -> All,
PlotStyle -> Hue[0.3]];
```

```
cncb = Table[cb2[t] / C_{Ao}, {t, 0, 150, 10}];
```

```
tao = Table[k_B C_{Ao} t, {t, 0, 150, 10}];
```

```
Transpose[Partition[Join[%, %%], Length[tao]]];
cbpl = ListPlot[%, PlotRange -> All,
PlotStyle -> Hue[0.1]];
Show[{a, capl}, PlotRange -> All]
Show[{b, cbpl}, PlotRange -> All]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_541_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_541_1.png)

It is obvious that the two sets of solutions are in agreement. The lesson in this is that when we develop symbolic solutions, although they may appear to be the same, it is important to reduce those solutions to numbers and to be sure that they are.

## Complex reactions

### Series

Reactions rarely take place in isolation of other reactions. Reversibility is one example of the simultaneity of reaction chemistries. Another is that which arises when a reaction is immediately proceeded by another reaction. When reactions occur in series, they are also referred to as being consecutive. Consider:

A → B → D

If each of these proceed via a first-order rate process, then this can be analyzed readily. Higher order reaction rates follow the same analysis, but they require a bit more mathematical effort. We can begin by writing the key material balance equations:

\frac{dC_A}{dt} = - k_A C_A

\frac{dC_B}{dt} = k_A C_A - k_B C_B

\frac{dC_D}{dt} = k_B C_B

We can see that the first of these equations can be integrated immediately, to give:

C_a = C_{ao} exp(-k_a t)

This can be substituted into the second equation and the integration can be done for the concentration of B. Subsequently, we substitute this into the equation for the rate of change of D and integrate once more for the full solution. Alternatively, we can let the DSolve algorithm do for us all at once:

```
Clear[cA, cB, ka, kb, cAo, cBo, cDo]
Simplify[
DSolve[
```
