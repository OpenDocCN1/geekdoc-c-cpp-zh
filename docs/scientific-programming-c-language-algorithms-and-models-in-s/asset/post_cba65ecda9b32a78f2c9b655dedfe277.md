
relevant equations. Next, we discuss the numerical integration algorithms and we introduce new and stimulating questions that one can ask thanks to the potential of numerical calculus. We should not act too fast though: indeed, it is important that we proceed in small steps.

The harmonic oscillator is the starting point of many models and fundamental theories in physics. The harmonic oscillator can be solved exactly, which is rarely the case for more complex physical models. The motions repeating themselves belong to the class of the so-called periodic or harmonic motions. Oscillators are physical systems characterized by periodic motions between two points in space. Probably the most important model in which the harmonic oscillator plays a fundamental role is the one of the oscillations of atoms in solids (together with field theory).

A generic equilibrium point of a physical system can often be approximated by a parabolic behavior: the Taylor expansion around a function minimum does not include a first order term. In this case, if we consider the dominating term near the minimum, we basically approximate the system behavior with the one of a harmonic oscillator. Such an approximation may be sufficient to describe motions close to the potential energy minimum.

We consider a body of mass $m$ connected to a spring (Figure 9.1). We identify the origin of the axis $x$ with the position in which the body is at rest. In this way, $x$ is the variable defining the displacement from the mass point of equilibrium. The body moves without any friction, while a spring tries to pull it back to the point where it is at rest, $x = 0$, i.e., the body equilibrium point. The force acting on the body is an elastic restoring force:

$F = -K x,$

where $K$ is the (positive) elastic constant, measuring how rigid the spring is. The negative sign is very important and indicates that we are dealing with a restoring force. As we are treating a one-dimensional problem we do not include the vectorial symbols appearing in problems defined in more than one dimension.

In order to understand how the system moves we consider Newton equations. Namely, if the system mass is constant in time, we have that

$F(t) = m \ a(t) \ . \quad (9.1)$

This is an extremely important relation, telling us that two measurable quantities (a force and an acceleration) are linked to each other by a proportionality constant, namely the mass, which is exactly the body gravitational mass. More explicitly, the relation tells us that

$\frac{d^2x(t)}{dt^2} = -\omega_0^2 \ x(t) \ , \quad (9.2)$

![](img/570d1241c963f2cc16893c13be889b10_269_0.png)

Fig. 9.1 A first easy diagram. A mass m oscillates without any friction along the x-direction, connected to a spring with elastic constant K.

where we defined

$\omega_0^2 \equiv \frac{K}{m}$ .

The dimensions of $\omega_0^2$ are $[T^{-2}]$, i.e., the dimensions of the square of an inverse time (remember that it is always very important to use dimensional analysis), and its square root has the same dimensions of a frequency. So, we have that

$\ddot{x}(t) = -\omega_0^2 x(t) .$ (9.3)

This is the definition of a simple harmonic motion. The differential equation (9.3) is very easily solved. Its general solution is of the form

$x(t) = A \cos(\omega_0 t + \delta) ,$ (9.4)

where $A$ and $\delta$ are two constants determined by the motion initial conditions (this is a second order differential equation, so we have two constants). $A$ is the motion amplitude, $\delta$ is the phase at time zero. Note that the cosine argument is expressed in radians.

## Exercise 9.1 - A simple check

This is a very simple exercise. Verify that (9.4) solves (9.2). To do this you can simply substitute the former in the latter. Also consider some other differential equations describing other simple physical systems.

The initial conditions of the problem can be given in different ways. For example, $A$ and $\delta$ can be substituted by an initial position and velocity:

$(A, \delta) \longleftrightarrow \left( x_0, v_0 = \left. \frac{dx}{dt} \right|_{t=t_0} \right) .$

The harmonic oscillator motion is periodic. The period $T$ can be determined from the condition

$x(t+T) = x(t)$ ,

where $T$ is chosen as the minimum time after which the motion is repeated. In our case

$A \cos \left( \omega_0 \left( t + \frac{2\pi}{\omega_0} \right) + \delta \right) = A \cos \left( \omega_0 t + \delta \right)$ .

This implies that

$T = \frac{2\pi}{\omega_0} = 2\pi \sqrt{\frac{m}{K}}$ .

The frequency

$\nu \equiv \frac{1}{T}$

is the number of cycles completed per unit of time. Note that the period $T$ does not depend on $A$ and $\delta$ (or, equivalently, on $x_0$ and $v_0$), but only on the ratio $\frac{K}{m}$. Even if, formally speaking, we included two parameters, $m$ and $K$, in our equation of motion, the latter only depends on a specific combination of $m$ and $K$, namely their ratio.

The harmonic oscillator energy $E$ consists of a kinetic term $\mathcal{T}$ and a potential term $\mathcal{V}$. Its energy does not vary with time:

$E = \text{constant} = \mathcal{T}(t) + \mathcal{V}(t) = \frac{m v(t)^2}{2} + \frac{K x(t)^2}{2}$ .

This conservation law is violated in our numeric integration (which is necessarily based on a finite time integration steps). Checking whether or not this conservation law is violated is precisely one of the ways we can use to verify how well the integration algorithm performs. The knowledge of whether there exists a conserved quantity in the original differential equations (which is not necessarily the energy: think for example of the angular momentum, or of any other conserved quantity, i.e., one of the motion integrals) is a very important tool to check the consistency of a numerical approach.

## 9.2 Integration algorithms

We now study how to numerically integrate the equations of motion characterizing a physical system. We consider the simple harmonic oscillator,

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
