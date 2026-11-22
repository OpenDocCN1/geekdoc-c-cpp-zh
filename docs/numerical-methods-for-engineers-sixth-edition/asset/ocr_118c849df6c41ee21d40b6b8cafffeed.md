| x | y1 | y2 |
|---|---|---|
| 0 | 4 | 6 |
| 0.5 | 3.115234 | 6.857670 |
| 1.0 | 2.426171 | 7.632106 |
| 1.5 | 1.889523 | 8.326886 |
| 2.0 | 1.471577 | 8.946865 |

# 25.4.3 Computer Algorithm for Solving Systems of ODEs

The computer code for solving a single ODE with Euler's method (Fig. 25.7) can be easily extended to systems of equations. The modifications include:

+   1. Inputting the number of equations, n.
+   2. Inputting the initial values for each of the n dependent variables.
+   3. Modifying the algorithm so that it computes slopes for each of the dependent variables.
+   4. Including additional equations to compute derivative values for each of the ODEs.
+   5. Including loops to compute a new value for each dependent variable.

Such an algorithm is outlined in Fig. 25.18 for the fourth-order RK method. Notice how similar it is in structure and organization to Fig. 25.7. Most of the differences relate to the fact that

+   1. There are n equations.
+   2. The added detail of the fourth-order RK method.

# EXAMPLE 25.11 Solving Systems of ODEs with the Computer

# Problem Statement.

A computer program to implement the fourth-order RK method for systems can be easily developed based on Fig. 25.18. Such software makes it convenient to compare different models of a physical system. For example, a linear model for a swinging pendulum is given by [recall Eq. (PT7.11)]

```
dy1/dx = y2 dy2/dx = -16.1y1
```

where y1 and y2 = angular displacement and velocity. A nonlinear model of the same system is [recall Eq. (PT7.9)]

```
dy3/dx = y4 dy4/dx = -16.1 sin(y3)
```

where y3 and y4 = angular displacement and velocity for the nonlinear case. Solve these systems for two cases: (a) a small initial displacement (y1 = y3 = 0.1 radians; y2 = y4 = 0) and (b) a large displacement (y1 = y3 = pi/4 = 0.785398 radians; y2 = y4 = 0).