To see this behavior better, we can examine just those points up to and including a molality of 4. The points have been joined together for clarity, so that the variations and oscillations are made most evident.

```
plCs02 = ListPlot[Take[cesiumappmolvoldt, 30],
AxesLabel -> {"m.mol/1000g", "ΦV:CsCl·H2O, cm³"},
PlotStyle -> {Hue[0.1], PointSize[0.02]}];
```

```
plCs22 = ListPlot[Take[cesiumappmolvoldt, 30],
AxesLabel -> {"m.mol/1000g", "ΦV:CsCl·H2O, cm³"},
PlotStyle -> PointSize[0.02],
PlotJoined -> True];
```

```
Show[%, %, %]
```

![](bbox=[0.18, 0.48, 0.8, 0.75])

In summary, the partial molar volumes for sodium and cesium show some interesting apparent behavior at the lower end of measured molalities. If these oscillations in the data are real, they may suggest a structuring of water around the ions in solution. More work would need to be done to gain a deeper understanding of whether these are merely data artifacts that result from how the experiments were done, or if they are real.