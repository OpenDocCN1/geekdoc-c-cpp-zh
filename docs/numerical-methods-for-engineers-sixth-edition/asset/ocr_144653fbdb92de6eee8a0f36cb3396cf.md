$k_2 = f(x_i + \frac{1}{2}h, y_i + \frac{1}{2}k_1 h)$ (25.39b)
$k_3 = f(x_i + h, y_i - k_1 h + 2k_2 h)$ (25.39c)

Note that if the derivative is a function of x only, this third-order method reduces to Simpson's 1/3 rule. Ralston (1962) and Ralston and Rabinowitz (1978) have developed an alternative version that provides a minimum bound on the truncation error. In any case, the third-order RK methods have local and global errors of $O(h^4)$ and $O(h^3)$, respectively, and yield exact results when the solution is a cubic. When dealing with polynomials, Eq. (25.39) will also be exact when the differential equation is cubic and the solution is quartic. This is because Simpson's 1/3 rule provides exact integral estimates for cubics (recall Box 21.3).

# 25.3.3 Fourth-Order Runge-Kutta Methods

The most popular RK methods are fourth order. As with the second-order approaches, there are an infinite number of versions. The following is the most commonly used form, and we therefore call it the *classical fourth-order RK method*:

$$y_{i+1} = y_i + \frac{1}{6}(k_1 + 2k_2 + 2k_3 + k_4)h$$ (25.40)

where

$k_1 = f(x_i, y_i)$ (25.40a)
$k_2 = f(x_i + \frac{1}{2}h, y_i + \frac{1}{2}k_1 h)$ (25.40b)

# FIGURE 25.15 Graphical depiction of the slope estimates comprising the fourth-order RK method.

![](bbox=[0.39, 0.65, 0.81, 0.93])