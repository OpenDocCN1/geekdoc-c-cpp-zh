
```
EIGENVALUE ANALYSIS
mm:= ( 5 -3 
    -100 301 )
aa:=eigenvals(mm)
aa = ( 3.989933 
    302.010067 )
bb:=eigenvec(mm, 3.989933)
bb = ( 0.947725 
    0.319088 )
cc:=eigenvecs(mm)
cc = ( -0.947725 0.0101 
    -0.319088 -0.999949 )
```

FIGURE 27.14 Mathcad screen to solve for the eigenvalues of a system of ODEs.

# PROBLEMS

27.1 A steady-state heat balance for a rod can be represented as d²T/dx² - 0.15T = 0 Obtain an analytical solution for a 10-m rod with T(0) = 240 and T(10) = 150.

27.2 Use the shooting method to solve Prob. 27.1.

27.3 Use the finite-difference approach with Δx = 1 to solve Prob. 27.1.

27.4 Use the shooting method to solve d²y/dx² - 2 dy/dx - y + x = 0 with the boundary conditions y(0) = 5 and y(20) = 8.

27.5 Solve Prob. 27.4 with the finite-difference approach using Δx = 2.

27.6 Use the shooting method to solve d²T/dx² - 1 x 10⁻⁷(T + 273)⁴ + 4(150 - T) = 0 (P27.6)

Obtain a solution for boundary conditions: T(0) = 200 and T(0.5) = 100.

27.7 Differential equations like the one solved in Prob. 27.6 can often be simplified by linearizing their nonlinear terms. For example, a first-order Taylor series expansion can be used to linearize the quartic term in Eq. (P27.6) as

```
1 x 10⁻⁷(T + 273)⁴ = 1 x 10⁻⁷(Ts + 273)³ (T - Ts)
```

where Ts is a base temperature about which the term is linearized. Substitute this relationship into Eq. (P27.6), and then solve the resulting linear equation with the finite-difference approach. Employ Ts = 150 and Δx = 0.01 to obtain your solution.

27.8 Repeat Example 27.4 but for three masses. Produce a plot like Fig. 27.6 to identify the principle modes of vibration. Change all the k’s to 240.

27.9 Repeat Example 27.6, but for five interior points (h = 3/6).

27.10 Use minors to expand the determinant of

$$ \begin{bmatrix} 2-\lambda & 8 & 10 \\ 8 & 4-\lambda & 5 \\ 10 & 5 & 7-\lambda \end{bmatrix} $$

27.11 Use the power method to determine the highest eigenvalue and corresponding eigenvector for Prob. 27.10.

27.12 Use the power method to determine the lowest eigenvalue and corresponding eigenvector for Prob. 27.10.

27.13 Develop a user-friendly computer program to implement the shooting method for a linear second-order ODE. Test the program by duplicating Example 27.1.

27.14 Use the program developed in Prob. 27.13 to solve Probs. 27.2 and 27.4.

27.15 Develop a user-friendly computer program to implement the finite-difference approach for solving a linear second-order ODE. Test it by duplicating Example 27.3.

27.16 Use the program developed in Prob. 27.15 to solve Probs. 27.3 and 27.5.

27.17 Develop a user-friendly program to solve for the largest eigenvalue with the power method. Test it by duplicating Example 27.7.

27.18 Develop a user-friendly program to solve for the smallest eigenvalue with the power method. Test it by duplicating Example 27.8.

27.19 Use the Excel solver to directly solve (that is, without linearization) Prob. 27.6 using the finite-difference approach. Employ $\Delta x = 0.1$ to obtain your solution.

27.20 Use MATLAB to integrate the following pair of ODEs from $t = 0$ to 100:

$$ \frac{dy_1}{dt} = 0.35y_1 - 1.6y_1y_2 \qquad \frac{dy_2}{dt} = 0.04y_1y_2 - 0.15y_2 $$

where $y_1 = 1$ and $y_2 = 0.05$ at $t = 0$. Develop a state-space plot ($y_1$ versus $y_2$) of your results.

27.21 The following differential equation was used in Sec. 8.4 to analyze the vibrations of an automobile shock absorber:

$$ 1.25 \times 10^6 \frac{d^2x}{dt^2} + 1 \times 10^5 \frac{dx}{dt} + 1.5 \times 10^5 x = 0 $$

Transform this equation into a pair of ODEs. (a) Use MATLAB to solve these equations from $t = 0$ to 0.4 for the case where $x = 0.5$, and $dx/dt = 0$ at $t = 0$. (b) Use MATLAB to determine the eigenvalues and eigenvectors for the system.

27.22 Use MATLAB or Mathcad to integrate

$$ \frac{dx}{dt} = -\sigma x + \sigma y $$
$$ \frac{dy}{dt} = rx - y - xz $$

$$ \frac{dz}{dt} = -bz + xy $$

where $\sigma = 10, b = 2.66667, \text{ and } r = 28$. Employ initial conditions of $x = y = z = 5$ and integrate from $t = 0$ to 20.

27.23 Use finite differences to solve the boundary-value ordinary differential equation

$$ \frac{d^2u}{dx^2} + 6\frac{du}{dx} - u = 2 $$

with boundary conditions $u(0) = 10$ and $u(2) = 1$. Plot the results of $u$ versus $x$. Use $\Delta x = 0.1$.

27.24 Solve the nondimensionalized ODE using finite difference methods that describe the temperature distribution in a circular rod with internal heat source $S$

$$ \frac{d^2T}{dr^2} + \frac{1}{r}\frac{dT}{dr} + S = 0 $$

over the range $0 \le r \le 1$, with the boundary conditions

$$ T(r = 1) = 1 \qquad \left. \frac{dT}{dr} \right|_{r=0} = 0 $$

For $S = 1, 10, \text{ and } 20 \text{ kN/m}^3$. Plot the temperature versus radius.

27.25 Derive the set of differential equations for a three mass-four spring system (Fig. P27.25) that describes their time motion. Write the three differential equations in matrix form,

[Acceleration vector] + [k/m matrix][displacement vector] $x = 0$

![](img/fc7b42e05f5134f23c6670046af93d32_827_0.png)

27.26 Consider the mass-spring system in Fig. P27.26. The frequencies for the mass vibrations can be determined by solving for the eigenvalues and by applying $M\ddot{x} + kx = 0$, which yields

$$ \begin{bmatrix} m_1 & 0 & 0 \\ 0 & m_2 & 0 \\ 0 & 0 & m_3 \end{bmatrix} \begin{Bmatrix} \ddot{x}_1 \\ \ddot{x}_2 \\ \ddot{x}_3 \end{Bmatrix} + \begin{bmatrix} 2k & -k & -k \\ -k & 2k & -k \\ -k & -k & 2k \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} 0 \\ 0 \\ 0 \end{Bmatrix} $$

![](img/fc7b42e05f5134f23c6670046af93d32_828_0.png)

Applying the guess \( x = x_0 e^{i\omega t} \) as a solution, we get the following matrix:

```
\(\begin{bmatrix} 2k - m_1\omega^2 & -k & 0 \\ -k & 2k - m_2\omega^2 & -k \\ 0 & -k & 2k - m_3\omega^2 \end{bmatrix} \begin{Bmatrix} x_{01} \\ x_{02} \\ x_{03} \end{Bmatrix} e^{i\omega t} = \begin{Bmatrix} 0 \\ 0 \\ 0 \end{Bmatrix}\)
```

Use MATLAB's `eig` command to solve for the eigenvalues of the \( k - m\omega^2 \) matrix above. Then use these eigenvalues to solve for the frequencies (\( \omega \)). Let \( m_1 = m_2 = m_3 = 1 \) kg, and \( k = 2 \) N/m.

![](img/fc7b42e05f5134f23c6670046af93d32_828_0.png)

Figure P27.26

27.27 The following nonlinear, parasitic ODE was suggested by Hornbeck (1975):

```
\(\frac{dy_1}{dt} = 5(y_1 - t^2)\)
```

If the initial condition is \( y_1(0) = 0.08 \), obtain a solution from \( t = 0 \) to 5:

- (a) Analytically.
- (b) Using the fourth-order RK method with a constant step size of 0.03125.
- (c) Using the MATLAB function ODE45.
- (d) Using the MATLAB function ODE23s.
- (e) Using the MATLAB function ODE23tb.
- Present your results in graphical form.

27.28 A heated rod with a uniform heat source can be modeled with the Poisson equation,

```
\(\frac{d^2T}{dx^2} = -f(x)\)
```

Given a heat source \( f(x) = 25 \) and the boundary conditions, \( T(x=0) = 40 \) and \( T(x=10) = 200 \), solve for the temperature distribution with (a) the shooting method and (b) the finite-difference method (\( \Delta x = 2 \)).

27.29 Repeat Prob. 27.28, but for the following heat source: \( f(x) = 0.12x^3 - 2.4x + 12x \).

27.30 Suppose that the position of a falling object is governed by the following differential equation,

```
\(\frac{d^2x}{dt^2} + \frac{c}{m} \frac{dx}{dt} - g = 0\)
```

where \( c \) is a first-order drag coefficient = 12.5 kg/s, \( m \) = mass = 70 kg, and \( g \) = gravitational acceleration = 9.81 m/s\(^2\). Use the shooting method to solve this equation for position and velocity given the boundary conditions, \( x(0) = 0 \) and \( x(12) = 500 \).

27.31 Repeat Example 27.3, but insulate the left end of the rod. That is, change the boundary condition at the left end of the rod to \( T(0) = 0 \).

# Case Studies: Ordinary Differential Equations

The purpose of this chapter is to solve some ordinary differential equations using the numerical methods presented in Part Seven. The equations originate from practical engineering applications. Many of these applications result in nonlinear differential equations that cannot be solved using analytic techniques. Therefore, numerical methods are usually required. Thus, the techniques for the numerical solution of ordinary differential equations are fundamental capabilities that characterize good engineering practice. The problems in this chapter illustrate some of the trade-offs associated with various methods developed in Part Seven.

Section 28.1 derives from a chemical engineering problem context. It demonstrates how the transient behavior of chemical reactors can be simulated. It also illustrates how optimization can be used to estimate parameters for ODEs.

Sections 28.2 and 28.3, which are taken from civil and electrical engineering, respectively, deal with the solution of systems of equations. In both cases, high accuracy is demanded, and as a consequence, a fourth-order RK scheme is used. In addition, the electrical engineering application also deals with determining eigenvalues.

Section 28.4 employs a variety of different approaches to investigate the behavior of a swinging pendulum. This problem also utilizes two simultaneous equations. An important aspect of this example is that it illustrates how numerical methods allow nonlinear effects to be incorporated easily into an engineering analysis.

## 28.1 USING ODES TO ANALYZE THE TRANSIENT RESPONSE OF A REACTOR (CHEMICAL/BIO ENGINEERING)

Background. In Sec. 12.1, we analyzed the steady state of a series of reactors. In addition to steady-state computations, we might also be interested in the transient response of a completely mixed reactor. To do this, we have to develop a mathematical expression for the accumulation term in Eq. (12.1).

Accumulation represents the change in mass in the reactor per change in time. For a constant-volume system, it can simply formulated as

Accumulation = V \frac{dc}{dt}
