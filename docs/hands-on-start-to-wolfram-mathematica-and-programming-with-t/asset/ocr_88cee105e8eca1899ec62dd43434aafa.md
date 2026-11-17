```
BarChart[closingPrices[All, 2], ChartLabels -> closingPrices[All, 1]]
```

![](bbox=[0.156, 0.145, 0.51, 0.31])

The ChartLabels option can be switched to ChartLegends to display the years to the right of the bar chart.

# Mathematical Data

The examples thus far have focused on outputting numerical data, but other datasets provide graphical output. PolyhedronData is an example of a command that can be used to return graphics objects instead of pure data.

```
PolyhedronData["Dodecahedron"]
```

![](bbox=[0.16, 0.59, 0.52, 0.85])