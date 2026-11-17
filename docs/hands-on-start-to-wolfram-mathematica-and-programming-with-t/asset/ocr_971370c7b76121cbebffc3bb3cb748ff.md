```
Plot[{Sin[x], Cos[x]}, {x, 0, 2 π},
PlotStyle -> {Directive[Red, Thick], Directive[Gray, Thick, Dashed]},
PlotLegends -> "Expressions"]
```

![](bbox=[0.117, 0.17, 0.656, 0.32])

Legends can be highly customized and stylized themselves. New users will likely be most interested in changing the location of the legend, which can be adjusted by wrapping the option setting in Placed. In the following example, Placed is used to move the legend to the top of the plot.

```
Plot[{Sin[x], Cos[x]}, {x, 0, 2 π},
PlotStyle -> {Directive[Red, Thick], Directive[Gray, Thick, Dashed]},
PlotLegends -> Placed["Expressions", Top]]
```

![](bbox=[0.117, 0.51, 0.656, 0.69])

Other possible settings for Placed include Bottom and Left.

As an alternative to creating a legend, the function Callout is useful for creating a label at a specific position within a graphic. Callout is not listed as an option near the end of the Plot statement, but instead is wrapped around the first element, which is the function that is being plotted. Callout takes two arguments: the function or data that is being plotted, and then an expression—most commonly a string of text—for the label.