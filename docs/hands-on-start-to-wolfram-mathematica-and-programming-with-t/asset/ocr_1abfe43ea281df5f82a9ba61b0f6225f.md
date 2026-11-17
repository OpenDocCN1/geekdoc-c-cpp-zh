The size of the point can be changed by using **PointSize**. Since multiple commands are now being used with the **Epilog** option, they are surrounded by curly braces to turn them into a list.

```
Plot[Callout[Tan[x], "tan(x)", Pi], {x, 0, 2 Pi}, Epilog -> {PointSize[Large], Point[{Pi, 0}]}]
```

![](bbox=[0.16, 0.23, 0.52, 0.37])

# Mesh and Opacity

Many 3D graphics display a mesh by default. While this can be useful for assessment, it can sometimes get in the way of close inspection of the surface or may need to be removed for aesthetic reasons. The mesh is easily removed by setting **Mesh -> None**.

```
Plot3D[Sin[x y], {x, 0, Pi}, {y, 0, Pi}, Mesh -> None]
```

![](bbox=[0.16, 0.53, 0.52, 0.72])

Another useful option when working with 3D surfaces is **Opacity**. This option allows the user to set the transparency for a graphic, with 0 being fully transparent and 1 being fully opaque. **Opacity** can be used to see inside objects, and this effect is amplified if the mesh is turned off.