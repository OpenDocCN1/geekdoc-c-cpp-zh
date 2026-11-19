

![](img/569f825c09fd7a09537e25a7bcf35cf2_726_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_726_1.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_726_2.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_726_3.png)

The overall value of the product mixture increases significantly with the increased value of the product.

How could one raise the price that the market would bear for alumina? By engineering into it chemical and physical properties that are specialized, or "tuned" for specific uses. If the benefit to the user, the customer, is significant enough, then they may pay extra for this product. Another strategy is to use the same technology to serve a different market. So, instead of making high surface area, narrow-pore gamma-alumina for certain petroleum processes (reforming and hydrotreating), one could shift to making low surface area, large pored alumina to support silver, which is used as a catalyst for the epoxidation of ethylene. Perhaps, here, the value is higher. From there, one might begin to make low surface area, high density alumina for the ceramics sector and perhaps purity would also be a significant consideration. In this way the business would have a diversified portfolio of different alumina products that are made by the same methods using the same plant, machinery, and people. Diversification allows a business to manage the risk associated with downturns in different sectors of the market. For example, if the petroleum market is down, maybe the chemical and ceramics markets are up and vice versa. Therefore assessing the values of the products versus those of the starting materials is a first step in considering a business and it is far from the last.

The following is a Module function for a semi-batch reactor for

A + B --> D

and using the masses of reactants and product to compute the economic potential of the reactant mixture continuously:

```
semi3[{CAf_, CAo_, CBo_, CDo_}, kab_, qAf_,
   {$D_, $B_, $A_}, {Mwd_, Mwb_, Mwa_}, Vr_, tmax_]:=

Module[
   {V, qA, CA, CB, CD, v, ca, cb, cd, fbsol2, ep, r},

   fbsol2 = NDSolve[
      {qA[t] == If[CB[t] < 5 * 10^-3, 0, qAf],
      dV[t] == qA[t],
      d(CA[t]V[t]) ==
      -CA[t]CB[t]V[t],
      \partial_t(CB[t]V[t]) == - CA[t]CB[t]V[t],
      \partial_t(CD[t]V[t]) == CA[t]CB[t]V[t],
      V[0] == Vr,
      CA[0] == CAo,
      CB[0] == CBo,
      CD[0] == CDo,
      qA[0] == qAf,
      {V[t], CA[t], CB[t], CD[t], qA[t]},
      {t, 0, tmax}];

   v[t] = Evaluate[V[t]/.fbsol2];
   ca[t] = Evaluate[CA[t]/.fbsol2];
   cb[t] = Evaluate[CB[t]/.fbsol2];
   cd[t] = Evaluate[CD[t]/.fbsol2];
   qa[t] = Evaluate[qA[t]/.fbsol2];

   ep[t] = ($D cd[t] v[t] Mwd - $B cb[t] Mwb - $A CAf qa[t] Mwa);

   Graphics[Plot[ep[t], {t, 0, tmax}],
   PlotRange -> All, PlotStyle -> {},
   Ticks -> Automatic,
   AxesLabel -> {t, "$[t]"},
   PlotLabel -> "Value"]]
```

Using Manipulate, we can make the value of the product continuously varying in order to see the way that this affects the value at the end of the reaction. All the other parameters and the time variable can be changed as well.

```
Manipulate[semi3[{1, 0, .1, 0}, .1, .001, {n, 5, 4}, {60, 40, 20}, 100, 15000], {n, 0, 50, 0.1}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_729_0.png)

As with almost every topic that we have covered, there is more that can be said about the fed-batch of semi-batch reactors, but our coverage should provide sufficient grounding for the reader to consider other cases on their own.

## Continuous flow reactors

The two most useful idealizations of chemical reactors are the continuously stirred tank reactor (CSTR) and the plug flow reactor (PFR). Both idealizations and they represent two different and quite distinct extremes of idealized mixing. Real reactors are more complex, but often they can be analyzed approximately in terms of these idealizations. Furthermore, when starting from scratch to consider the design of a new reactor system, these simplified models are used to estimate the size of the system that will be required and, in some cases, which mixing regime will lead to better results. Finally, the ideal reactors allow us to do analyses when the specific kinetics are complex that will give us real insight into how actual reactors operate, which factors are most important and how to control them for better performance. So although the CSTR and PFR are idealizations, they are quite powerful models for chemically reacting systems. In the laboratory, in many cases experimental reactors can be constructed that behave as nearly ideal. In developing kinetics, we have much to gain from studies using them. We begin with the perfectly mixed system first because it is a powerful tool for the kineticist.

### Continuous flow stirred tank reactor

The name continuous flow stirred tank reactor is nicely descriptive of the type of reactor that is used frequently for production and for fundamental kinetic studies. But, this name, abbreviated as CSTR, doesn't quite get to the essence of the idealization that this reactor represents. The ideality arises from the assumption in the analysis that the reactor is perfectly mixed, that its measurable properties are homogeneous. A better name for this model might be the PMR for perfectly mixed reactor. Nonetheless, so long as we realize this and its mathematical consequences, and that the terminology refers to the mathematics of the idealized form of the reactor, then the more prevalent name CSTR is serviceable.

Because of the well-mixed assumption, it is natural to think of the CSTR as a liquid phase reactor with a mixer as shown in the schematic:

![](img/569f825c09fd7a09537e25a7bcf35cf2_730_0.png)

The chemistry in this case is the irreversible conversion of A to D and following simple, linear kinetics:

```
A -> D
rA- = ka CA[t]
```

When we write the time-dependent mass balance for A in this system we have in words:

The rate of change of the mass of A is equal to the mass flow of A into the system, minus the mass flow of A out of the system minus the rate at which A is converted by chemical reaction into one or more other species, i.e. products.

The equation looks as follows with the product of concentration and volume flow rate being mass flow rates, per the usual. If the concentrations are in mass concentrations, then these are mass flow rates and they are mole flow rates, if the concentrations are molar. (Remember the molecular weight allows us to go back and forth between the two types of concentrations.) Here we assume molar concentrations, as is more typical when chemical reaction rates are involved:

\frac{d(Ca[t]V[t])}{dt} = Caf qaf - Ca[t] q - kad Ca[t] V[t]
\frac{d(Cd[t]V[t])}{dt} = - Cd[t] q + kad Ca[t] Cb[t] V[t]
\frac{d(\rho[t]V[t])}{dt} = \rhoaf qaf - \rho[t] q

If the system is at steady state, then total mass flowing in must be balanced by the total mass out. Furthermore, if the densities of the feed and product are nearly the same, then we can take the flow rate in as equal to the flow rate out. The equations for the system at steady state become:

0 = (Caf - Ca) q - kad Ca V
0 = - Cd q + kad Ca V
0 = qaf - q

We can divide both of the component balances by the product Caf V to find:

0 = \frac{(1 - \Phi a)}{\theta} - kad \Phi a
0 = - \frac{\Phi d}{\theta} + kad \Phi a

where V/q = θ, is the holding time for the CSTR. If we now solve for the dimensionless exit concentration, then we find:

```
Clear["Global`*"]
Solve[{
{0 == ((1 - Φa)/θ - kad Φa), {Φa}}
{{
    {Φa -> 1/(1 + kadθ) }}
}}
```

Solving both equations simultaneously to find Φd:

```
Clear["Global`*"]
Solve[{
{0 == (1 - Φa)/θ - kad Φa,
0 == - Φd/θ + kad Φa},
{Φa, Φd}]
{{
    {Φa -> -1/(θ(-kad) - 1), Φd -> θkad/(θkad + 1) }}
}}
```

The concentration of A leaving the reactor is the product of the first order rate constant and the holding time over the sum of one plus the product of the first order rate constant and the holding time. The first order rate constant, we recall, has dimensions of reciprocal time, and the holding time is just time, so their product is dimensionless. In fact this product, kad θ, is actually the ratio of the holding time to the characteristic time required for the chemistry to occur. If the rate constant is taken to be of order unity, then let's see how the concentrations of A and D change with holding time.

```
Φa[θ_] := 1/(1 + kadθ)
Φd[θ_] := kadθ/(1 + kadθ)
kad = 1;
Plot[{Φa[θ], Φd[θ]}, {θ, 0, 50},
PlotStyle -> {Hue[0], Hue[.6]},
```
