```
Plot[Sin[x], {x, 0, 2 π}]
```

![](bbox=[0.115, 0.165, 0.485, 0.315])

Triple-clicking can be used to expose even more of the underlying structure of a 2D graphics object. For the preceding example, triple-clicking shows the computational mesh that is used to render the curve.

![](bbox=[0.145, 0.405, 0.77, 0.64])

The mesh shows that adaptive sampling is used, meaning that Mathematica uses more points when the curve is changing, to give a smooth and accurate representation of the plotted function. This gives a high-quality plot with the minimum rendering time. And just as double-clicking allows the plot as a whole to be moved, triple-clicking allows a single point of the mesh to be moved.