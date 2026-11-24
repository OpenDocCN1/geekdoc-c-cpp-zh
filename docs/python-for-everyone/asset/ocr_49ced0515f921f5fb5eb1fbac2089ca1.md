We'll use a modular design and divide the solution into three parts: drawing the pie chart, creating the chart data, and drawing the legend.

# Pie Chart and Legend

A pie chart can be constructed by drawing multiple arcs of a circle, each one a slice for one category of the chart. You can draw an arc using the canvas method `drawArc` in the graphics module.

```
canvas.drawArc(x, y, diameter, startAngle, extent)
```

To draw an arc, you specify the x- and y-coordinates of the bounding square, as with an oval, followed by the diameter of the circle. You must also indicate the angle in degrees (0–360) where the arc begins on the circle, and the angular extent, or size, of the arc.

![](bbox=[0.27, 0.3, 0.9, 0.48])

To draw the pie chart, we can implement a generic drawing function that can be used to draw a chart for any type of data. The information needed to draw a pie chart includes: the size of the pie (or circle), the (x, y) coordinates of the upper-left corner of the circle's bounding square, the canvas on which to draw the chart, the proportion (percentage) of each slice to the whole, and the color of each slice.

Because we need multiple data values for each slice, we can supply this information as a list of dictionaries. Each dictionary in the list will contain three entries, the "size", "color", and "label" of a slice. We use the data field names as the keys in the dictionary so we can access fields by name. That way, we don't have to remember which position each field occupies, as we would with a list.

![](bbox=[0.3, 0.67, 0.88, 0.85])

Each slice of the pie is drawn as an individual arc. Because the data for each slice is stored in a separate dictionary, we can iterate over the list of dictionaries and draw each slice in turn.