```
// get the GraphicsContext, which is used to draw on the Canvas
GraphicsContext gc = canvas.getGraphicsContext2D();

final int radius = 20; // radius of an arc

// draw the rainbow near the bottom-center
final double centerX = canvas.getWidth() / 2;
final double maxY = canvas.getHeight() - 10;

// draws filled arcs starting with the outermost
for (int counter = colors.length; counter > 0; counter--) {
    // set the color for the current arc
    gc.setFill(colors[counter - 1]);

    // fill the arc from 0 to 180 degrees
    gc.fillArc(centerX - counter * radius, // radius,
        maxY - counter * radius, counter * radius * 2,
        counter * radius * 2, 0, 180, ArcType.OPEN);
}
}
}
```

![](bbox=[0.3, 0.44, 0.7, 0.64])

Fig. 7.25 | Drawing a rainbow using arcs. (Part 2 of 2.)

Line 25 in method drawRainbowButtonPressed declares local variable radius, which determines each arc’s radius. Local variables centerX and maxY (lines 28–29) determine the location of the midpoint on the rainbow’s base. Lines 32–40 use control variable counter to count backwards from the array’s elements, drawing the largest arc first and placing each successive smaller arc on top of the previous arc. Line 34 uses an element from the colors array to set the fill color for the current arc. The two Color.WHITE entries at the beginning of the array create the empty white arc in the center. You can change the individual colors and the number of entries in the array to create new designs.

The fillArc method call at lines 37–39 draws a filled semicircle. Method fillArc requires six parameters. The first four represent the bounding rectangle in which the arc will be drawn. The first two of these specify the coordinates for the bounding rectangle’s upper-left corner, and the next two specify its width and height. The fifth parameter is the starting angle on the oval, and the sixth specifies the sweep, or the amount of arc to cover. The starting angle and sweep are measured in degrees, with zero degrees pointing right. A