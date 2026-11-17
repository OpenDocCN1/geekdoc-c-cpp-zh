This is another example of the automatic coloring applied to plots produced in Mathematica. The default styling for graphics is both aesthetically pleasing and useful, but it is possible to customize graphics to choose your own colors and styling elements. You can read more about that in Chapter 12: Styling and Customizing Graphics.

Many graphics commands can accept lists as their arguments to plot multiple functions, datasets or surfaces on a single set of axes. Sometimes, however, it is useful to create a series of individual plots and then combine them later on. The Show command can be used in such instances. Show can take multiple graphics as input and combine them into a single graphical output. The following example depicts a use of Show to combine a data visualization from ListPlot and a function visualization from Plot.

```
Show[Plot[x^2, {x, 0, 5}], ListPlot[{1, 4, 9, 16, 25}]]
```

![](bbox=[0.152, 0.441, 0.5, 0.6])

All right, we know we just said that options for graphics are coming up in the next chapter, and they are, but the preceding example illustrates a situation in which it might be really useful to make the data points in ListPlot a different color from the curve drawn by Plot. We can add an option to ListPlot called PlotStyle, which will allow us to color the data points in red and change their size to medium, in order to make them stand out.