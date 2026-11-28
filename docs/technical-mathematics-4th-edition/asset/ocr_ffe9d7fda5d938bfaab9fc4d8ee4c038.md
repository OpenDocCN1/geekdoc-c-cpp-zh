# AVERAGE SLOPE

This is an important idea. We have found that the slope of the secant line is a way to approximate the slope of the tangent line. What the secant line really gives is the average rate of change or average slope of the curve over the interval from $(x_1, y_1)$ to $(x_2, y_2)$. As we did in Chapter 13, we will use a bar to indicate an average. Thus, the symbol for the average slope will be $\bar{m}$, the symbol for the average velocity $\bar{v}$, and so on. The average rate of change through any two points, such as $P(x_1, y_1)$ and $Q(x_2, y_2)$, is the same as the slope of the line through those two points, and is given by

```
\bar{m} = \frac{y_2 - y_1}{x_2 - x_1}
```

or, since $y_1 = f(x_1)$ and $y_2 = f(x_2)$,

```
\bar{m} = \frac{f(x_2) - f(x_1)}{x_2 - x_1}
```

# EXAMPLE 22.1

Consider the function $f(x) = x^2 + 3x - 4$. Find the average slope $\bar{m}$ of the curve over the interval from $x = 3$ to $x = 6$.

SOLUTION If we let $x_1 = 3$ and $x_2 = 6$, then, since $f(x) = x^2 + 3x - 4$, we have $f(3) = 14$ and $f(6) = 50$. Figure 22.4 shows a portion of the graph of $f(x) = x^2 + 3x - 4$ and the secant line through the points $(3, 14)$ and $(6, 50)$. Thus, the average slope of $\bar{m}$ is derived as follows:

![](bbox=[0.11, 0.49, 0.3, 0.59])

[2, 6.7, 1] x [-2, 60, 5] Figure 22.4

```
\bar{m} = \frac{f(x_2) - f(x_1)}{x_2 - x_1}
= \frac{f(6) - f(3)}{6 - 3}
= \frac{50 - 14}{6 - 3}
= \frac{36}{3}
= 12
```

The average slope of $f(x) = x^2 + 3x - 4$ from $x = 3$ to $x = 6$ is 12.

# EXAMPLE 22.2

Find the average slope of the function $g(x) = x^3 - 4x + 1$ from $x = -1$ to $x = 2$.

SOLUTION We begin by letting $x_1 = -1$ and $x_2 = 2$, and evaluating $g(-1)$ and $g(2)$:

```
g(-1) = (-1)^3 - 4(-1) + 1
= 4
and g(2) = 2^3 - 4(2) + 1
= 1
```