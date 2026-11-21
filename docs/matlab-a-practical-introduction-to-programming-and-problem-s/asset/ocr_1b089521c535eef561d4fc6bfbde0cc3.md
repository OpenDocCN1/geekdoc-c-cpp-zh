![](bbox=[0.34, 0.12, 0.85, 0.44])

# FIGURE 11.21 A rectangle object

Another core graphics object is rectangle, which can have curvature added to it (!!). Just calling the function rectangle without any arguments brings up a Figure Window (shown in Figure 11.21), which at first glance doesn't seem to have anything in it:

```
>> rectangle = rectangle;
```

Using the get function will display the properties, some of which are excerpted here:

```
>> get (rectangle)
Curvature = [0 0]
FaceColor = none
EdgeColor = [0 0 0]
LineStyle = -
LineWidth = 0.5
Position = [0 0 1 1]
Type = rectangle
```

The Position of a rectangle is [x y w h] where x and y are the coordinates of the lower left point, w is the width, and h is the height. The default rectangle has a Position of [0 0 1 1]. The default Curvature is [0 0], which means no curvature. The values range from [0 0] (no curvature) to [1 1] (ellipse). A more interesting rectangle object is shown in Figure 11.22.

Note: Properties can be set when calling the rectangle function, and also subsequently using the set function, as follows: