# EXAMPLE 25.6

# Comparison of Various Second-Order RK Schemes

Problem Statement. Use the midpoint method [Eq. (25.37)] and Ralston's method [Eq. (25.38)] to numerically integrate Eq. (PT7.13) f(x, y) = -x^3 + 12x^2 - 20x + 8.5

from x = 0 to x = 4 using a step size of 0.5. The initial condition at x = 0 is y = 1. Compare the results with the values obtained using another second-order RK algorithm, that is, the Heun method without corrector iteration (Table 25.3).

Solution. The first step in the midpoint method is to use Eq. (25.37a) to compute

```
k₁ = -2(0)³ + 12(0)² - 20(0) + 8.5 = 8.5
```

However, because the ODE is a function of x only, this result has no bearing on the second step—the use of Eq. (25.37b) to compute

```
k₂ = -2(0.25)³ + 12(0.25)² - 20(0.25) + 8.5 = 4.21875
```

Notice that this estimate of the slope is much closer to the average value for the interval (4.4375) than the slope at the beginning of the interval (8.5) that would have been used for Euler's approach. The slope at the midpoint can then be substituted into Eq. (25.37) to predict

```
y(0.5) = 1 + 4.21875(0.5) = 3.109375   εt = 3.4%
```

The computation is repeated, and the results are summarized in Fig. 25.14 and Table 25.3.

FIGURE 25.14 Comparison of the true solution with numerical solutions using three secondorder RK methods and Euler's method.

![](bbox=[0.38, 0.6, 0.8, 0.92])