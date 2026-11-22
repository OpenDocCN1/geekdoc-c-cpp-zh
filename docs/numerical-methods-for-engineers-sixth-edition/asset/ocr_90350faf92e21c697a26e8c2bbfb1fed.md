parachutist problem, we determined the solution for velocity as a function of time [Eq. (1.10)]. This relationship could be substituted into Eq. (PT6.5), which could then be integrated easily to determine how the parachutist fell over a time period $t$. For this case, the integral is simple to evaluate. However, it is difficult or impossible when the function is complicated, as is typically the case in more realistic examples. In addition, the underlying function is often unknown and defined only by measurement at discrete points. For both these cases, you must have the ability to obtain approximate values for derivatives and integrals using numerical techniques. Several such techniques will be discussed in this part of the book.

# PT6.2 MATHEMATICAL BACKGROUND

In high school or during your first year of college, you were introduced to differential and integral calculus. There you learned techniques to obtain analytical or exact derivatives and integrals.

When we differentiate a function analytically, we generate a second function that can be used to compute the derivative for different values of the independent variable. General rules are available for this purpose. For example, in the case of the monomial

$y = x^n$

the following simple rule applies ($n \neq 0$):

$\frac{dy}{dx} = nx^{n-1}$

which is the expression of the more general rule for

$y = u^n$

where $u = \text{a function of } x$. For this equation, the derivative is computed via

$\frac{dy}{dx} = nu^{n-1} \frac{du}{dx}$

Two other useful formulas apply to the products and quotients of functions. For example, if the product of two functions of $x(u \text{ and } v)$ is represented as $y = uv$, then the derivative can be computed as

$\frac{dy}{dx} = u \frac{dv}{dx} + v \frac{du}{dx}$

For the division, $y = u/v$, the derivative can be computed as

$\frac{dy}{dx} = \frac{v \frac{du}{dx} - u \frac{dv}{dx}}{v^2}$

Other useful formulas are summarized in Table PT6.1.