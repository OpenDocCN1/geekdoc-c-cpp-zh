
- (a) analytically;
- (b) single application of the trapezoidal rule;
- (c) multiple-application trapezoidal rule, with n = 2 and 4;
- (d) single application of Simpson’s 1/3 rule;
- (e) multiple-application Simpson’s 1/3 rule, with n = 4;
- (f) single application of Simpson’s 3/8 rule;
- and (g) multiple-application Simpson’s rule, with n = 5. For each of the numerical estimates (b) through (g), determine the percent relative error based on (a).

## 21.13 Evaluate the following integral:

\(\int_{-2}^4 (1 - x - 4x^3 + 2x^5) dx\)

- (a) analytically;
- (b) single application of the trapezoidal rule;
- (c) composite trapezoidal rule, with n = 2 and 4;
- (d) single application of Simpson’s 1/3 rule;
- (e) Simpson’s 3/8 rule; and
- (f) Boole’s rule. For each of the numerical estimates (b) through (f) determine the percent relative error based on (a).

## 21.14 Integrate the following function analytically and using the trapezoidal rule, with n = 1, 2, 3, and 4:

\(\int_1^2 (x + 1/x)^2 dx\)

Use the analytical solution to compute true percent relative errors to evaluate the accuracy of the trapezoidal approximations.

## 21.15 Integrate the following function both analytically and using Simpson’s rules, with n = 4 and 5. Discuss the results.

\(\int_{-3}^5 (4x - 3)^2 dx\)

## 21.16 Integrate the following function both analytically and numerically. Use both the trapezoidal and Simpson’s 1/3 rules to numerically integrate the function. For both cases, use the multiple-application version, with n = 4. Compute percent relative errors for the numerical results.

\(\int_0^3 x^2 e^x dx\)

## 21.17 Integrate the following function both analytically and numerically. For the numerical evaluations use (a) a single application of the trapezoidal rule, (b) Simpson’s 1/3 rule, (c) Simpson’s 3/8 rule, (d) Boole’s rule, (e) the midpoint method, (f) the 3-segment-2-point open integration formula, and (g) the 4-segment-3-point open integration formula. Compute percent relative errors for the numerical results.

\(\int_0^1 5x^4 dx\)

## 21.18 Integrate the following function both analytically and numerically. For the numerical evaluations use (a) single application of the trapezoidal rule; (b) Simpson’s 1/3 rule; (c) Simpson’s 3/8 rule; and (d) multiple application of Simpson’s rules, with n = 5; (e) Boole’s rule; (f) the midpoint method; (g) the 3-segment-2-point open integration formula; and (h) the 4-segment-3-point open integration formula.

\(\int_0^3 (5 + 3 \cos x) dx\)

## 21.9 Compute percent relative errors for the numerical results.

## 21.9 Suppose that the upward force of air resistance on a falling object is proportional to the square of the velocity. For this case, the velocity can be computed as

\(v(t) = \sqrt{\frac{gm}{c_d}} \tanh\left(\sqrt{\frac{gc_d}{m}}t\right)\)

where \(c_d\) = a second-order drag coefficient. (a) If \(g = 9.8 m/s^2\), \(m = 68.1 kg\) and \(c_d = 0.25 kg/m\), use analytical integration to determine how far the object falls in 10 s. (b) Make the same evaluation, but evaluate the integral with the multiple-segment trapezoidal rule. Use a sufficiently high n that you get three significant digits of accuracy.

| x | 0 | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 |
|---|---|---|---|---|---|---|
| f(x) | 1 | 8 | 4 | 3.5 | 5 | 1 |

## 21.10 Evaluate the integral of the following tabular data with (a) the trapezoidal rule and (b) Simpson’s rules:

| x | -2 | 0 | 2 | 4 | 6 | 8 | 10 |
|---|---|---|---|---|---|---|---|
| f(x) | 35 | 5 | -10 | 2 | 5 | 3 | 20 |

## 21.11 Evaluate the integral of the following tabular data with (a) the trapezoidal rule and (b) Simpson’s rules:

## 21.12 Determine the mean value of the function.

\(f(x) = -46 + 45.4x - 13.8x^2 + 1.71x^3 - 0.0729x^4\)

between x = 2 and 10 by (a) graphing the function and visually estimating the mean value, (b) using Eq. (PT.6.4) and the analytical evaluation of the integral, and (c) using Eq. (PT.6.4) and a five-segment version of Simpson’s rule to estimate the integral. Calculate the relative percent error.

| x | 0 | 0.05 | 0.15 | 0.25 | 0.35 | 0.475 | 0.6 |
|---|---|---|---|---|---|---|---|
| f(x) | 2 | 1.8555 | 1.5970 | 1.3746 | 1.1831 | 0.9078 | 0.8131 |

## 21.13 The following function \(f(x) = 2e^{-1.5x}\) can be used to generate the following table of unequally spaced data:

Evaluate the integral from a = 0 to b = 0.6 using (a) analytical means, (b) the trapezoidal rule, and (c) a combination of the trapezoidal and Simpson’s rules; employ Simpson’s rules wherever possible to obtain the highest accuracy. For (b) and (c), compute the percent relative error (\(\epsilon_t\)).

## 21.14 Evaluate the following double integral:

\(\int_{-2}^2 \int_0^4 (x^3 - 3y^2 + xy^3) dx dy\)

(a) analytically; (b) using a multiple-application trapezoidal rule, with n = 2; and (c) using single applications of Simpson's 1/3 rule. For (b) and (c), compute the percent relative error εt.

## 21.15 Evaluate the following triple integral (a) analytically and (b) using single applications of Simpson's 1/3 rule. For (b) compute the percent relative error (εt).

\(\int_2^3 \int_1^2 \int_0^4 (x^3 - 3yx) \, dx \, dy \, dz\)

## 21.16 Develop a user-friendly computer program for the multiple-application trapezoidal rule based on Fig. 21.9. Test your program by duplicating the computation from Example 21.2.

## 21.17 Develop a user-friendly computer program for the multiple-application version of Simpson's rule based on Fig. 21.13c. Test it by duplicating the computations from Example 21.5.

## 21.18 Develop a user-friendly computer program for integrating unequally spaced data based on Fig. 21.15b. Test it by duplicating the computation from Example 21.8.

## 21.19 The following data was collected for a cross-section of a river (y = distance from bank, H = depth and U = velocity):

| y, m | 0 | 1 | 3 | 5 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|
| H, m | 0 | 1 | 1.5 | 3 | 3.5 | 3.2 | 2 | 0 |
| U, m/s | 0 | 0.1 | 0.12 | 0.2 | 0.25 | 0.3 | 0.15 | 0 |

Use numerical integration to compute the (a) average depth, (b) cross-sectional area, (c) average velocity, and (d) the flow rate. Note that the cross-sectional area (A) and the flow rate (Q) can be computed as

\(A_c = \int_0^y H(y) \, dy \qquad Q = \int_0^y H(y)U(y) \, dy\)

## 21.20 The outflow concentration from a reactor is measured at a number of times over a 24-hr period:

| t, hr | 0 | 1 | 5.5 | 10 | 12 | 14 | 16 | 18 | 20 | 24 |
|---|---|---|---|---|---|---|---|---|---|---|
| c, mg/L | 1 | 1.5 | 2.3 | 2.1 | 4 | 5 | 5.5 | 5 | 3 | 1.2 |

The flow rate for the outflow in m³/s can be computed with the following equation:

\(Q(t) = 20 + 10 \sin \left( \frac{2\pi}{24} (t - 10) \right)\)

Use the best numerical integration method to determine the flow-weighted average concentration leaving the reactor over the 24-hr period.

\(\bar{c} = \frac{\int_0^{24} Q(t)c(t) \, dt}{\int_0^{24} Q(t) \, dt}\)

## 21.21 An 11-m beam is subjected to a load, and the shear force follows the equation

\(V(x) = 5 + 0.25x^2\)

where V is the shear force and x is length in distance along the beam. We know that V = dM/dx, and M is the bending moment. Integration yields the relationship

\(M = M_0 + \int_0^x V \, dx\)

If M0 is zero and x = 11, calculate M using (a) analytical integration, (b) multiple-application trapezoidal rule, and (c) multiple-application Simpson's rules. For (b) and (c) use 1-m increments.

## 21.22 The work produced by a constant temperature, pressure-volume thermodynamic process can be computed as

\(W = \int p \, dV\)

Where W is work, p is pressure, and V is volume. Using a combination of the trapezoidal rule, Simpson's 1/3 rule, and Simpson's 3/8 rule, use the following data to compute the work in kJ (kJ = kN · m):

| Pressure [kPa] | 336 | 294.4 | 266.4 | 260.8 | 260.5 | 249.6 | 193.6 | 165.6 |
|---|---|---|---|---|---|---|---|---|
| Volume [m³] | 0.5 | 2 | 3 | 4 | 6 | 8 | 10 | 11 |

## 21.23 Determine the distance traveled for the following data:

| t, min | 1 | 2 | 3.25 | 4.5 | 6 | 7 | 8 | 9 | 9.5 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| v, m/s | 5 | 6 | 5.5 | 7 | 8.5 | 8 | 6 | 7 | 7 | 5 |

(a) Use the trapezoidal rule, (b) the best combination of the trapezoidal and Simpson's rules, and (c) analytical integrating second- and third-order polynomials determined by regression.

## 21.24 The total mass of a variable density rod is given by

\(m = \int_0^L \rho(x) A_c(x) \, dx\)

where m = mass, \(\rho(x)\) = density, \(A_c(x)\) = cross-sectional area, x = distance along the rod and L = the total length of the rod. The following data has been measured for a 10-m length rod. Determine the mass in kilograms to the best possible accuracy.

| x, m | 0 | 2 | 3 | 4 | 6 | 8 | 10 |
|---|---|---|---|---|---|---|---|
| \(\rho, g/cm^3\) | 4.00 | 3.95 | 3.89 | 3.80 | 3.60 | 3.41 | 3.30 |
| \(A_c, cm^2\) | 100 | 103 | 106 | 110 | 120 | 133 | 150 |

## 21.25 A transportation engineering study requires that you determine the number of cars that pass through an intersection traveling during morning rush hour. You stand at the side of the road and count the number of cars that pass every 4 minutes at several times
