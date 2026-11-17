```
Manipulate[
Integrate[x^2 e^x, {x, 0, a}],
{a, 0, 8}]
```

![](bbox=[0.152, 0.175, 0.523, 0.292])

When discussing integration, it can be handy to use the **Filling** option to illustrate the concept of integration as a calculation for the area under a curve.

```
Plot[x^2 e^x, {x, 0, 2}, Filling -> Axis]
```

![](bbox=[0.152, 0.392, 0.523, 0.555])

The ideas of the two preceding examples can be combined to create a single **Manipulate** command that both calculates a definite integration and visualizes its representation. First, a **Manipulate** to create an interactive plot is created.

![](bbox=[0.152, 0.655, 0.523, 0.882])