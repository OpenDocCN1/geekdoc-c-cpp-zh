![](bbox=[0.35, 0.06, 0.65, 0.26])

Mathcad graphs one point for each value of the range variable x. This variable was created automatically in this case. The x-y points are joined by short straight-line segments. You can create your own range variables for the x axis.

Instead of using a formula for the y axis, you can use a function. To illustrate this, enter the following function definition above your chart:

```
f(x) := \frac{-x}{4 \cdot (2x) - 1}
```

and change the y axis from the formula to f(x). You should have the same plot, but now it is in terms of the function f(x) instead of the direct formula.

A function can also be used for the x axis. Try another example below your current graph. Make the following definitions:

```
N := 100
\theta := 0, \frac{2 \cdot \pi}{N} .. 2 \cdot \pi
x(\theta) := cos(\theta)
y(\theta) := sin(\theta)
```

Insert a blank plot by pressing the @ key (Shift-2). Enter Y(\theta) in the y-axis placeholder and x(\theta) in the x-axis placeholder and click away from the graph. This should yield the plot of a circle:

![](bbox=[0.3, 0.74, 0.6, 0.93])