$k_3 = f(x_i + \frac{1}{2}h, y_i + \frac{1}{2}k_2 h)$ (25.40c)

$k_4 = f(x_i + h, y_i + k_3 h)$ (25.40d)

Notice that for ODEs that are a function of x alone, the classical fourth-order RK method is similar to Simpson's 1/3 rule. In addition, the fourth-order RK method is similar to the Heun approach in that multiple estimates of the slope are developed in order to come up with an improved average slope for the interval. As depicted in Fig. 25.15, each of the k's represents a slope. Equation (25.40) then represents a weighted average of these to arrive at the improved slope.

# EXAMPLE 25.7 Classical Fourth-Order RK Method

# Problem Statement.

+   (a) Use the classical fourth-order RK method [Eq. (25.40)] to integrate
+   $f(x, y) = -2x^3 + 12x^2 - 20x + 8.5$
+   using a step size of $h = 0.5$ and an initial condition of $y = 1$ at $x = 0$.

+   (b) Similarly, integrate
+   $f(x, y) = 4e^{0.8x} - 0.5y$
+   using $h = 0.5$ with $y(0) = 2$ from $x = 0$ to $0.5$.

# Solution.

+   (a) Equations (25.40a) through (25.40d) are used to compute $k_1 = 8.5, k_2 = 4.21875, k_3 = 4.21875$ and $k_4 = 1.25$, which are substituted into Eq. (25.40) to yield
+   $y(0.5) = 1 + [\frac{1}{6}(8.5 + 2(4.21875) + 2(4.21875) + 1.25)]0.5$
+   which is $3.21875$ which is exact. Thus, because the true solution is a quartic [Eq. (PT7.16)], the fourth-order method gives an exact result.

+   (b) For this case, the slope at the beginning of the interval is computed as
+   $k_1 = f(0, 2) = 4e^{0.8(0)} - 0.5(2) = 3$
+   This value is used to compute a value of y and a slope at the midpoint,
+   $y(0.25) = 2 + 3(0.25) = 2.75$
+   $k_2 = f(0.25, 2.75) = 4e^{0.8(0.25)} - 0.5(2.75) = 3.510611$
+   This slope in turn is used to compute another value of y and another slope at the midpoint,
+   $y(0.25) = 2 + 3.510611(0.25) = 2.877653$
+   $k_3 = f(0.25, 2.877653) = 4e^{0.8(0.25)} - 0.5(2.877653) = 3.446785$
+   Next, this slope is used to compute a value of y and a slope at the end of the interval,
+   $y(0.5) = 2 + 3.071785(0.5) = 3.723392$
+   $k_4 = f(0.5, 3.723392) = 4e^{0.8(0.5)} - 0.5(3.723392) = 4.105603$