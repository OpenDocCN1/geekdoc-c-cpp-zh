# 15.6.2 General layout

So what do we want to appear on the screen? You can see our answer at the beginning of §15.6. The data seems to ask for three Open_polylines – one for each age group. These graphs need to be labeled, and we decided to write a “caption” for each line at the left-hand side of the window. In this case, that seemed clearer than the common alternative: to place the label somewhere along the line itself. In addition, we use color to distinguish the graphs and associate their labels.

We want to label the x axis with the years. The vertical line through the year 2008 indicates where the graph goes from hard data to projected data.

We decided to just use the window’s label as the title for our graph.

Getting graphing code both correct and good-looking can be surprisingly tricky. The main reason is that we have to do a lot of fiddly calculations of sizes and offsets. To simplify that, we start by defining a set of symbolic constants that defines the way we use our screen space:

```
const int xmax = 600; // window size
const int ymax = 400;

const int xoffset = 100; // distance from left-hand side of window to y axis
const int yoffset = 60; // distance from bottom of window to x axis

const int xspace = 40; // space beyond axis
const int yspace = 40;

const int xlength = xmax-xoffset-xspace; // length of axes
const int ylength = ymax-yoffset-yspace;
```

Basically this defines a rectangular space (the window) with another rectangle (defined by the axes) within it:

![](bbox=[0.13, 0.65, 0.85, 0.93])