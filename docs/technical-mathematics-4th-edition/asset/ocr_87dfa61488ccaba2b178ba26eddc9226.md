In Example 18.3, a circle and an ellipse intersected in four points. It is also possible that a circle and an ellipse do not intersect or that they intersect at one point, at two points, or at three points.

# EXAMPLE 18.4

![](bbox=[0.122, 0.283, 0.283, 0.405])

Solve

```
\begin{cases} x^2 - 3y^2 = 22 \\ xy = -5 \end{cases}
```

# SOLUTION

The graphical solution is shown in Figure 18.4. Algebraically, we will use elimination by substitution. We will solve equation (2) for y and substitute this value into equation (1):

```
y = \frac{-5}{x}
```

```
x^2 - 3\left(\frac{-5}{x}\right)^2 = 22
x^2 - \frac{75}{x^2} = 22
```

Multiplying both sides of the equation by x^2, we get

```
x^4 - 75 = 22x^2
or
x^4 - 22x^2 - 75 = 0
```

which factors into

```
(x^2 - 25)(x^2 + 3) = 0
```

Now, x^2 - 25 = 0 means that x = \pm 5 and x^2 + 3 = 0 means that x = \pm j\sqrt{3}. Substituting these values of x into equation (3), we get y = \pm 1 (when x = \pm 5) and y = \pm \frac{5}{j\sqrt{3}} = \pm \frac{5}{3}j\sqrt{3} (when x = \pm j\sqrt{3}).

The two real solutions are (5, -1) and (-5, 1). These are shown on the graph in Figure 18.4. There are two imaginary roots (j\sqrt{3}, \frac{5}{3}j\sqrt{3}) and (-j\sqrt{3}, -\frac{5}{3}j\sqrt{3}). These two solutions are not on the graph, because this graph is in the real number plane and not the complex plane.

# APPLICATION GENERAL TECHNOLOGY

# EXAMPLE 18.5

Two satellites are in orbit in the same plane. One orbit is described by 5(x + 10)^2 + 3y^2 = 3000. The other is described by 5x^2 + 4y^2 = 4000. What are the points where the two orbits intersect?