
quantifies the observation that heat flows from regions of high to low temperature. For the one-dimensional case, this can be expressed mathematically as

```
Heat flux = -k' dT/dx
```

Thus, the derivative provides a measure of the intensity of the temperature change, or gradient, that drives the transfer of heat. Similar laws provide workable models in many other areas of engineering, including the modeling of fluid dynamics, mass transfer, chemical reaction kinetics, and electromagnetic flux. The ability to accurately estimate derivatives is an important facet of our capability to work effectively in these areas.

Just as accurate estimates of derivatives are important in engineering, the calculation of integrals is equally valuable. A number of examples relate directly to the idea of the integral as the area under a curve. Figure PT6.8 depicts a few cases where integration is used for this purpose.

Other common applications relate to the analogy between integration and summation. For example, a common application is to determine the mean of continuous functions. In Part Five, you were introduced to the concept of the mean of n discrete data points [recall Eq. (PT5.1)]:

```
Mean = \frac{\sum_{i=1}^{n} y_i}{n} (PT6.3)
```

FIGURE PT6.8 Examples of how integration is used to evaluate areas in engineering applications. [a] A surveyor might need to know the area of a field bounded by a meandering stream and two roads. [b] A water-resource engineer might need to know the cross-sectional area of a river. [c] A structural engineer might need to determine the net force due to a nonuniform wind blowing against the side of a skyscraper.

![](img/fc7b42e05f5134f23c6670046af93d32_613_0.png)

![](img/fc7b42e05f5134f23c6670046af93d32_614_0.png)

FIGURE PT6.9 An illustration of the mean for [a] discrete and [b] continuous data.

where \( y_i \) are individual measurements. The determination of the mean of discrete points is depicted in Fig. PT6.9a.

In contrast, suppose that y is a continuous function of an independent variable x, as depicted in Fig. PT6.9b. For this case, there are an infinite number of values between a and b. Just as Eq. (PT6.3) can be applied to determine the mean of the discrete readings, you might also be interested in computing the mean or average of the continuous function y = f(x) for the interval from a to b. Integration is used for this purpose, as specified by the formula

```
\(\text{Mean} = \frac{\int_a^b f(x) dx}{b - a}\) (PT6.4)
```

This formula has hundreds of engineering applications. For example, it is used to calculate the center of gravity of irregular objects in mechanical and civil engineering and to determine the root-mean-square current in electrical engineering.

Integrals are also employed by engineers to evaluate the total amount or quantity of a given physical variable. The integral may be evaluated over a line, an area, or a volume. For example, the total mass of chemical contained in a reactor is given as the product of the concentration of chemical and the reactor volume, or

Mass = concentration x volume

where concentration has units of mass per volume. However, suppose that concentration varies from location to location within the reactor. In this case, it is necessary to sum the products of local concentrations \(c_i\) and corresponding elemental volumes \(\Delta V_i\);

\(\text{Mass} = \sum_{i=1}^{n} c_i \Delta V_i\)

where \(n\) is the number of discrete volumes. For the continuous case, where \(c(x, y, z)\) is a known function and \(x\), \(y\), and \(z\) are independent variables designating position in Cartesian coordinates, integration can be used for the same purpose:

\(\text{Mass} = \iiint c(x, y, z) \, dx \, dy \, dz\)

or

\(\text{Mass} = \iiint_V c(V) \, dV\)

which is referred to as a volume integral. Notice the strong analogy between summation and integration.

Similar examples could be given in other fields of engineering. For example, the total rate of energy transfer across a plane where the flux (in calories per square centimeter per second) is a function of position is given by

\(\text{Heat transfer} = \int\int_A \text{flux} \, dA\)

which is referred to as an areal integral, where \(A = \text{area}\).

Similarly, for the one-dimensional case, the total mass of a variable-density rod with constant cross-sectional area is given by

\(m = A \int_{0}^{L} \rho(x) \, dx\)

where \(m = \text{total weight (kg)}\), \(L = \text{length of the rod (m)}\), \(\rho(x) = \text{known density (kg/m}^3\text{)}\) as a function of length \(x\) (m), and \(A = \text{cross-sectional area of the rod (m}^2\text{)}\).

Finally, integrals are used to evaluate differential or rate equations. Suppose the velocity of a particle is a known continuous function of time \(v(t)\),

\(\frac{dy}{dt} = v(t)\)

The total distance \(y\) traveled by this particle over a time \(t\) is given by (Fig. PT6.3b)

\(y = \int_{0}^{t} v(t) \, dt \quad \text{(PT6.5)}\)

These are just a few of the applications of differentiation and integration that you might face regularly in the pursuit of your profession. When the functions to be analyzed are simple, you will normally choose to evaluate them analytically. For example, in the falling parachutist problem, we determined the solution for velocity as a function of time [Eq. (1.10)]. This relationship could be substituted into Eq. (PT6.5), which could then be integrated easily to determine how the parachutist fell over a time period $t$. For this case, the integral is simple to evaluate. However, it is difficult or impossible when the function is complicated, as is typically the case in more realistic examples. In addition, the underlying function is often unknown and defined only by measurement at discrete points. For both these cases, you must have the ability to obtain approximate values for derivatives and integrals using numerical techniques. Several such techniques will be discussed in this part of the book.

## PT6.2 MATHEMATICAL BACKGROUND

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

### TABLE PT6.1 Some commonly used derivatives.

| \frac{d}{dx} sin x = cos x | \frac{d}{dx} cot x = -csc^2 x |
| --- | --- |
| \frac{d}{dx} cos x = -sin x | \frac{d}{dx} sec x = sec x tan x |
| \frac{d}{dx} tan x = sec^2 x | \frac{d}{dx} csc x = -csc x cot x |
| \frac{d}{dx} ln x = \frac{1}{x} | \frac{d}{dx} log_a x = \frac{1}{x ln a} |
| \frac{d}{dx} e^x = e^x | \frac{d}{dx} a^x = a^x ln a |

Similar formulas are available for definite integration, which deals with determining an integral between specified limits, as in

```
I = \int_a^b f(x) dx
```

According to the fundamental theorem of integral calculus, Eq. (PT6.6) is evaluated as

```
\int_a^b f(x) dx = F(x)|_a^b
```

where F(x) = the integral of f(x)—that is, any function such that F'(x) = f(x). The nomenclature on the right-hand side stands for

```
F(x)|_a^b = F(b) - F(a)
```

An example of a definite integral is

```
I = \int_0^{0.8} (0.2 + 25x - 200x^2 + 675x^3 - 900x^4 + 400x^5) dx
```

For this case, the function is a simple polynomial that can be integrated analytically by evaluating each term according to the rule

```
\int_a^b x^n dx = \frac{x^{n+1}}{n+1}|_a^b
```

where n cannot equal -1. Applying this rule to each term in Eq. (PT6.8) yields

```
I = 0.2x + 12.5x^2 - \frac{200}{3}x^3 + 168.75x^4 - 180x^5 + \frac{400}{6}x^6|_0^{0.8}
```

which can be evaluated according to Eq. (PT6.7) as I = 1.6405333. This value is equal to the area under the original polynomial [Eq. (PT6.8)] between x = 0 and 0.8.
