```
= \frac{(\frac{mass}{time})}{(\frac{length}{time})(\frac{mass}{length^3})}
= \frac{(\frac{mass}{time})}{(\frac{mass}{length \cdot time})}
= (\frac{mass}{time}) (\frac{length^2 \cdot time}{mass}) = length
```

The dimensions check out nicely. If the density is given as g/cm³, the mass flow as g/sec, and the velocity in cm/sec, all the units will be self-consistent and the thickness will be given in cm.

Let's assume that the nozzle is held 10 cm away from the substrate (L = 10), the nozzle radius, r, will be set at 0.03 cm, and the cone angle made by the spray is 20 degrees. The polymer may have a density of 2 g per cm³. The axial velocity should be small, let's choose 0.15 cm per sec (v_z = 10). The flow of polymer mass to the substrate may also be m_dot_in = 0.01 g per sec. The nozzle radius, r, will be set at 0.03 cm.

```
ρ_polymer = 2; (* g / cm^3 *)
L = 10; (* cm *)
α = 20/360 2π; (* dimensionless *)
m_dot_in = 0.01; (* g/sec *)
v_z = 1; (* cm/sec *)
r = 0.03; (* cm *)
```

```
Print["The thickness of the layer will be..."]
```

```
δ = NumberForm[\frac{m_dot_in}{2v_z(r + L Tan[α])ρ_polymer} cm (\frac{10^4 micron}{cm}), 3]
```

The thickness of the layer will be...

6.81micron