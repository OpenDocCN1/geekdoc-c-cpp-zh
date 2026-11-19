```
(* This converts from Fahrenheit to Kelvin *)
```

297.04 K

```
C_H2OEqVap = ( N [ 0.43 psia * 1 atmosphere / 14.7 psia ] / ( 0.08205 L-atmosphere / g-mole * K * 297.039 K ) )
```

0.0010220226-g-mole / L

```
Round[%[[1]], .0001] g-mole / L (* Here we round off the concentration *)
```

0.00102g-mole / L

We can compute the density of the equilibrium vapor of water:

```
ρ_H2OEqVap == ( (0.0012 g-mole / L) (18g / g-mole) (1 L / 1000 cm^3) ) // ScientificForm
```

ρ_H2OEqVap == (2.16 x 10^-5) g / cm^3

The density of the water vapor is just over 2 x 10^-5 grams in one centimeter. Thus the vapor is 50 thousand times less dense than the liquid:

```
(1 g/cm^3) / (2 * 10^-5 g/cm^3) // N
```

50000.

Aside from getting the ratio of the density of a liquid to that of the vapor, we also have seen how to use UnitConvert and how to include a variety of units in interactive calculations with Mathematica.

A common operation in a pilot plant or a laboratory is the pressurization of a batch reaction vessel with a gas like hydrogen. A batch reactor is one that does not have flow into it, or out of it during reaction. It does have to be charged with reactants prior to operation. We can consider this process to be one that is amenable to the total mass balance equation. For simplicity we will sacrifice realism and assume that the gas remains ideal throughout the pressurization. We will see that in many ways this problem is similar to the filling of a tank with liquid phase fluid, or the filling of a reactor with catalyst solids, once we account for the gaseous nature of this fluid.