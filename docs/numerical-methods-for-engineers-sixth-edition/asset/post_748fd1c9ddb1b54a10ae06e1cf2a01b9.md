
| x | y1 | y2 |
|---|---|---|
| 0 | 4 | 6 |
| 0.5 | 3.115234 | 6.857670 |
| 1.0 | 2.426171 | 7.632106 |
| 1.5 | 1.889523 | 8.326886 |
| 2.0 | 1.471577 | 8.946865 |

## 25.4.3 Computer Algorithm for Solving Systems of ODEs

The computer code for solving a single ODE with Euler's method (Fig. 25.7) can be easily extended to systems of equations. The modifications include:

- 1. Inputting the number of equations, n.
- 2. Inputting the initial values for each of the n dependent variables.
- 3. Modifying the algorithm so that it computes slopes for each of the dependent variables.
- 4. Including additional equations to compute derivative values for each of the ODEs.
- 5. Including loops to compute a new value for each dependent variable.

Such an algorithm is outlined in Fig. 25.18 for the fourth-order RK method. Notice how similar it is in structure and organization to Fig. 25.7. Most of the differences relate to the fact that

- 1. There are n equations.
- 2. The added detail of the fourth-order RK method.

## EXAMPLE 25.11 Solving Systems of ODEs with the Computer

### Problem Statement.

A computer program to implement the fourth-order RK method for systems can be easily developed based on Fig. 25.18. Such software makes it convenient to compare different models of a physical system. For example, a linear model for a swinging pendulum is given by [recall Eq. (PT7.11)]

```
dy1/dx = y2
dy2/dx = -16.1y1
```

where y1 and y2 = angular displacement and velocity. A nonlinear model of the same system is [recall Eq. (PT7.9)]

```
dy3/dx = y4
dy4/dx = -16.1 sin(y3)
```

where y3 and y4 = angular displacement and velocity for the nonlinear case. Solve these systems for two cases: (a) a small initial displacement (y1 = y3 = 0.1 radians; y2 = y4 = 0) and (b) a large displacement (y1 = y3 = pi/4 = 0.785398 radians; y2 = y4 = 0).

### (a) Main or “Driver” Program

```
Assign values for
n = number of equations
yi = initial values of n dependent
variables
xi = initial value independent
variable
xf = final value independent variable
dx = calculation step size
xout = output interval

x = xi
m = 0
Xp,x = x
DOFOR i = 1, n
Yp,i = yi
yi = yi
END DO
DO
xend = x + xout
IF (xend > xf) THEN xend = xf
h = dx
CALL Integrator (x, y, n, h, xend)
m = m + 1
Xp,x = x
DOFOR i = 1, n
Yp,i = yi
END DO
IF (x >= xf) EXIT
END DO
DISPLAY RESULTS
END
```

### (b) Routine to Take One Output Step

```
SUB Integrator (x, y, n, h, xend)
DO
IF (xend - x < h) THEN h = xend - x
CALL RK4 (x, y, n, h)
IF (x >= xend) EXIT
END DO
END SUB
```

### (c) Fourth-Order RK Method for a System of ODEs

```
SUB RK4 (x, y, n, h)
CALL Derivs (x, y, k1)
DOFOR i = 1, n
ym,i = yi + k1i * h / 2
END DO
CALL Derivs (x + h / 2, ym, k2)
DOFOR i = 1, n
ym,i = yi + k2i * h / 2
END DO
CALL Derivs (x + h / 2, ym, k3)
DOFOR i = 1, n
ye,i = yi + k3i * h
END DO
CALL Derivs (x + h, ye, k4)
DOFOR i = 1, n
slopei = (k1i + 2*(k2i+k3i)+k4i)/6
yi = yi + slopei * h
END DO
x = x + h
END SUB
```

### (d) Routine to Determine Derivatives

```
SUB Derivs (x, y, dy)
dy = ...
dy = ...
END SUB
```

## FIGURE 25.18

Pseudocode for the fourth-order RK method for systems.

![](img/fc7b42e05f5134f23c6670046af93d32_763_0.png)

### FIGURE 25.19

Solutions obtained with a computer program for the fourth-order RK method. The plots represent solutions for both linear and nonlinear pendulums with [a] small and [b] large initial displacements.

- Solution.

- (a) The calculated results for the linear and nonlinear models are almost identical (Fig. 25.19a). This is as expected because when the initial displacement is small, \(\sin(\theta) \cong \theta\).

- (b) When the initial displacement is \(\pi/4 = 0.785398\), the solutions are much different and the difference is magnified as time becomes larger and larger (Fig. 25.19b). This is expected because the assumption that \(\sin(\theta) = \theta\) is poor when theta is large.

## 25.5 ADAPTIVE RUNGE-KUTTA METHODS

To this point, we have presented methods for solving ODEs that employ a constant step size. For a significant number of problems, this can represent a serious limitation. For example, suppose that we are integrating an ODE with a solution of the type depicted in Fig. 25.20. For most of the range, the solution changes gradually. Such behavior suggests that a fairly large step size could be employed to obtain adequate results. However, for a localized region from x = 1.75 to x = 2.25, the solution undergoes an abrupt change. The practical consequence of dealing with such functions is that a very small step size would be required to accurately capture the impulsive behavior. If a constant step-size algorithm were employed, the smaller step size required for the region of abrupt change would have to be applied to the entire computation. As a consequence, a much smaller step size than necessary—and, therefore, many more calculations—would be wasted on the regions of gradual change.

![](img/fc7b42e05f5134f23c6670046af93d32_764_0.png)

### FIGURE 25.20

An example of a solution of an ODE that exhibits an abrupt change. Automatic step-size adjustment has great advantages for such cases.

Algorithms that automatically adjust the step size can avoid such overkill and hence be of great advantage. Because they “adapt” to the solution’s trajectory, they are said to have adaptive step-size control. Implementation of such approaches requires that an estimate of the local truncation error be obtained at each step. This error estimate can then serve as a basis for either lengthening or decreasing the step size.

Before proceeding, we should mention that aside from solving ODEs, the methods described in this chapter can also be used to evaluate definite integrals. As mentioned previously in the introduction to Part Six, the evaluation of the integral

```
I = \int_{a}^{b} f(x) \, dx
```

is equivalent to solving the differential equation

```
\frac{dy}{dx} = f(x)
```

for $y(b)$ given the initial condition $y(a) = 0$. Thus, the following techniques can be employed to efficiently evaluate definite integrals involving functions that are generally smooth but exhibit regions of abrupt change.

There are two primary approaches to incorporate adaptive step-size control into one-step methods. In the first, the error is estimated as the difference between two predictions using the same-order RK method but with different step sizes. In the second, the local truncation error is estimated as the difference between two predictions using different-order RK methods.

## 25.5.1 Adaptive RK or Step-Halving Method

Step halving (also called adaptive RK) involves taking each step twice, once as a full step and independently as two half steps. The difference in the two results represents an estimate of the local truncation error. If y1 designates the single-step prediction and y2 designates the prediction using the two half steps, the error Δ can be represented as

Δ = y2 - y1 (25.43)

In addition to providing a criterion for step-size control, Eq. (25.43) can also be used to correct the y2 prediction. For the fourth-order RK version, the correction is

y2 ← y2 + Δ/15 (25.44)

This estimate is fifth-order accurate.

## EXAMPLE 25.12 Adaptive Fourth-Order RK Method

### Problem Statement.

Use the adaptive fourth-order RK method to integrate y' = 4e^0.8x - 0.5y from x = 0 to 2 using h = 2 and an initial condition of y(0) = 2. This is the same differential equation that was solved previously in Example 25.5. Recall that the true solution is y(2) = 14.84392.

### Solution.

The single prediction with a step of h is computed as

y(2) = 2 + 1/6 [3 + 2(6.40216 + 4.70108) + 14.11105]2 = 15.10584

The two half-step predictions are

y(1) = 2 + 1/6 [3 + 2(4.21730 + 3.91297) + 5.945681]1 = 6.20104

and

y(2) = 6.20104 + 1/6 [5.80164 + 2(8.72954 + 7.99756) + 12.71283]1 = 14.86249

Therefore, the approximate error is

Ea = (14.86249 - 15.10584) / 15 = -0.01622

which compares favorably with the true error of

Et = 14.84392 - 14.86249 = -0.01857

The error estimate can also be used to correct the prediction

y(2) = 14.86249 - 0.01622 = 14.84627

which has an Et = -0.00235.
