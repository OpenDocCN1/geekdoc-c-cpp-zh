(b) 4.43. Discuss and use graphical and analytical methods to explain any peculiarities in your results.

# 6.5 Determine the lowest real root of f(x) = -12 - 21x + 18x^2 - 2.4x^3: (a) graphically and (b) using the secant method to a value of εs, corresponding to three significant figures.

# 6.7 Locate the first positive root of f(x) = sin x + cos(1 + x^2) - 1 where x is in radians. Use four iterations of the secant method with initial guesses of (a) x_{-1} = 1.0 and x_i = 3.0: (b) x_{-1} = 1.5 and x_i = 2.5, and (c) x_{-1} = 1.5 and x_i = 2.25 to locate the root. (d) Use the graphical method to explain your results.

# 6.8 Determine the real root of x^3 - x = 80, with the modified secant method to within εs = 0.1% using an initial guess of x_0 = 3.5 and δ = 0.01.

# 6.9 Determine the highest real root of f(x) = 0.95x^3 - 5.9x^2 + 1.09x + 6:
(a) Graphically;
(b) Using the Newton-Raphson method (three iterations, x_i = 3.5).
(c) Using the secant method (three iterations, x_{i-1} = 2.5 and x_i = 3.5).
(d) Using the modified secant method (three iterations, x_i = 3.5, δ = 0.01).

# 6.10 Determine the lowest positive root of f(x) = 8 sin(x)e^{-x} - 1:
(a) Graphically.
(b) Using the Newton-Raphson method (three iterations, x_i = 0.3).
(c) Using the secant method (five iterations, x_{i-1} = 0.5 and x_i = 0.4).
(d) Using the modified secant method (three iterations, x_i = 0.3, δ = 0.01).

# 6.11 Use the Newton-Raphson method to find the root of f(x) = -0.5x^4 - (x - 2) Employ initial guesses of (a) 2, (b) 6, and (c) 8. Explain your results.

# 6.12 Given f(x) = -2x^6 - 1.5x^4 + 10x + 2 Use a root location technique to determine the maximum of this function. Perform iterations until the approximate relative error falls below 5%. If you use a bracketing method, use initial guesses of x_l = 0 and x_u = 1. If you use the Newton-Raphson or modified secant method, use an initial guess of x_i = 1. If you use the secant method, use initial guesses of x_{i-1} = 0 and x_i = 1. Assuming that convergence is not an issue, choose the technique that is best suited to this problem. Justify your choice.

# 6.13 You must determine the root of the following easily differentiable function, e^{0.5x} = 5 - 5x

Pick the best numerical technique, justify your choice and then use that technique to determine the root. Note that it is known that for positive initial guesses, all techniques except fixed-point iteration will eventually converge. Perform iterations until the approximate relative error falls below 2%. If you use a bracketing method, use initial guesses of x_l = 0 and x_u = 2. If you use the Newton-Raphson or the modified secant method, use an initial guess of x_i = 0.7. If you use the secant method, use initial guesses of x_{i-1} = 0 and x_i = 2.

# 6.14 The function x^2 - 2x^2 - 4x + 8 has a double root at x = 2. Use (a) the standard Newton-Raphson [Eq. (6.6)], (b) the modified Newton-Raphson [Eq. (6.12)], and (c) the modified Newton-Raphson [Eq. (6.16)] to solve for the root at x = 2. Compare and discuss the rate of convergence using an initial guess of x_0 = 1.2.

# 6.15 Determine the roots of the following simultaneous nonlinear equations using (a) fixed-point iteration and (b) the Newton-Raphson method:
y = -x^2 + x + 0.75
y + 5xy = x^2

# 6.16 Employ initial guesses of x = y = 1.2 and discuss the results.

# 6.16 Determine the roots of the simultaneous nonlinear equations:
(x - 4)^2 + (y - 4)^2 = 5
x^2 + y^2 = 16

Use a graphical approach to obtain your initial guesses. Determine refined estimates with the two-equation Newton-Raphson method described in Sec. 6.6.2.

# 6.17 Repeat Prob. 6.16 except determine the positive root of
y = x + 1
y = 2 cos x

# 6.18 A mass balance for a pollutant in a well-mixed lake can be written as
d/dt (Vc) = W - Qc - kV√c
Given the parameter values V = 1 x 10^3 m^3, Q = 1 x 10^3 m^3/yr, W = 1 x 10^2 g/yr, and k = 0.25 m^{0.5}/yr^{0.5}, use the modified secant method to solve for the steady-state concentration. Employ an initial guess of c = 4 g/m^3 and δ = 0.5. Perform three iterations and determine the percent relative error after the third iteration.

# 6.19 For Prob. 6.18, the root can be located with fixed-point iteration as
c = \left( \frac{W - Qc}{kV} \right)^2
or as
c = \frac{W - kV\sqrt{c}}{Q}