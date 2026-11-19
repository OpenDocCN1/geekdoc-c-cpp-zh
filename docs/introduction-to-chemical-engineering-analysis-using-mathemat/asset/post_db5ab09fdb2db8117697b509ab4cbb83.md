
## High dilution

Running a reaction with the reactants at high dilution is both a solution to practical problem and an instance of fundamental interest in kinetics. From a practical standpoint, many macrocyclic compounds may be synthesized using the method of high dilution. Macrocyclic compounds are used as chelates for metals, hence they are used in very basic process such extractive metallurgy and also in advanced technologies, especially medicine. The point is that their value is manifold and that makes the use of high dilution worthwhile to execute. But what is it that high dilution condition of reaction provides? And why does it work? Consider the following reactions and their kinetics:

The simplified reactions are that molecule A can either react with itself to undergo ring formation, think of it as the head reacting with the tail of the molecule, or it can react with another A molecule to form oligomers and then polymers. The oligomers and polymer forming reactions do not lead to the desired product, only the ring closure reaction does. But, we notice that the reaction to form the ring is first order in A, and the reaction to oligomer is second order. This is critical to know or to intuit because we see immediately that if the concentration of A is less than 1, the squared term will always be much smaller than the linear term. Hence, by being at high dilution, we favor the formation of the ring compound. In simple terms the mathematics are showing that at high dilution, for any given period of time, the molecule A is more likely to react with itself, in a head to tail fashion than it is to collide with another A to form oligomer or polymer. That is really interesting concept and the outcome is well known. We can “prove” this by assembling a small code for the kinetics of this process and then we can examine the results at low and high dilution. In essence we can do a simulation of an experiment.

## Ring Closure

![](img/569f825c09fd7a09537e25a7bcf35cf2_561_0.png)

## Oligomer-Polymer Formation

We can call the Module “dileffect” for dilution effect. We will supply the volume of the reaction solution, the initial concentration of A, and the final time. Remember we are simulating a simple batch reactor, so the reactant is charged into the reactor at initial time. Hence, Ao is parameter that will affect the outcome of the calculation, as it would also affect the outcome of an experiment. In one instance, we will do a series of comparisons by changing the volume of the reaction solution and we will also change the concentration Ao when we do so in order to simulate a dilution of the reactant at constant moles. Suppose we wanted to generate a certain number of moles and mass of product. By diluting the concentration, we also reduce the total moles. The counter to the dilution would be to increase volume. We will also run a series in which the volume is held constant and the concentration is reduced. Both will show the dilution effect.

We begin the Module with the rate constant parameters. We have made the rate constant for oligomer formation much larger than that for the ring closure, keeping in mind that it is a second-order rate constant. Then we specify the rate equations for the diminution of A, and the formation of R and OP. These results are assigned to functions. Next we compute the selectivities to R and to OP. Lastly we plot the concentrations singly and on one graph. The Module keeps every variable local and this makes it easier to do multiple calculations with the variation in the parameters.

```
Clear["Global`*"]

dileffect[V_, Ao_, tf_]:=

Module[

{k1 = 0.04,
k2 = 1},

sln = NDSolve[{∂r A[r]V == -k1 A[r]V - k2 A[r]^2 V,
∂r R[r]V == +k1 A[r]V,
∂r OP[r]V == +k2 A[r]^2 V,
A[0] == Ao, R[0] == 0, OP[0] == 0},
{A[r], R[r], OP[r]}, {r, 0, tf}];
```

```
CA[t_]:=Evaluate[A[t]/.sln];
CR[t_]:=Evaluate[R[t]/.sln];
COP[t_]:=Evaluate[OP[t]/.sln];
```

```
{Print["Selectivity to R =",
Round[(CR[tf]/(CR[tf] + COP[tf]) .01]100*"%"];
Print["Selectivity to OP =",
Round[COP[tf]/(CR[tf] + COP[tf]) .01]100*"%"];
```

```
a = Plot[CA[t], {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Dashed, Hue[1]},
PlotLabel -> "CA[t]"],
```

```
r = Plot[CR[t], {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Hue[0.25]}, PlotLabel -> "CR[t]"],
```

```
op = Plot[COP[t], {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Hue[0.6]}, PlotLabel -> "COP[t]"],
Show[a, r, op]
}]
```

We begin with a high initial concentration of A and low volume:

```
dileffect[100, 1, 200]
```

Selectivity to R = 13%

Selectivity to OP = 87%

![](img/569f825c09fd7a09537e25a7bcf35cf2_564_0.png)

The results show that under these conditions the kinetics are such that they dramatically favor the formation of oligomer-polymer (OP - Blue - dark gray in the print version). The selectivity is 87% in favor of the less desired product. We notice that this reaction would be over in short time.

Let's reduce the concentration by ten and increase the volume by ten. This preserves the initial number of moles at 100.

```
dileffect[1000, 0.1, 200]
Selectivity to R = 50%
Selectivity to OP = 50%
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_564_1.png)

Already we see the effect of dilution - the selectivities to the ring closed product, R, and to the oligomer-polymer, OP, are equal at 50%.

Next, we set the initial concentration at another decade lower and raise the volume by another factor of ten and then we do it again.

```
dileffect[10000, 0.01, 200]
```

Selectivity to R = 89%

Selectivity to OP = 11%

![](img/569f825c09fd7a09537e25a7bcf35cf2_565_0.png)

```
dileffect[100000, 0.001, 200]
```

Selectivity to R = 99%

Selectivity to OP = 1%

![](img/569f825c09fd7a09537e25a7bcf35cf2_566_0.png)

We can see the selectivity to the desired product goes to 89% and then to 99% with each decadal change in concentration. This is the effect of high dilution.

Would it have mattered if we had not varied the volume and had simply reduced the concentration? The answer is no; as we can see by running cases from 1.0 to 0.001 mole per liter of A in 100 liters of solution:

```
Table[dileffect[100, cao, 200], {cao, {1, 0.1, 0.01, 0.001}}]
```

- Selectivity to R = 13%
- Selectivity to OP = 87%
- Selectivity to R = 50%
- Selectivity to OP = 50%
- Selectivity to R = 89%
- Selectivity to OP = 11%
- Selectivity to R = 99%
- Selectivity to OP = 1%

![](img/569f825c09fd7a09537e25a7bcf35cf2_567_0.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_1.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_2.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_3.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_4.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_5.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_6.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_7.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_8.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_9.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_10.png)
![](img/569f825c09fd7a09537e25a7bcf35cf2_567_11.png)

This is an interesting effect and the idea can be observed in various other instances, that can combine thermodynamic and effects to drive reaction and selectivity both.

## Langmuir-Hinshelwood-Hougen-Watson kinetics (LHHW)

In heterogeneous catalysis, the kinetics must account for the reaction that takes place on the surface of the solid. Hence heterogeneous catalysis is also referred to as contact catalysis in the older literature. Reaction takes place in combination with adsorption, which we have already studied. Now we need to couple adsorption with the mass action kinetics for the surface reaction. To do this we will assume that the rates of adsorption and desorption are fast compared to the rates of surface chemical reaction. This is a good assumption for many cases, but not all.

We will consider first the case of a surface reaction that takes A into B, for example an isomerization. The reactant A adsorbs onto a site reacts at that site to form B and then B desorbs to the gas phase, relinquishing the site for another round of reaction. This is the picture on two equivalent sites in the schematic:

![](img/569f825c09fd7a09537e25a7bcf35cf2_568_0.png)

Given that adsorption and desorption of A and B are at the same site, they are competing for the sites. We account for this in the adsorption rate term, as shown for A below:

$r_{A,ads} = k_{A,ads} C_A [ C_{tot} - C_{A,surf} - C_{B,surf} ] - k_{A,des} C_{A,surf}$

This says that the rate of adsorption of species A is proportional to the gas phase concentration of species A, and the difference between the total number of sites available and those occupied by species A or B. This accounts for the competition for the same sites by species A and species B. The rate of desorption for species A is as always first order in the surface concentration of A. At adsorption-desorption equilibrium this rate goes to zero so we have:

$k_{A,ads} C_A [ C_{tot} - C_{A,surf} - C_{B,surf} ] = k_{A,des} C_{A,surf}$
