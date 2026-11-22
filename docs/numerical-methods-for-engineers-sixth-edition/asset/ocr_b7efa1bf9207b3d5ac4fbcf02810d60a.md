Stability of Multistep Methods. The superior accuracy of the Milne method exhibited in Examples 26.5 and 26.6 would be anticipated on the basis of the error terms for the predictors [Eqs. (26.42) and (26.46)] and the correctors [Eqs. (26.43) and (26.47)]. The coefficients for the Milne method, 14/45 and 1/90, are smaller than for the fourth-order Adams, 251/720 and 19/720. Additionally, the Milne method employs fewer function evaluations to attain these higher accuracies. At face value, these results might lead to the conclusion that the Milne method is superior and, therefore, preferable to the fourth-order Adams. Although this conclusion holds for many cases, there are instances where the Milne method performs unacceptably. Such behavior is exhibited in the following example.

# EXAMPLE 26.7 Stability of Milne's and Fourth-Order Adams Methods

Problem Statement. Employ Milne's and the fourth-order Adams methods to solve 

dy/dx = -y

with the initial condition that y = 1 at x = 0. Solve this equation from x = 0 to x = 10 using a step size of h = 0.5. Note that the analytical solution is y = e^-x.

Solution. The results, as summarized in Fig. 26.10, indicate problems with Milne's method. Shortly after the onset of the computation, the errors begin to grow and oscillate

# FIGURE 26.10 Graphical depiction of the instability of Milne's method.

![](bbox=[0.395, 0.525, 0.805, 0.935])