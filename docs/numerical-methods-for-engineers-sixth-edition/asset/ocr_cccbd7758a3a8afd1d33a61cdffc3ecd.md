from x = 0 to x = 4 with a step size of 0.5. The initial condition at x = 0 is y = 1. Recall that the exact solution is given by Eq. (PT7.16):
y = -0.5x^4 + 4x^3 - 10x^2 + 8.5x + 1

Solution. Equation (25.2) can be used to implement Euler's method:
y(0.5) = y(0) + f(0, 1)0.5
where y(0) = 1 and the slope estimate at x = 0 is
f(0, 1) = -2(0)^3 + 12(0)^2 - 20(0) + 8.5 = 8.5
Therefore,
y(0.5) = 1.0 + 8.5(0.5) = 5.25

The true solution at x = 0.5 is
y = -0.5(0.5)^4 + 4(0.5)^3 - 10(0.5)^2 + 8.5(0.5) + 1 = 3.21875
Thus, the error is
E_t = true - approximate = 3.21875 - 5.25 = -2.03125
or, expressed as percent relative error, ε_t = -63.1%. For the second step,
y(1) = y(0.5) + f(0.5, 5.25)0.5
= 5.25 + [-2(0.5)^3 + 12(0.5)^2 - 20(0.5) + 8.5]0.5
= 5.875

The true solution at x = 1.0 is 3.0, and therefore, the percent relative error is -95.8%. The computation is repeated, and the results are compiled in Table 25.1 and Fig. 25.3. Note that,

**TABLE 25.1** Comparison of true and approximate values of the integral of
y' = -2x^3 + 12x^2 - 20x + 8.5, with the initial condition that y = 1 at x = 0.
The approximate values were computed using Euler's method with a step size
of 0.5. The local error refers to the error incurred over a single step. It is
calculated with a Taylor series expansion as in Example 25.2. The global
error is the total discrepancy due to past as well as present steps.

| x | y_true | y_Euler | Global | Local |
|---|---|---|---|---|
| 0 | 1.000000 | 1.000000 | | |
| 0.5 | 3.21875 | 5.25000 | -63.1 | -63.1 |
| 1.0 | 3.00000 | 5.87500 | -95.8 | -28.0 |
| 1.5 | 2.21875 | 5.12500 | -131.0 | -1.41 |
| 2.0 | 2.000000 | 4.50000 | -125.0 | 20.5 |
| 2.5 | 2.71875 | 4.75000 | -74.7 | 17.3 |
| 3.0 | 4.000000 | 5.87500 | 46.9 | 4.0 |
| 3.5 | 4.71875 | 7.12500 | -51.0 | -11.3 |
| 4.0 | 3.000000 | 7.000000 | -133.3 | -53.0 |