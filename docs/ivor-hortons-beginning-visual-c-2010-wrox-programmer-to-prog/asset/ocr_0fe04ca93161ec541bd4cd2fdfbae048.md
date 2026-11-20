After selecting the pen into the device context, you move the current position to the start of the line, defined in the m_StartPoint data member, and then draw the line from this point to the end point. Finally, you restore the old pen in the device context, and you are done.

# Creating Bounding Rectangles

At first sight, obtaining the bounding rectangle for a shape looks trivial. For example, a line is always a diagonal of its enclosing rectangle, and a circle is defined by its enclosing rectangle, but there are a couple of slight complications. The shape must lie completely inside the rectangle; otherwise, part of the shape may not be drawn. Therefore, you must allow for the thickness of the line used to draw the shape when you create the bounding rectangle. Also, how you work out adjustments to the coordinates that define the bounding rectangle depends on the mapping mode, so you must take that into account too.

Look at Figure 16-15, which relates to the method for obtaining the bounding rectangle for a line and a circle.

![](bbox=[0.145, 0.395, 0.645, 0.585])

![](bbox=[0.145, 0.595, 0.645, 0.785])

FIGURE 16-15

I have called the rectangle that is used to draw a shape the enclosing rectangle, while the rectangle that takes into account the width of the pen I've called the bounding rectangle to differentiate it. Figure 16-15 shows the shapes with their enclosing rectangles, and with their bounding rectangles offset by the line thickness. This is obviously exaggerated here so you can see what's happening.

The differences in how you calculate the coordinates for the bounding rectangle in different mapping modes only concern the y coordinate; calculation of the x coordinate is the same for