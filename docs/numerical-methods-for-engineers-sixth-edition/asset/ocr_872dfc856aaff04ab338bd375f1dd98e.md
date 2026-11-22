![](bbox=[0.01, 0.06, 0.91, 0.18])

In addition, semiope n formulas can be developed for cases where one or the other end of the interval is closed. For example, a formula that is open at the lower limit and closed at the upper limit is given as

```
\(\int_{x_0}^{x_n} f(x) dx = h \left[ \frac{2}{3} f(x_1) + \sum_{i=2}^{n-1} f(x_i) + \frac{1}{2} f(x_n) \right]\)
```

Although these relationships can be used, a preferred formula is (Press et al., 1992)

```
\(\int_{x_0}^{x_n} f(x) dx = h [f(x_{1/2}) + f(x_{3/2}) + \cdots + f(x_{n-3/2}) + f(x_{n-1/2})] \quad (22.35)\)
```

which is called the extended midpoint rule. Notice that this formula is based on limits of integration that are h/2 after and before the first and last data points (Fig. 22.9).

# EXAMPLE 22.6 Evaluation of an Improper Integral

Problem Statement. The cumulative normal distribution is an important formula in statistics (see Fig. 22.10):

```
\(N(x) = \int_{-\infty}^x \frac{1}{\sqrt{2\pi}} e^{-x^2/2} dx \quad (E22.6.1)\)
```

where x = (y - ȳ)/sy is called the normalized standard deviate. It represents a change of variable to scale the normal distribution so that it is centered on zero and the distance along the abscissa is measured in multiples of the standard deviation (Fig. 22.10b).

Equation (E22.6.1) represents the probability that an event will be less than x. For example, if x = 1, Eq. (E22.6.1) can be used to determine that the probability that an event will occur that is less than one standard deviation above the mean is N(1) = 0.8413. In other words, if 100 events occur, approximately 84 will be less than the mean plus one standard deviation. Because Eq. (E22.6.1) cannot be evaluated in a simple functional form, it is solved numerically and listed in statistical tables. Use Eq. (22.34) in conjunction with Simpson's 1/3 rule and the extended midpoint rule to determine N(1) numerically.

Solution. Equation (E22.6.1) can be reexpressed in terms of Eq. (22.34) as

```
\(N(x) = \frac{1}{\sqrt{2\pi}} \left( \int_{-\infty}^{-2} e^{-x^2/2} dx + \int_{-2}^1 e^{-x^2/2} dx \right)\)
```

The first integral can be evaluated by applying Eq. (22.33) to give

```
\(\int_{-\infty}^{-2} e^{-x^2/2} dx = \int_{-1/2}^0 \frac{1}{t^2} e^{-1/(2t^2)} dt\)
```