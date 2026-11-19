
```
PlotLabel -> "Uncontrolled",
AxesLabel -> {t, {"h [t]"}}
{{{h[t] -> InterpolatingFunction[<>][t]}}}
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_834_0.png)

The plot tells the story. The inlet flow is so much smaller than the outlet that there is a linear decrease in the level in the unit until it goes zero. As we knew it would, the tank simply empties. We can repeat this with inclusion of the PID control expression to see the results:

- qf = 1;
- qo = 5;
- Kp = .01;
- Ki = 0.005;
- Kd = 0.1;
- h* = 20;
- A = 1;
- tmax = 50;

```
a =
NDSolve[
{h'[t] == qf/A - qo/A (Kp (h* - h[t]) - Ki ∫_0^t (h* - h[t]) dt -
Kd (h* - h[t])), h[0] == 100}, h[t],
{t, 0, tmax}];
Plot[Evaluate[h[t]/.a], {t, 0, tmax},
PlotRange -> {{0, tmax}, {0, 100}},
Epilog -> Line[{{0, h*}, {tmax, h*}}],
PlotLabel -> "PID Controlled",
AxesLabel -> {"t", "h[t]"}]]
{{h[t] -> InterpolatingFunction[<>][t]}}
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_835_0.png)

This result is quite different, and it displays the PID function's effect. It smoothly and rapidly adjusts the exit flow rate so that the level in the tank comes to the design level of 20 and remains there. Even though the initial condition has the level in the tank at the outset of the process as being larger than the set point level, this function brings the level down. How rapidly this system approaches the set point level and the steady state depends on the magnitude of the PID constants.

One more example of this control paradigm is to consider the input as fluxional with PID control of the output. A Cosine function can be used to express the input flow rate:

$$\frac{q_0(1 + \alpha \cos[\beta t])}{A}$$

The output flow rate can be given by Torricelli's law:

$$\frac{1}{A} \sqrt{2} \text{Aoo} \ b \sqrt{g} \sqrt{hx[r]}$$

and this can be modulated by the PID function, as if there were a controller on a valve that would vary, Aoo, the orifice area:

$$\frac{1}{A} \sqrt{2} \text{Aoo} \ b \sqrt{g} \sqrt{hx[r]} \left( 1 + \text{Kp}(hx[r] - \text{hd}) - \text{Ki} \int_0^t (\text{hd} - hx[r]) \, dt - \text{Kd} hx'[r] \right)$$

```
Clear[α, β, g, q, qo, b, Ao, A, h, K, hd, Aoo, r]

Ao=.
r = 2;
hd = 3.5;
A = N[π r^2];
Aoo = 0.01 A;
b = 1;
g = 9.80;
qo = 1;
α = .25;
β = .05;
```

```
Kp = .0;
Ki = 0.0;
Kd = 0.0;
tmax = 2000;
solns =
NDSolve[
{hx'[t] == (qo(1 + α Cos[t β])) / A -
1/A Sqrt[2] Aoo b Sqrt[g] Sqrt[hx[t]]
(1 + Kp(hx[t] - hd) - Ki ∫_0^t (hd - hx[t]) dt -
Kd hx'[t]), hx[0] == 0}, hx[t], {t, 0, tmax}];
fns[t_] := Evaluate[hx[t]/.solns];
pluc = Plot[fns[t], {t, 0, tmax}, PlotRange -> All,
AxesLabel -> {t, "h[t]"}]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_837_0.png)

We repeat the calculation with the PID constants all set to 0.1:

```
Clear[α, β, g, q, qo, b, Ao, A, h, K, hd, Aoo, r]
Ao=.
r = 2;
hd = 3.5;
A = N[π r^2];
Aoo = 0.01 A;

b = 1;
g = 9.80;
qo = 1;
α = .25;
β = .05;
Kp = .1;
Ki = 0.1;
Kd = 0.1;
tmax = 2000;
solns =

NDSolve[
{hx'[r] == (qo(1 + α Cos[r β])) / A -
1/A Sqrt[2] Aoo b Sqrt[g] Sqrt[hx[r]]
(1 + Kp(hx[r] - hd) - Ki ∫_0^r (hd - hx[r]) dr -
Kd hx'[r]), hx[0] == 0}, hx[r], {r, 0, tmax}];

fns2[r_] := Evaluate[hx[r]/.solns]
plc = Plot[fns2[r], {r, 0, tmax}, PlotRange -> All,
PlotStyle -> Hue[0.1], AxesLabel -> {t, "h[t]"}]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_839_0.png)

The difference in the degree of “ripple” in the level is quite evident. To make that very clear, we show the two results together:

```
Show[pluc, plc]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_839_1.png)

Finally, if the PID constants are increased by a factor of ten, the results become even more dramatically constant, or flat after a brief period of time.

```
Clear[α, β, g, q, qo, b, Ao, A, h, K, hd, Aoo, r]

Ao=.

r = 2;
hd = 3.5;
A = N[r^2];
Aoo = 0.01 A;

b = 1;
g = 9.80;
qo = 1;
α = .25;
β = .05;
Kp = 1;
Ki = 1;
Kd = 1;
tmax = 2000;
solns =
NDSolve[
{hx'[r] == qo(1 + α Cos[r β]) / A -
1/A Sqrt[2] Aoo b Sqrt[g] Sqrt[hx[r]]
(1 + Kp(hx[r] - hd)) - Ki ∫_0^r (hd - hx[r]) dr -
Kd hx'[r], hx[0] == 0}, hx[r], {r, 0, tmax}];
fns2[r_] := Evaluate[hx[r]/.solns]
```

```
plc2 = Plot[fns2[t], {t, 0, tmax}, PlotRange -> All,
PlotStyle -> Hue[0.1], AxesLabel -> {t, "h[t]"}]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_841_0.png)

## General model for titration of a strong acid with a strong base

There are a number of classic problems in ionic equilibria (see Ionic Equilibrium: Solubility and pH Calculations, James N. Butler and David R. Cogley) that are easily solved using Mathematica. One of these is the titration of a strong base with a strong acid to the equivalence point. The equivalence occurs when the number of moles of acid is equal to the number of moles of base. Consider the neutralization of NaOH by HCl:

HCl + NaOH <=> HOH + NaCl

In this case a volume of acid, Va, with concentration Ca is added to a volume of base, Vb, with a concentration of Cb, we want to know how the pH changes in solution as a function of the incremental volume of acid added to the volume of base.

The usual way to do this is to assemble the simultaneous equations for mass, the charge balances for the ions and the ionic equilibrium of water, which includes the concentration of hydrogen that we seek. Then in many cases simplifying assumptions are made in the regions of low and high pH that lead to approximate solutions. We will seek exact solutions across the whole of the range.

After all the acid has been added to the base, at the equivalence point the following will be the case:

### Mass (Mole) Balance on Acid:

```
C_{Cl^-} \cdot (V_a + V_b) = C_a \cdot V_a
C_{Cl^-} = \frac{C_a V_a}{(V_a + V_b)}
```

### Mass (Mole) Balance on Base:

```
C_{Na^+} \cdot (V_a + V_b) = C_b \cdot V_b
C_{Na^+} = \frac{C_b V_b}{(V_a + V_b)}
```

where C_a and C_b are the analytical concentrations of the acid and base.

The concentration equilibrium constant for water provides:

### Water Equilibrium:

```
C_{H^+} C_{OH^-} = K_w = 10^{-14}
C_{OH^-} = \frac{10^{-14}}{C_{H^+}}
```

which is a good approximation if the ionic strength of the solution is not too high and if the temperature is near ambient.

At the equivalence point, and all along the process, there must be charge neutrality among the ions meaning the protons, sodium ions, hydroxyls and chlorides:

### Charge Balance:

```
(C_{Na^+} + C_{H^+}) \cdot (V_a + V_b) = (C_{Cl^-} + C_{OH^-}) \cdot (V_a + V_b)
(C_{Na^+} + C_{H^+}) = (C_{Cl^-} + C_{OH^-})
```

We ideally want a solution for C_{H^+} that is expressed as the volume of acid added to solution. That means we can go back to the charge balance, make the substitutions for each ion concentration and then solve for the concentration of protons:

```
(C_{Na^+} + C_{H^+}) = (C_{Cl^-} + C_{OH^-})
\frac{C_b V_b}{(V_a + V_b)} + C_{H^+} = \frac{C_a V_a}{(V_a + V_b)} + \frac{10^{-14}}{C_{H^+}}
```

Usually this equation is simplified to the low pH and high pH regions. At low pH the concentration of protons is large. Hence the equation can be simplified to:

### Low pH:

```
C_{H^+} = \frac{C_a V_a}{(V_a + V_b)} - \frac{C_b V_b}{(V_a + V_b)}
```

And at High pH the concentration of protons is small, therefore we find:

### High pH:

```
\frac{C_b V_b}{(V_a + V_b)} = \frac{C_a V_a}{(V_a + V_b)} + \frac{10^{-14}}{C_{H^+}}
\left( \frac{C_b V_b}{(V_a + V_b)} - \frac{C_a V_a}{(V_a + V_b)} \right) = \frac{10^{-14}}{C_{H^+}}
C_{H^+} = \frac{10^{-14} (V_a + V_b)}{C_b V_b - C_a V_a}
```

We can plot both of these equations to see how they behave and what they predict. Remember, in this computation, we are simulating the addition of base to acid, hence \(V_b\) is the independent variable.

```
CHL[Vb_]:= C_a \frac{V_a}{V_a + V_b} - C_b \frac{V_b}{V_a + V_b}
CHH[Vb_]:= \frac{10^{-14} (V_a + V_b)}{(C_b V_b - C_a V_a)}
V_a = 50;
C_a = 0.1;
C_b = 0.2;
a1 = Plot[ -Log10[CHL[Vb_]], {Vb, 0, 25},
PlotStyle -> {Dashed, Hue[0.1]}]
b1 = Plot[ -Log10[CHH[Vb_]], {Vb, 25, 50},
PlotStyle -> {Dashed, Hue[0.6]}]
Show[{a1, b1}, PlotRange -> {{0, 50}, {0, 14}}]
```
