or
$E_a = O(h^2)$ (25.9)

where $E_a =$ the approximate local truncation error.

# EXAMPLE 25.2 Taylor Series Estimate for the Error of Euler's Method

Problem Statement. Use Eq. (25.7) to estimate the error of the first step of Example 25.1. Also use it to determine the error due to each higher-order term of the Taylor series expansion.

Solution. Because we are dealing with a polynomial, we can use the Taylor series to obtain exact estimates of the errors in Euler's method. Equation (25.7) can be written as

$E_t = \frac{f'(x_i, y_i)}{2!}h^2 + \frac{f''(x_i, y_i)}{3!}h^3 + \frac{f^{(3)}(x_i, y_i)}{4!}h^4$ (E25.2.1)

where $f'(x_i, y_i) =$ the first derivative of the differential equation (that is, the second derivative of the solution). For the present case, this is

$f'(x_i, y_i) = -6x^2 + 24x - 20$ (E25.2.2)

and $f''(x_i, y_i)$ is the second derivative of the ODE

$f''(x_i, y_i) = -12x + 24$ (E25.2.3)

and $f^{(3)}(x_i, y_i)$ is the third derivative of the ODE

$f^{(3)}(x_i, y_i) = -12$ (E25.2.4)

We can omit additional terms (that is, fourth derivatives and higher) from Eq. (E25.2.1) because for this particular case they equal zero. It should be noted that for other functions (for example, transcendental functions such as sinusoids or exponentials) this would not necessarily be true, and higher-order terms would have nonzero values. However, for the present case, Eqs. (E25.2.1) through (E25.2.4) completely define the truncation error for a single application of Euler's method.

For example, the error due to truncation of the second-order term can be calculated as

$E_{t,2} = \frac{-6(0.0)^2 + 24(0.0) - 20}{2}(0.5)^2 = -2.5$ (E25.2.5)

For the third-order term:

$E_{t,3} = \frac{-12(0.0) + 24}{6}(0.5)^3 = 0.5$

and the fourth-order term:

$E_{t,4} = \frac{-12}{24}(0.5)^4 = -0.03125$

These three results can be added to yield the total truncation error:

$E_t = E_{t,2} + E_{t,3} + E_{t,4} = -2.5 + 0.5 - 0.03125 = -2.03125$