| Displacement, m | 0.10 | 0.17 | 0.27 | 0.35 | 0.39 | 0.42 | 0.43 | 0.44 |
|---|---|---|---|---|---|---|---|---|
| Force, 10^4 N | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 |

20.44 Bessel functions often arise in advanced engineering analyses such as the study of electric fields. These functions are usually not amenable to straightforward evaluation and, therefore, are often compiled in standard mathematical tables. For example,

| x | 1.8 | 2 | 2.2 | 2.4 | 2.6 |
|---|---|---|---|---|---|
| J1(x) | 0.5815 | 0.5767 | 0.556 | 0.5202 | 0.4708 |

Estimate J1(2.1), (a) using an interpolating polynomial and (b) using cubic splines. Note that the true value is 0.568292.

20.45 The population (p) of a small community on the outskirts of a city grows rapidly over a 20-year period:

| t | 0 | 5 | 10 | 15 | 20 |
|---|---|---|---|---|---|
| p | 100 | 200 | 450 | 950 | 2000 |

As an engineer working for a utility company, you must forecast the population 5 years into the future in order to anticipate the demand for power. Employ an exponential model and linear regression to make this prediction.

# Mechanical/Aerospace Engineering

20.46 Based on Table 20.4, use linear and quadratic interpolation to compute Q for D = 1.23 ft and S = 0.001 ft/ft. Compare your results with the same value computed with the formula derived in Sec. 20.4.

20.47 Reproduce Sec. 20.4, but develop an equation to predict slope as a function of diameter and flow. Compare your results with the formula from Sec. 20.4 and discuss your results.

20.48 Dynamic viscosity of water μ(10^-3 N · s/m^2) is related to temperature T (°C) in the following manner:

| T | 0 | 5 | 10 | 20 | 30 | 40 |
|---|---|---|---|---|---|---|
| μ | 1.787 | 1.519 | 1.307 | 1.002 | 0.7975 | 0.6529 |

+   (a) Plot this data.
+   (b) Use interpolation to predict μ at T = 7.5°C.
+   (c) Use polynomial regression to fit a parabola to the data in order to make the same prediction.

20.49 Hooke's law, which holds when a spring is not stretched too far, signifies that the extension of the spring and the applied force are linearly related. The proportionality is parameterized by the spring constant k. A value for this parameter can be established

![](bbox=[0.5, 0.2, 0.93, 0.55])

Figure P20.49 Plot of force (in 10^4 newtons) versus displacement (in meters) for the spring from the automobile suspension system.

experimentally by placing known weights onto the spring and measuring the resulting compression. Such data were contained in Table P20.49 and plotted in Fig. P20.49. Notice that above a weight of 40 x 10^4 N, the linear relationship between the force and displacement breaks down. This sort of behavior is typical of what is termed a “hardening spring.” Employ linear regression to determine a value of k for the linear portion of this system. In addition, fit a nonlinear relationship to the nonlinear portion.

20.50 Repeat Prob. 20.49 but fit a power curve to all the data in Table P20.49. Comment on your results.

20.51 The distance required to stop an automobile consists of both thinking and braking components each of which is a function of its speed. The following experimental data was collected to quantify this relationship. Develop a best-fit equation for both the thinking