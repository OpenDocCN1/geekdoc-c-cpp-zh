Plotting the GDP data with ListPlot shows that the data does not have a simple linear relationship over time but rather has periods of increasing and decreasing.

```
`ListPlot[data1, PlotStyle -> PointSize[Medium]]`
```

![](bbox=[0.156, 0.19, 0.542, 0.34])

With the program and dataset defined, both can be conveniently used to explore various polynomial fits for this dataset. The program can now be used to try various polynomial fits to the GDP data.

```
`dataFitApp[data1, 8]`
```

# degree 1 polynomial
r^2: 0.891585

![](bbox=[0.156, 0.5, 0.542, 0.65])

# degree 2 polynomial
r^2: 0.909916

![](bbox=[0.156, 0.72, 0.542, 0.87])