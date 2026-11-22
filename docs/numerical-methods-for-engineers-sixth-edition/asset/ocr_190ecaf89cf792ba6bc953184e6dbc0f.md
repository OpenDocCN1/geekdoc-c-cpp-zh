The cost consists of tank material and welding costs. Therefore, the objective function can be formulated as minimizing

$$C = c_m m + c_w \ell_w$$ (16.1)

where $C$ = cost ($), $m$ = mass (kg), $\ell_w$ = weld length (m), and $c_m$ and $c_w$ = cost factors for mass ($/kg) and weld length ($/m), respectively.

Next, we will formulate how the mass and weld lengths are related to the dimensions of the drum. First, the mass can be calculated as the volume of material times its density. The volume of the material used to create the side walls (that is, the cylinder) can be computed as

$$V_{cylinder} = L\pi \left[ \left( \frac{D}{2} + t \right)^2 - \left( \frac{D}{2} \right)^2 \right]$$

For each circular end plate, it is

$$V_{plate} = \pi \left( \frac{D}{2} + t \right)^2 t$$

Thus, the mass is computed by

$$m = \rho \left\{ L\pi \left[ \left( \frac{D}{2} + t \right)^2 - \left( \frac{D}{2} \right)^2 \right] + 2\pi \left( \frac{D}{2} + t \right)^2 t \right\}$$ (16.2)

where $\rho$ = density (kg/m$^3$).

The weld length for attaching each plate is equal to the cylinder's inside and outside circumference. For the two plates, the total weld length would be

$$\ell_w = 2 \left[ 2\pi \left( \frac{D}{2} + t \right) + 2\pi \frac{D}{2} \right] = 4\pi (D+t)$$ (16.3)

Given values for $D$ and $L$ (remember, thickness $t$ is fixed by regulations), Eqs. (16.1) through (16.3) provide a means to compute cost. Also recognize that when Eqs. (16.2) and (16.3) are substituted into Eq. (16.1), the resulting objective function is nonlinear in the unknowns.

Next, we can formulate the constraints. First, we must compute how much volume can be held within the finished tank,

$$V = \frac{\pi D^2}{4} L$$

This value must be equal to the desired volume. Thus, one constraint is

$$\frac{\pi D^2 L}{4} = V_o$$

where $V_o$ is the desired volume (m$^3$).

The remaining constraints deal with ensuring that the tank will fit within the dimensions of the truck bed,

+   $L \le L_{max}$
+   $D \le D_{max}$