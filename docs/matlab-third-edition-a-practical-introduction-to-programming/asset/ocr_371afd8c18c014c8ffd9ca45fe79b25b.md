```
>> x = -2*pi: 1/5 : 2*pi;
>> y = sin(x);
>> h1 = line(x,y,'LineWidth', 6, 'Color', [0.5 0.5 0.5])
h1 =
159.0405
```

As seen in Figure 11.19, this draws a reasonably thick gray line for the sin function. As before, the handle will be valid as long as the Figure Window is not closed. Some of the properties of this object are:

```
>> get(h1)
Color = [0 0.5 0.5]
LineStyle = -
LineWidth = [6]
Marker = none
MarkerSize = [6]
MarkerEdgeColor = auto
MarkerFaceColor = none
XData = [1 (by 63) double array]
YData = [1 (by 63) double array]
ZData = [1]
etc.
```

As another example, the following uses the line function to draw a circle. First, a white Figure Window is created. The x and y data points are generated, and then the line function is used, specifying a dotted red line with a line width of 4. The axis function is used to make the axes square, so the result looks like a circle, but then removes the axes from the Figure Window (using axis square and axis off, respectively). The result is shown in Figure 11.20.

![](bbox=[0.1, 0.63, 0.5, 0.93])

![](bbox=[0.55, 0.65, 0.85, 0.93])