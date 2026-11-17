Alternatively, passing numeric values to the more general counterparts for these symbols— RGBColor for Orange and Dashing for Dashed—can be used instead.

```
Plot[Sin[x], {x, 0, 2 π}, PlotStyle → {RGBColor[1, 0.5, 0], Dashing[{0.017, 0.017}]}}]
```

![](bbox=[0.152, 0.202, 0.521, 0.352])

An extremely common desire is to have multiple plots styled differently but displayed on the same set of axes. This can be accomplished by using PlotStyle and taking care to group each set of attributes into its own list. Mathematica will take each sublist and apply the changes to the corresponding curve in the order that the arguments were provided. In the following example, the curve of sin(x) will be red and thick, and the curve of cos(x) will be blue and dashed.

```
Plot[{Sin[x], Cos[x]}, {x, 0, 2 π}, PlotStyle → {{Red, Thick}, {Blue, Dashed}}]
```

![](bbox=[0.152, 0.542, 0.521, 0.692])

A common mistake is for new users to want to group “like” elements together, so the preceding command might be mistakenly written as follows.