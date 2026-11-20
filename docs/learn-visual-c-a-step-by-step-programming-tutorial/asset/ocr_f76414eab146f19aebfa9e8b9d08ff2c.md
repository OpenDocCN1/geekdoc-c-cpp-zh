# Coordinate Conversions

Drawing in the graphics object is done in client coordinates (measured in pixels, an integer type). Data for plotting line and bar charts is usually in some physically meaningful units (inches, degrees, dollars) we'll call user coordinates. In order to draw a line or bar chart, we need to be able to convert from user coordinates to client coordinates. We will do each axis (horizontal and vertical) separately.

The horizontal (xClient axis) in client coordinates is ClientSize.Width pixels wide. The far left pixel is at xClient = 0 and the far right is at xClient = ClientSize.Width - 1. xClient increases from left to right:

![](bbox=[0.0, 0.22, 0.6, 0.28])

Assume the horizontal data (xUser axis) in our user coordinates runs from a minimum, xMin, at the left to a maximum, xMax, at the right. Thus, the first pixel on the horizontal axis of our user coordinates will be xMin and the last will be xMax:

![](bbox=[0.3, 0.33, 0.9, 0.39])

With these two depictions, we can compute the xClient value corresponding to a given xUser value using simple proportions, dividing the distance from some point on the axis to the minimum value by the total distance. The process is also called linear interpolation. These proportions show:

```
(xUser - xMin) / (xMax - xMin) = (xClient - 0) / (ClientSize.Width - 1 - 0)
```

Solving this for xClient yields the desired conversion from a user value on the horizontal axis (xUser) to a client value for plotting: xClient = (xUser – xMin)(ClientSize.Width – 1)/(xMax – xMin) You can see this is correct at each extreme value. When xUser = xMin, xClient = 0. When xUser = xMax, xClient = ClientSize.Width – 1.

Now, we find the corresponding conversion for the vertical axis. We'll place the two axes side-by-side

![](bbox=[0.2, 0.69, 0.9, 0.92])

for easy comparison: