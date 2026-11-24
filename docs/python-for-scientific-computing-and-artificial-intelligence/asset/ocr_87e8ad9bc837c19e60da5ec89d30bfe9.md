# 7.3 The chemical rate equations for the Chapman cycle modeling the production of ozone are

O2 + hv → O + O, Rate = k1,
O2 + O + M → O3 + M, Rate = k2,
O3 + hv → O2 + O, Rate = k3,
O + O3 → O2 + O2, Rate = k4,

where O is a singlet, O2 is oxygen and O3 is ozone. The reaction rate equations for species x = [O], y = [O2] and z = [O3] are

ẋ = 2k1y + k3z - k2xy[M] - k4xz,
ẏ = k2z + 2k4xz - k1y - k2xy[M],
ż = k2xy[M] - k3z - k4xz.

This is another stiff system of ODEs. Given that [M] = 9e17, k1 = 3e-12, k2 = 1.22e-33, k3 = 5.5e-4, k4 = 6.86e-16 x(0) = 4e16, y(0) = 2e16 and z(0) = 2e16, show that the steady-state reached is [O] = 4.6806e7, [O2] = 6.999e16 and [O3] = 6.5339e12.

# 7.4 Use Python to reproduce Figure 7.4 by adding equation (7.7) into the mix.

Readers should note that there are also other chemical ion equations which need to be considered.

Solutions to the Exercises may be found here:

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

# FURTHER READING

+   [1] Ayugo, P.C., Ezungwu, M.I. and Eze, F.I. (2020). Principle of common-ion effect and its applications in chemistry. J. Chem. Lett. 1(3), 77-83.
+   [2] Bray, W.C. and Liebhafsky, H.A. (1931). Reactions involving hydrogen peroxide and iodide ion. J. of the Amer. Chem. Soc. 53, 38-44.
+   [3] Briggs, T.S. and Rauscher W.C. (1976). An oscillating iodine clock. J. Chem. Ed. 50, 496.
+   [4] Field, R. and Burger, M. (1985). Oscillations and Travelling Waves in Chemical Systems. Wiley, New York.
+   [5] Houston, P.L. (2006). Chemical Kinetics and Reaction Dynamics. Independently published.
+   [6] Patil, M.K. and Patil, S.S.M. (2020). Chemical Kinetics and Photochemistry. Dover Publications, New York.