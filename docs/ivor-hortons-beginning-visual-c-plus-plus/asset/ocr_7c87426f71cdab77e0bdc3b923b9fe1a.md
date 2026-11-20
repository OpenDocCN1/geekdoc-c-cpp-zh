```
CBrush* pOldBrush = (CBrush*)pDC->SelectStockObject( NULL_BRUSH );

// draw something...

pDC->SelectObject( pOldBrush ); // Restore the old brush
```

You'll be using this pattern in an example later in the chapter.

# DRAWING GRAPHICS IN PRACTICE

You now know how to draw lines and arcs, so it's about time to consider how the user is going to define what he or she wants drawn in Sketcher. In other words, you need to decide how the user interface is going to work.

Because the Sketcher program is to be a sketching tool, you don't want the user to have to worry about coordinates. The easiest mechanism for drawing is using just the mouse. To draw a line, for instance, the user could position the cursor and press the left mouse button where he or she wanted the line to start, and then define the end of the line by moving the cursor with the left button held down. It would be ideal if you could arrange for the line to be continuously drawn as the cursor was moved with the left button down (this is known as "rubber-banding" to graphic designers). The line would be fixed when the left mouse button was released. This process is illustrated in Figure 16-6.

![](bbox=[0.15, 0.5, 0.76, 0.81])

FIGURE 16-6

You could allow circles to be drawn in a similar fashion. The first press of the left mouse button would define the center, and as the cursor was moved with the button down, the program would track it. The circle would be continuously redrawn, with the current cursor position defining a point on the circumference of the circle. Like the line, the circle could be fixed when the left mouse button was released. You can see this process illustrated in Figure 16-7.