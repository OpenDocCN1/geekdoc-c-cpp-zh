| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| Iteration | h | f(h) | f'(h) | h_new | eps | |
| 1 | -radius | =C9^3-3*radius*C9^2+volume/Pi) | -3*C9^2+6*radius*C9 | =C9-D9/E9 | =ABS((F9-C9)/F9) | |

# FIGURE 7.12 Initialization row for the Newton-Raphson method.

to derive the slope, f\('(x). For the spherical tank, this is done by differentiating Equation 7.1 to give

\( f'(h) = 3h^2 - 6Rh \) (7.7)

The initialization row of the method is shown in Figure 7.12. The initial estimate of the solution is set to the radius of the tank, in other words, at 50% full of liquid. The formula for f(h) is the same as for bisection, but then a formula for f\('(h) is entered in cell E9. The Newton-Raphson formula is in cell F9, and the absolute relative error is computed in cell G9.

Figure 7.13 illustrates the implementation of the second, operational row and its copy down through iteration 5. The only change to the operational row is in the h cell with a pointer formula to the h_new value in the previous row. It is evident that the method converges rapidly with negligible error after the fourth iteration.

The case study conducted with the bisection method can now be modified by using a pointer formula to cell F13 (or F12) in the depth cell. We now see the advantage of the Newton-Raphson method here, taking only a few iterations to equal the precision of the bisection method.

However, there are two distinct disadvantages not directly evident here. First, convergence to a solution is not guaranteed for all problems, and, if the initial estimate is too far off, the method may diverge. For our example, if we pick an initial estimate very close to zero, Newton-Raphson is not successful. This is shown in Figure 7.14. A related disadvantage is that for functions with several real roots, the method can converge on different roots depending on the initial guess.

| Iteration | h | f(h) | f'(h) | h_new | eps |
|---|---|---|---|---|---|
| 1 | 1 | -59.014 | 75.000 | 4.21315 | 1.87E-01 |
| 2 | 4.21315 | 0.400 | -70.400 | 4.26942 | 1.32E-02 |
| 3 | 4.26942 | -0.000 | -73.111 | 4.26948 | 3.41E-07 |
| 4 | 4.26948 | 0.000 | -73.111 | 4.26948 | 1.60E-14 |
| 5 | 4.26948 | 0.000 | -73.111 | 4.26948 | 0.00E+00 |

# FIGURE 7.13 Operational row of the Newton-Raphson solution with five iterations of the method.