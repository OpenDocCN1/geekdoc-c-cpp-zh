

∂_t h[t] == 1/A ( ql + m_s/ρ - b A σ_v √(2gh[t]) ),
h[0] == h_0,
∂_t (cs[t] A h[t]) == m_s/ρ - cs[t] b A σ_v √(2gh[t]),
cs[0] == 0,
∂_t (cl[t] A h[t]) == ρ q l - cl[t] b A σ_v √(2gh[t]),
cl[0] == ρ
}, {h[t], cs[t], cl[t]}, {t, 0, tmax}]

{{{h[t] ->
InterpolatingFunction[...] [t],
cs[t] -> InterpolatingFunction[...] [
t], cl[t] ->
InterpolatingFunction[...] [t]}}}

The following equations assign function names to the interpolating functions from the solution, a2.

```
hn[t_]:=Evaluate[h[t]/.a2[[1]]]
Vn[t_]:=A*hn[t]
csn[t_]:=Evaluate[cs[t]/.a2[[1]]]
cln[t_]:=Evaluate[cl[t]/.a2[[1]]]
```

Now, we can look at the variables for level, volume and concentrations of the solute and the solvent. First, if we plot the level in the tank, we note that it rises by about 15% as system goes to steady state.

```
Plot[{hn[t]/h0}, {t, 0, tmax}]
```

Another way to look at this is to divide the level and the volume in the unit by the initial values. This makes the variables dimensionless:

```
pla2V = Plot[{hn[t]/h0, Vn[t]/V0}, {t, 0, tmax},
AxesLabel -> {"t/min", "hn[t]/h0,Vn[t]/V0"},
PlotStyle -> {Hue[0.2], Hue[.6]},
PlotRange -> {{0, tmax}, {0, 1.5}}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_275_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_275_1.png)

We observe that the change overall is small and that there is only one graph shown. This is because in non-dimensionalized form the change in level and volume with time is the same.

Next, we plot the change in solvent and solute concentration. These are shown below. The solute is in blue (dark gray in the print version) and the solvent is in red (mid gray in the print version). We notice that as the solute is added to the unit its concentration rises and then attains a steady state. At the same time, the concentration of the solvent in solution decreases in proportion to the solute increase. Both are smooth monotonic changes on the course to a steady state. Production of the solution begins at the steady or just after the attainment of the steady state at about 40 minutes.

```
pla2C = Plot[{cln[t], csn[t]}, {t, 0, tmax},
PlotStyle -> {Hue[0], Hue[0.6]},
AxesLabel -> {"t/min", "csn[t], cln[t]"},
PlotRange -> {{0, tmax}, {0, 1.0}}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_276_0.png)

So, we have solved the full problem with gravity-driven flow. We see that the concentrations transition smoothly once again to steady state values, but now, so too, do the level and volume of liquid in the tank. The assumption that the density of solution does not change very much with concentration is quite restrictive. Therefore in the next section we deal with this problem explicitly.

## Case 2. Variable densities The 'how and why' of variable density

Assuming that the densities were all similar in magnitude was a restrictive simplification on the solution we derived. We can derive the solution again without this assumption. But, we need a relationship to functionally couple the density of the solution to the solute concentration. A suitable expression can be found by consulting either the CRC Handbook of Chemistry and Physics, or Perry's Handbook for data relating the concentration of various solutions of salts to their densities. From an analysis of these data we would find that the density of a solution is linearly related to the concentration of that salt over a wide range of concentrations. In their text, An Introduction to Chemical Engineering Analysis, Russell and Denn recognized this and expressed that function as:

```
\(\rho = \rho_0 + b C\)
```

With some salts the volume of the solution expands as their concentration increases, this leads to a value of the constant b, which is less than unity. This tells us that the salt dissolves into the solvent and causes the volume expansion. In other cases the opposite occurs and the density increases, thus the value of b is larger than unity. If b were unity, then that would indicate that the salt dissolved in a given volume of solvent leaving the solvent volume unchanged.

These observations and the linear relationship they lead to can be rationalized by considering the definition of the density of a solution. Consider the density of a salt solution; it is the sum of the mass of the salt and the mass of the solvent divided by the total volume of the solution. This means that the density can be seen as a function of the mass of the salt in solution:

```
\(\rho [m_{\text{salt}}] = \frac{m_{\text{solvent}} + m_{\text{salt}}}{V_{\text{solution}}}\)
```

In the limit, when the mass of salt in solution is zero, the density of the solution is the density of the solvent. We used this concept in the approximation we made earlier:

```
\(\rho [0] = \frac{m_{\text{solvent}}}{V_{\text{solvent}}} (m_{\text{salt}} \to 0 ; V_{\text{solution}} \to V_{\text{solvent}}) = \rho_{\text{solvent}}\)
```

If the mass of dissolved salt causes no change in volume beyond that which would occur by adding the same mass of solvent, then the expression becomes:

```
\(\rho = \rho_{\text{solvent}} + \frac{m_{\text{salt}}}{V_{\text{solution}}} = \rho_{\text{solvent}} + C_{\text{salt}} ; \text{iff } V_{\text{solution}} = V_{\text{solvent}}\)
```

The implication is that the constant "b" has value of unity. This can only be true if the salt simply adds to the solution and occupies no more or less space than the solvent molecules, as we can see from the equation.

We can rearrange this expression taking \(\delta V = V_{\text{solution}} - V_{\text{solvent}}\) and we find:

\(b = 1 - \left[ \frac{m_{\text{solvent}}}{m_{\text{salt}}} \right] \left[ \frac{\delta V}{V_{\text{solvent}}} \right]\)

So in the case of a value of b equal to unity, there is no excess change, i.e. \(\delta V = 0\). This expression for b is a dimensionless grouping which offers some insight into what this constant really means physically.

If the salt causes restructuring of the solvent by attracting solvent to its ions in ensembles that have higher (or lower) numbers of molecules per unit volume, that implies non-ideality, \(\delta V \neq 0\) and b is no longer unity. Such non-idealities are handled by re-expressing in terms of activity rather than concentration:

\(\rho = \rho_{\text{solvent}} + a_{\text{salt}}\)

Activity is the “effective” concentration. It takes into account the fact that not all salts or solutes will behave as if their colligative properties were simple and based solely on the number of molecules present per unit volume. Instead, at a given concentration, the non-ideal solution acts as though there were more, or fewer molecules, per unit volume than really are there based upon the actual mass dissolved. The degree to which the activity and concentration deviate is captured in their ratio, which is termed the activity coefficient:

\(\gamma = \frac{a}{C}\)

We can substitute this into the statement for density and we find:

\(\rho = \rho_{\text{solvent}} + \gamma_{\text{salt}} C_{\text{salt}}\)

This expression has the same form as the empirical formula and it gives meaning to the terms for the intercept and the slope.

We can see the effect of the non-idealities with three cases of \(\gamma\) values (1.1, 0.9, and 1) in the graphs that follows:

```
Clear[ρ, ρ₁, ρsol, γ₁, γ₂, c]
```

```
ρ₁[c_]:=ρsol + γ₁c
```

```
ρ₂[c_]:=ρsol + γ₂c
```

```
ρ[c_]:=ρsol + c
```

```
γ₁ = 1.1;
γ₂ = .9;
ρsol = 1;
Plot[{ρ1[c], ρ[c], ρ2[c]}, {c, 0, 1},
PlotStyle -> {Hue[0.4], Hue[.6], Hue[0]},
PlotLabel -> {"green:ρ1; blue:ρ; red:ρ2"},
Frame -> True]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_279_0.png)

It is of interest to diverge at this point to examine the properties of “simple” electrolyte solutions for two reasons: firstly, doing so will give us some deeper insights into the thermodynamics and physical chemistry of these systems and the kinds of approximations that we use in engineering to describe them and, secondly, so that we may introduce more of the data analysis functions that are available in Mathematica.

That there is a linear relationship between the concentration of solute and the density of the solution, is intuitive. However, in the absence of a deeper understanding and model for the intermolecular forces, we could consider other functional forms. With that in mind we recognize that an empirical fit of data might include higher order dependence. Hence, a quadratic relationship of concentration of solute to solution density may be viable. We will examine this in the next section.

