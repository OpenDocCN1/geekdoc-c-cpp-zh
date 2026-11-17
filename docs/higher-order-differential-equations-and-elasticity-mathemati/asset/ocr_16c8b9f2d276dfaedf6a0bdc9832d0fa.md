coefficients and non-linear equations. Next are considered second-order equations (section 5.6). A second-order differential equation can always be reduced to a first-order differential equation (subsection 5.6.1) that may or may not be easier to solve. The cases when the reduction of a second-order differential equation to first-order leads to an easier integration, for example by quadratures, includes missing: (i) independent variable (subsection 5.6.2); (ii) also the slope (subsection 5.6.3); (iii) instead the dependent variable (subsection 5.6.4).

# 5.6.1 Reduction of Second-Order to First-Order Differential Equation

Proceeding from first-order to second-order differential equations (5.136a):

```
$F(x, y, y', y'') = 0, \quad f(x, y; C_1, C_2) = 0. \quad (5.136a, b)$
```

the general integral involves (5.136b) two arbitrary constants of integration. For example, the equation of one-dimensional motion of a particle of mass \( m \) with acceleration (5.137b) due to (5.137c) to a force that may depend on time \( t \), position \( x \), and velocity (5.137a):

```
$\dot{x} = \frac{dx}{dt}, \quad \ddot{x} = \frac{d^2x}{dt^2}, \quad m \ddot{x} = G(t, x, \dot{x}); \quad x = x(t; x_0, \dot{x}_0), \quad (5.137a-d)$
```

the solution specifies the position as a function of time (5.137d) for a given initial position \( x_0 \) and velocity \( \dot{x}_0 \). The curvature \( y'' \) must be present in (5.136a); for this to be a second-order differential equation; this term can be written in the form (5.138a):

```
$y'' \equiv \frac{dy'}{dx} = \frac{dy'}{dy} \frac{dy}{dx} = y' \frac{dy'}{dy}, \quad F\left(x, y, y', y' \frac{dy'}{dy}\right) = 0, \quad (5.138a, b)$
```

showing that the solution of a second-order differential equation (5.136a) can always (standard CVD) be reduced to the solution (5.139a) of a first-order differential equation followed (5.138b) by a quadrature (5.139b):

```
$y' = f(x; C_1): \quad y(x; C_1, C_2) = C_2 + \int^x f(\xi; C_1) \, d\xi. \quad (5.139a, b)$
```

The latter may be more complicated than the former; any linear second-order differential equation with variable coefficients (3.98a) can be transformed to a non-linear first-order differential equation of Riccati type (3.100). It may happen that one is simpler to solve than the other, but it is not obvious a priori: (i) that this is the case; (ii) which of the two is simpler.