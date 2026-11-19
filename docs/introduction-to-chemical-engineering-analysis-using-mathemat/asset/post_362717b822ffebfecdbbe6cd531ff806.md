
PlotLabel -> {k"=k", K1"=K1", q"=q"}}]
]

We can examine the solution at a few extremes to understand how the parameter values affect the kinetic behavior. We can take k = 0 first, to see how the system responds to the flow of A. This gives us a sense of how long it takes the flow and mixing to come to steady state in the absence of reaction. Experimentally, we would do this with a non-catalytic solid present. Keeping all else the same, we vary the rate constant, k, from 0 to 100 in multiples of ten.

```
Show[GraphicsGrid[
{{cstr4[0., .01, 10, 1000], cstr4[1., .01, 10, 1000]},
{cstr4[10., .01, 10, 1000],
cstr4[100., .01, 10, 1000]]}]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_745_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_745_1.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_745_2.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_745_3.png)

In the first plot, with k = 0, we note that it takes the system about 200 time units at this flow rate to reach a steady state. As we raise the rate constant from zero to unity to ten and then to 100, the steady state concentrations of A (red - mid gray in the print version) drop from 0.6 to less than 0.2 to nearly zero. We also see that the time to reach steady state for the product B (blue - dark gray in the print version) is about 200 time units in each case, whereas for A it is always less than that time and the time to steady state shortens as the rate of chemical reaction increases. This is because the concentration of A at steady state decreases as k increases, so the time required to reach the plateau is less.

Looking back at the rate expression we see:

```
$r_A = \frac{k K_A C_A}{1 + K_A C_A}$
```

If $K_A C_A$ is large compared to unity then the rate reduces to just k, that is a constant or "zeroth order" rate. Alternatively, when $K_A C_A$ is small compared to unity, the rate becomes $k K_A C_A$ or first order with respect to $C_A$. Letting k be unity for example, we can vary $K_A$ from $10^{-2}$ to $10^3$ over a range of $C_A$ from zero to unity and then plot the results as an array to see the effect of the adsorption constant:

```
k = 1;
Show[
GraphicsGrid[
{Table[
Plot[ k 10^n Ca / (1 + 10^n Ca), {Ca, 0, 1}, AxesLabel -> {Ca, r},
PlotLabel -> 10^n == "Ka",
PlotRange -> {(0, 1), (0, 10^n)},
Ticks -> {{0, 5, 1.0}, {0, 5. 10^(n-1), 10^n}}],
{n, -2., 0, 1.}],
Table[Plot[ k 10^n Ca / (1 + 10^n Ca), {Ca, 0, 1},
AxesLabel -> {Ca, r}, PlotLabel -> 10^n == "Ka",
PlotRange -> {(0, 1), (0, 10^n)},
Ticks -> {{0, 0.5, 1.0}, {0, 5. 10^(n-1), 10^n}}],
{n, 1., 3.}]]
]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_747_0.png)

In the first two plots, \(K_A C_A\) is small compared to unity and we see that the rate is first order in concentration \(C_A\) over the whole range. The last two plots are cases in which \(K_A C_A\) is large compared to unity at most values of \(C_A\), except for the very smallest ones. Hence the rate becomes constant at larger values of \(C_A\). This is called saturation. It means that the rate cannot increase in magnitude even though the concentration of reactant has been increased and the rate is an apparently strong function of \(C_A\). In fact when \(K_A C_A\) is large, we see that the rate is a very weak function of \(C_A\). Hence Langmuir-Hinshelwood (and Michaelis-Menten) kinetics are often referred to as “saturation kinetics.” The intermediate values of Ka lead to intermediate results and behavior in the rate.

How will the effect of saturation kinetics show up in the evolution to the steady state in a CSTR? We can find this out by letting K1 vary over this range of magnitudes, from \(10^{-2}\) to \(10^3\), within the Module function “cstr4”. We also have taken the rate constant down from 1 to 0.05 to make the differences more evident for the same values of q and V, i.e. the holding time. This does not change the effect of K1 since we are comparing its product with Ca to unity:

```
Show[
GraphicsGrid[
Partition[
Table [cstr4 [.05, 10., 10., 1000],
{n, -2., 3.}, 2]]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_748_0.png)

The results are not dramatically different than what we had seen before. The saturation kinetics at these flow rate, i.e. holding times, give rise to complete conversion as we see in the last two plots in which K1 has values of 10^2 and 10^3.

Finally, the last calculation prompts the question of holding time effect. If we vary the flow rate q at fixed V, keeping k and K1 constant we should see the conversion rise with longer holding times, that is lower flow rates:

```
Show[
GraphicsGrid[
Partition[
Table[cstr4[{0.05, 10^3, 10^4, 1000}],
{n, -2., 3.}, 2]]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_749_0.png)

The effect is dramatic. We have taken K1 = 1000, which puts the kinetics in the zeroth order regime. We see in the upper-left plot that the conversion appears to be complete, but even after 1000 time units the system is still far from the steady state. At the lower right, the conversion is essentially zero, and the system comes to steady state nearly instantaneously. The other plots show self-consistent behaviors. Notice that with q = 10, the approach to steady state is fast and the conversion is essentially complete.

But what would happen if we took the adsorption constant K1 to be quite small, say on the order of 10^-2? Let's find out:

```
Show[
GraphicsGrid[
Partition[
Table[cstr4[.05, 1. 10^-2, 10^n, 1000] ,
{n, -2., 3.}, 2]]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_750_0.png)

This is very interesting and instructive. Here we see that K1 is so small that at any of the holding times even the highest ones, the rate is so small that the conversion is effectively zero throughout the range. This means that the catalyst just lacks the adsorption forces necessary to make the reaction run fast. In other words for the reaction to take place efficiently, the reactant A must be adsorbed. If it is not adsorbed to an appreciable extent, then the rate is going to be small unless the rate constant for the surface reaction is very high.

Before we go on to the next section we should do some “housekeeping.” The command Names is shown below with its Mathematica explanation:

```
Symbol $Failed
Names["string"] gives a list of the names
of symbols that match the string.
Names["pat"] gives a list of names matching
the arbitrary string pattern pat.
$Failed
```

As we have worked through this session, or any other session, we have generated lots of new Names for functions. These show up in the Global context. If we ask for them we will get a list of those which we have created and used so far. (We show this below, but we have suppressed the output.)

```
Names["Global`* "];
```

To clean up the Global context, we can Remove everything we have created in the Global context as follows; asking for Names in this context once again returns an empty set:

```
Remove["Global`* "];
Names["Global`* "];
{}
```

## Plug flow reactors

We turn now to the plug flow reactor. Here as we have said there is absolutely no mixing in the direction of flow, but perfect mixing perpendicular to it, i.e. between the center line and the walls. This special case of a tubular reactor can be simulated to be in a transient or steady state mode, but it is the latter mode that is most often considered for kinetics and design. Consider the following reactor in which A is converted to B irreversibly and with linear kinetics:

![](img/569f825c09fd7a09537e25a7bcf35cf2_751_0.png)

In contrast to the first two reactors, concentrations within the plug flow reactor are characterized by their axial position dependencies, but they are independent of their radial positions.

The term plug means that the fluid moves through the cylindrical tube as if it were a “plug” of material translating through the volume. We must connect the time-in-the-tube dependence to the axial position. Near the entrance of the tube, the fluid is nearly 100 % reactant, whereas at the exit, it is a mix of reactant and product, if the conversion is less than 100 % and at axial positions between the two ends the gas is a mix of products and reactants. Our goal will be to predict how the mix of concentration changes as a function of position and flow parameters. The holding time will figure in prominently once again.

Some very interesting consequences of complete mixing versus partial mixing can be defined in terms of reactor efficiencies. We will see that the fully-mixed CSTR reactor will require a larger volume than the partially mixed tubular system to achieve the same conversion and at the same holding time, assuming positive order kinetics. This is a very important result. At the same time although conversion may be higher, so too may selectivity be lower, if multiple reactions are involved. So, we learn much about the systems in which chemical reactions are conducted, by considering these two different kinds of ideal behavior.

For the first time we must, as a consequence of the plug flow, take into account spatial variation as well as time dependence. This means that the concentrations of A and B will have z and t dependence and the equations describing them will be made up of partial rather than ordinary differentials. We can derive the equation that describes the plug flow system by first visualizing a zone of reaction that corresponds to a differential control volume Acr dz.

![](img/569f825c09fd7a09537e25a7bcf35cf2_752_0.png)

The total differential of the concentration is equal to the rate of chemical reaction in this zone over some differential time dt. In Mathematica the total differential of f [ x, y ] is given as Dt [ f [ x, y ] ] :
