
Dt[f(x, y)]

Dt[y] f^(0,1)[x, y] + Dt[x] f^(1,0)[x, y]

This output statement means:

∂y f[x, y] dy + ∂x f[x, y]

or

∂f[x, y]/∂y dy + ∂f[x, y]/∂x dx

Taking the total differential, Dt, of the concentration and the rate we obtain:

Dt[Ca[z, t]] == -ra Dt[t]

Dt[t] Ca^(0,1)[z, t] + Dt[z] Ca^(1,0)[z, t] == -ra Dt[t]

Reading from the left to the right, this means the derivative of time multiplied by the derivative of the concentration of A with respect to time plus the derivative of time multiplied by the derivative of the concentration of A with respect to radial dimension, z, is equal to the rate of reaction of A times the derivative of time.

We can use the shortcut of dividing through by the derivative of time, Dt[ t ], to get the following:

Simplify [ Dt[t] Ca^(0,1)[z, t] + Dt[z] Ca^(1,0)[z, t] ] / Dt[t] ==

-ra Dt[t] / Dt[t]

Ca^(0,1)[z, t] + Dt[z] Ca^(1,0)[z, t] / Dt[t] == -ra

In the second term on the left-hand side, we have the ratio of Dt[z] / Dt[t], or more familiarly (dz/dt). This is the velocity of the plug of gas through the differential volume in the axial direction. We will use the symbol vz for the axial velocity. Making this substitution we have:

Ca^(0,1)[z, t] + vz Ca^(1,0)[z, t] == - ra

Ca^(0,1)[z, t] + vz Ca^(1,0)[z, t] == -ra

Written in traditional form this states:

\frac{\partial Ca[z, t]}{\partial t} = - v_z \frac{\partial Ca[z, t]}{\partial z} - r_{A-}

This mathematical “sentence” states that the partial derivative of the concentration of A with respect to time is equal to negative of the sum of the product of the axial velocity and the partial derivative of the concentration of A with respect to z and the rate of reaction of A.

For the product, B, we would have the following equation:

\frac{\partial Cb[z, t]}{\partial t} = -v_z \frac{\partial Cb[z, t]}{\partial z} + r_{A-}

There is also a more intuitive way to arrive at these equations that begins at the well-mixed approximation. Imagine that within the region Δz, the fluid phase is “well-mixed.” The volume of this region is ΔV = Acr Δz. The flow rate across the volume is taken q, and the concentrations in the volume element are Ci,1 while those exiting are Ci,2. Writing the mass balance for A we have:

\frac{dCa\Delta V}{dt} = ((Ca,1 - Ca,2) q - r_{A-} \Delta V
\frac{dCaAcr\Delta z}{dt} = ((Ca,1 - Ca,2) q - r_{A-} Acr \Delta z
\frac{dCa}{dt} = \frac{(Ca,1 - Ca,2) q}{Acr\Delta z} - r_{A-}
\frac{dCa}{dt} = - v_z \frac{\Delta Ca}{\Delta z} - r_{A-}

We can write the corresponding differential difference equation for component B. When we take the limit as Δz -> 0, these two differential equations become partial differential equations:

Limit [\Delta z->0] {\frac{dCa}{dt} = - v_z \frac{\Delta Ca}{\Delta z} - r_{A-}] \Rightarrow \frac{\partial Ca}{\partial t} = - v_z \frac{\partial Ca}{\partial z} - r_{A-}
Limit [\Delta z->0] {\frac{dCb}{dt} = - v_z \frac{\Delta Cb}{\Delta z} + r_{A-}] \Rightarrow \frac{\partial Cb}{\partial t} = - v_z \frac{\partial Cb}{\partial z} + r_{A-}

Thinking physically, it is as if we have taken a slice out of a not well-mixed reactor, but across that slice the mixing is perfect. This is a “CSTR” of vanishing or differential height, dz, and cross sectional area, Acr.

Usually, we are interested in solving these equations for the concentrations at steady state. In this condition, the time differentials are as usual identically zero. Recall that \(v_z\) divided into a distance z would be the time, \(\tau\), required to translate across distance. If we divide \(v_z\) into the differential distance dz, then we have the differential time, d\(\tau\) required to translate across the infinitesimal distance. Thus \(\frac{v_z}{dz}\) is just \(\frac{1}{d\tau}\), and the equations transform at the steady state as follows:

\(\frac{q}{Acr} \frac{\partial C_a}{\partial z} = -r_{A-} \Longrightarrow v_z \frac{\partial C_a}{\partial z} = -r_{A-} \Longrightarrow \frac{\partial C_a}{\partial \tau} = -r_{A-}\)
\(\frac{q}{Acr} \frac{\partial C_b}{\partial z} = +r_{A-} \Longrightarrow v_z \frac{\partial C_b}{\partial z} = +r_{A-} \Longrightarrow \frac{\partial C_b}{\partial \tau} = +r_{A-}\)

Remarkably, the form of the steady state, PFR equations are similar to those for the fully transient well-mixed batch reactor with no volume change. The difference is that instead of the derivative with respect to real time, the PFR equations involve the derivative with respect to reduced time. This is a very significant result.

## Solution of the steady state PFR

Firstly, we begin by solving for the concentrations with linear kinetics, and we so do in complete form. We will do this with DSolve as an exercise, even though the equations are trivial to solve:

```
Clear["Global` *"]
Simplify[
DSolve[
{vz ∂z Ca[z] == -kab Ca[z],
vz ∂z Cb[z] == +kab Ca[z],
Ca[0] == Caf,
Cb[0] == 0,
{Ca[z], Cb[z]},
z]]
```

```
{ { Ca[z] -> Caf e^(-kab z/vz), Cb[z] -> Caf - Caf e^(-kab z/vz) } }
```

Recall that kab is just \(\frac{1}{\tau_{rxn}}\), that is the reciprocal of the characteristic time for reaction and \(\frac{z}{v_z}\) is the holding time \(\tau\) for the PFR. Therefore these solutions become:

```
\(\text{Ca}[z] = \text{Caf} e^{-\frac{kab z}{vz}} \implies \text{Ca}[\tau] = \text{Caf} e^{-kab\tau}\)

\(\text{Ca}[\tau] = \text{Caf} e^{-\frac{\tau}{\tau_{rxn}}}\)

\(\text{Cb}[z] = \text{Caf} \left( 1 - e^{-\frac{kab z}{vz}} \right) \implies \text{Cb}[\tau] = \text{Caf} \left( 1 - e^{-kab\tau} \right)\)

\(\text{Cb}[\tau] = \text{Caf} \left( 1 - e^{-\frac{\tau}{\tau_{rxn}}} \right)\)
```

When we solved the transient, well-mixed batch reactor with linear kinetics, we obtained the same solution functionally, but instead of kab \(\tau\), we had kab t as the argument of the exponential, that is in terms of real time instead of holding time.

We return now to the Langmuir-Hinshelwood kinetics from the CSTR section to see how the PFR will behave and to compare the CSTR and the PFR. As in the case of the steady state CSTR, we will write a steady state PFR Module function. Recall that the rate law was:

```
\(r_A = - \frac{k K_A C_A}{1 + K_A C_A}\)
```

Therefore, once again invoking the pseudo-homogeneous approximation, the equations that we must solve are:

```
\(v_z \frac{\partial C_a}{\partial z} = - \frac{(1-\epsilon)}{\epsilon} \frac{k K_A C_A}{1 + K_A C_A}\)

\(v_z \frac{\partial C_b}{\partial z} = + \frac{(1-\epsilon)}{\epsilon} \frac{k K_A C_A}{1 + K_A C_A}\)
```

The Module function for this PFR will be called “pfr1.” The arguments in “pfr1” are the rate constant k, the adsorption equilibrium constant K1, the volume flow rate q, and the radius of the reactor cross-section, r. So that we can make comparisons to the CSTR, we have kept the total volume the same at 1000. Once we specify the radius, that fixes the circular cross-section. This divided into the volume gives the length of the reactor, zmax. Therefore instead of specifying the reactor length, we simply specify the reactor radius and at constant volume

this fixes zmax. Everything else will be kept the same for comparison sake, especially $\epsilon$ and the holding time $\frac{V}{q}$.

```
pfr1[k_, K1_, q_, r_]:=
Module[
{Caf = 1, V = 10000, vaz, Acr, Cao = 1, Cbo = 0,
ε = .4, Ca, Cb, CA, CB, zmax],
Acr = N[4 Pi r^2];
vz = q/Acr;
zmax = V/Acr;
pfr = NDSolve[{
vz Ca'[z] == - ((1 - ε) k K1 Ca[z])/(ε (1 + K1 Ca[z])),
vz Cb'[z] == ((1 - ε) k K1 Ca[z])/(ε (1 + K1 Ca[z])),
Ca[0] == Cao, Cb[0] == Cbo,
{Ca[z], Cb[z]}, {z, 0, zmax}];
CA[z] = Evaluate[Ca[z]/.pfr];
CB[z] = Evaluate[Cb[z]/.pfr];
Plot[{CA[z], CB[z]}, {z, 0, zmax},
Ticks -> {{0, Round[zmax/2, 1], Round[zmax, 1]},
{0, .5, 1}},
PlotStyle -> {{Dashing[{0.15, 0.05}], Hue[0.6]},
{Dashing[{0.15, 0.05}], Hue[0]}},
PlotRange -> {{0, Round[zmax, 1]}, {0, Caf}},
PlotLabel -> {"PFR", "k"="k", "K1"="K1", "q"="q", "r"="r"}]
]
```

To see how the program works let's try it out for a radius of 10 units and a volume of 10,000. This makes zmax about 32 units.

```
Show[pfr1[0.5, 01, 10, 10]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_758_0.png)

Now, for comparison to the CSTR, we can build a new Module function that allows us to create a plot of the exit concentration from a CSTR under the same conditions and also as a “function” of z. Of course there is no functional z-dependence for the CSTR, and the plots will be simply horizontal lines. But, they will be graphed over the same range as the axial distance through the PFR. In this way we can put the two on one graph for comparison. Here is the steady state CSTR Module:

```
cstrstst[k_, K1_, q_, r_]:=
Module[
{Caf = 1, Acr, V = 10000, ε = .4, ststsolns, Ca, Cb, r},
Acr = N[Pi r^2];
zmax = V / Acr;
ststsolns = Solve[
```
