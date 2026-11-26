easy to integrate in an exact way, as a first exercise. It allows us to define a method and to develop some techniques that will be useful to analyze more interesting physical systems.

We discuss the properties of a number of integration algorithms. The list of names of algorithms is impressive: Euler, Euler-Cromer, interior-point, mid-point, Verlet, velocity Verlet, predictor-corrector, Runge-Kutta.

The numerical integration allows one to reconstruct the system trajectory in its phase space. Starting from the initial conditions at a time $t_0$ and incrementing the time variable with small steps, we obtain the system trajectory, i.e., its position and velocity for a discrete sequence of times included in the interesting time interval. Our main goal is to understand how to judge an algorithm performance, and how to chose the appropriate parameters to optimize its accuracy.

In Chapter 8 we introduced some basic elements of numerical integration. In this section we elaborate this subject further. The basis of any numerical integration consists in approximating the infinitesimal calculus formalism with finite differences. In some way we travel along the road introducing the infinitesimal calculus moving in the opposite direction, in the hope that this will allow us to enhance our understanding of the most important mechanisms. We are approximating time derivatives and we want to evaluate how efficient this is. A second important issue, as we already mentioned, is to check how the conservation laws, valid in the continuous theory, are violated in the numerical integration. We verify here this aspect by considering as an important example the energy of the system.

In one spatial dimension, defining $\phi(t) \equiv \frac{F(t)}{m}$, Newton equations are of the form

\(\ddot{x}(t) = \phi(t) .\)

This second order differential equation can be rewritten as a system of two coupled first order differential equations:

\(\begin{cases} \dot{v}(t) = \phi(t) , \\ \dot{x}(t) = v(t) . \end{cases}\) (9.5)

It is easy to check, by deriving the second equation and substituting it into the first one, that these two formulations are equivalent. Indeed in the first order formulation both first order equations allow for an arbitrary constant, so that we have, as in the first case, two free constants. We will discuss here the second formulation, as it is easier to resolve these equations numerically.

To study these equations with a computer we need to discretize the time variable. We consider very small, though finite, time increments $\Delta t$, and we