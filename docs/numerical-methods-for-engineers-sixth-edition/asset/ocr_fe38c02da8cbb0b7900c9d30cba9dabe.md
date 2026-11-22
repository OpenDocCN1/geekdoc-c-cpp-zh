q = fuel consumption rate, and g = downward acceleration of gravity (assumed constant = 9.8 m/s²). If u = 1800 m/s, ms = 160,000 kg, and q = 2500 kg/s, use six-segment trapezoidal and Simpson's 1/3 rule, six-point Gauss quadrature, and O(h⁴) Romberg methods to determine how high the rocket will fly in 30 s. In addition, use numerical differentiation to generate a graph of acceleration as a function of time.

24.47 Referring to the data from Problem 20.57, find the strain rate using finite-difference methods. Use second-order accurate derivative finite-difference formulas and plot your results. Looking at the graph, it is apparent that there is some experimental startup error. Find the mean and standard deviation of the strain rate after eliminating the data points representing the experimental startup error.

24.48 Fully developed flow moving through a 40-cm diameter pipe has the following velocity profile:

| Radius, r, cm | 0.0 | 2.5 | 5.0 | 7.5 | 10.0 | 12.5 | 15.0 | 17.5 | 20.0 |
|---|---|---|---|---|---|---|---|---|---|
| Velocity, v, m/s | 0.914 | 0.890 | 0.847 | 0.795 | 0.719 | 0.543 | 0.427 | 0.204 | 0 |

Find the volume flow rate Q using the relationship \(Q = \int_0^R 2\pi r v dr\), where r is the radial axis of the pipe, v is the velocity. Solve the problem using two different approaches.

(a) Fit a polynomial curve to the velocity data and integrate analytically.
(b) Use multiple-application Simpson's 1/3 rule to integrate.
(c) Find the percent error using the integral of the polynomial fit as the more correct value.

24.49 Fully developed flow of a Bingham plastic fluid moving through a 12-in diameter pipe has the given velocity profile. The flow of a Bingham fluid does not shear the center core, producing plug flow in the region around the centerline.

| Radius, r, in | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Velocity, v, ft/s | 5.00 | 5.00 | 4.62 | 4.01 | 3.42 | 1.69 | 0.00 |

Find the total volume flow Q using the relationship \(Q = \int_0^R 2\pi r v dr + v_c A_c\), where r is the radial axis of the pipe, v is the velocity, vc is the velocity at the core, and Ac is the cross-sectional area of the plug. Solve the problem using two different approaches.

(a) Use a polynomial curve to the noncore data and integrate.
(b) Use multiple-application Simpson's rule to integrate.
(c) Find the percent error using the integral of the polynomial fit as the more correct value.

24.50 The enthalpy of a real gas is a function of pressure as described below. The data was taken for a real fluid. Estimate the enthalpy of the fluid at 400 K and 50 atm (evaluate the integral from 0.1 atm to 50 atm).

\(H \int_0^P (V - T (\frac{\partial V}{\partial T})_P) dP\)

| P, atm | T = 350 K | T = 400 K | T = 450 K |
|---|---|---|---|
| 0.1 | 220.1 | 250.7 | 282.5 |
| 5 | 4.2 | 4.5 | 5.23 |
| 10 | 2.1 | 2.5 | 2.7 |
| 20 | 1.35 | 1.49 | 1.55 |
| 25 | 1.1 | 1.2 | 1.24 |
| 30 | 0.90 | 0.99 | 1.03 |
| 40 | 0.68 | 0.75 | 0.78 |
| 45 | 0.61 | 0.675 | 0.7 |
| 50 | 0.54 | 0.6 | 0.62 |

24.51 Given the data below, find the isothermal work done on the gas as it is compressed from 23 L to 3 L (remember that \(W = - \int_{V_1}^{V_2} P dV\)).

| V, L | 3 | 8 | 13 | 18 | 23 |
|---|---|---|---|---|---|
| P, atm | 12.5 | 3.5 | 1.8 | 1.4 | 1.2 |

+   (a) Find the work performed on the gas numerically, using the 1-, 2-, and 4-segment trapezoidal rule.
+   (b) Compute the ratios of the errors in these estimates and relate them to the error analysis of the multiapplication trapezoidal rule discussed in Chap. 21.

24.52 The Rosin-Rammler-Bennet (RRB) equation is used to describe size distribution in fine dust. F(x) represents the cumulative mass of dust particles of diameter x and smaller, x' and n' are constants equal to 30 \(\mu\)m and 1.44, respectively. The mass density distribution f(x) or the mass of dust particles of a diameter x is found by taking the derivative of the cumulative distribution.

\(F(x) = 1 - e^{-(x/x')^n} \quad f(x) = \frac{dF(x)}{dx}\)

+   (a) Numerically calculate the mass density distribution f(x) and graph both f(x) and the cumulative distribution F(x).
+   (b) Using your results from part (a), calculate the mode size of the mass density distribution—that is, the size at which the derivative of f(x) is equal to zero.
+   (c) Find the surface area per mass of the dust \(S_m\) (cm²/g) using \(S_m = \frac{6}{\rho} \int_{d_{min}}^\infty \frac{f(x)}{x} dx\)