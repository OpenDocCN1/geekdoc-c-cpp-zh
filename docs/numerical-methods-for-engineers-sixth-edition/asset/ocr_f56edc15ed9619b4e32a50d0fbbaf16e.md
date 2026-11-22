![](bbox=[0.45, 0.06, 0.84, 0.3])

**FIGURE 25.2** Euler's method.

All one-step methods can be expressed in this general form, with the only difference being the manner in which the slope is estimated. As in the falling parachutist problem, the simplest approach is to use the differential equation to estimate the slope in the form of the first derivative at $x_i$. In other words, the slope at the beginning of the interval is taken as an approximation of the average slope over the whole interval. This approach, called Euler's method, is discussed in the first part of this chapter. This is followed by other one-step methods that employ alternative slope estimates that result in more accurate predictions. All these techniques are generally called Runge-Kutta methods.

# ## 25.1 EULER'S METHOD

The first derivative provides a direct estimate of the slope at $x_i$ (Fig. 25.2):

\(\phi = f(x_i, y_i)\)

where $f(x_i, y_i)$ is the differential equation evaluated at $x_i$ and $y_i$. This estimate can be substituted into Eq. (25.1):

\(y_{i+1} = y_i + f(x_i, y_i)h\) (25.2)

This formula is referred to as Euler's (or the Euler-Cauchy or the point-slope) method. A new value of $y$ is predicted using the slope (equal to the first derivative at the original value of $x$) to extrapolate linearly over the step size $h$ (Fig. 25.2).

# ### EXAMPLE 25.1. Euler's Method

Problem Statement. Use Euler's method to numerically integrate Eq. (PT7.13):

\(\frac{dy}{dx} = -2x^3 + 12x^2 - 20x + 8.5\)