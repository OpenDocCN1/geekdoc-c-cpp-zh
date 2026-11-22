Applying the guess \( x = x_0 e^{i\omega t} \) as a solution, we get the following matrix:

```
\(\begin{bmatrix} 2k - m_1\omega^2 & -k & 0 \\ -k & 2k - m_2\omega^2 & -k \\ 0 & -k & 2k - m_3\omega^2 \end{bmatrix} \begin{Bmatrix} x_{01} \\ x_{02} \\ x_{03} \end{Bmatrix} e^{i\omega t} = \begin{Bmatrix} 0 \\ 0 \\ 0 \end{Bmatrix}\)
```

Use MATLAB's `eig` command to solve for the eigenvalues of the \( k - m\omega^2 \) matrix above. Then use these eigenvalues to solve for the frequencies (\( \omega \)). Let \( m_1 = m_2 = m_3 = 1 \) kg, and \( k = 2 \) N/m.

![](bbox=[0.04, 0.26, 0.46, 0.38])

# Figure P27.26

27.27 The following nonlinear, parasitic ODE was suggested by Hornbeck (1975):

```
\(\frac{dy_1}{dt} = 5(y_1 - t^2)\)
```

If the initial condition is \( y_1(0) = 0.08 \), obtain a solution from \( t = 0 \) to 5:

+   (a) Analytically.

+   (b) Using the fourth-order RK method with a constant step size of 0.03125.
+   (c) Using the MATLAB function ODE45.
+   (d) Using the MATLAB function ODE23s.
+   (e) Using the MATLAB function ODE23tb.
+   Present your results in graphical form.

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