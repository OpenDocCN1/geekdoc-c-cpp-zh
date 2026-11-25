+   1. Declares a variable for the horizontal location of the first star.
+   2. Declares a variable for the vertical location of the first star.
+   3. Declares a variable for the spacing between the red stripes on the flag.
+   4. Declares a variable for the horizontal spacing between the stars on the flag.
+   5. Declares a variable for the vertical spacing between the stars on the flag.
+   6. Declares rectangles that specify where to draw the flag to (bounding box), the stripe layer, and the star field.
+   7. Declares an array of points that specify the lines that trace out one star.
+   8. Creates a rectangle that is the shape of a single stripe.
+   9. Creates a rectangle that is the shape of the star field.
+   10. Creates a bounding box that is the same size as the window graphics context passed to the myDrawFlag routine.
+   11. Creates a layer that is initialized with the window graphics context passed to the myDrawFlag routine.
+   12. Gets the graphics context associated with that layer. You'll use this layer for the stripe drawing.
+   13. Sets the fill color to opaque red for the graphics context associated with the stripe layer.
+   14. Fills a rectangle that represents one red stripe.
+   15. Creates another layer that is initialized with the window graphics context passed to the myDrawFlag routine.
+   16. Gets the graphics context associated with that layer. You'll use this layer for the star drawing.
+   17. Sets the fill color to opaque white for the graphics context associated with the star layer.
+   18. Adds the 10 lines defined by the myStarPoints array to the context associated with the star layer.
+   19. Fills the path, which consists of the 10 lines you just added.
+   20. Saves the graphics state of the windows graphics context. You need to do this because you'll draw the same stripe repeatedly, but in different locations.
+   21. Sets up a loop that iterates 7 times, once for each red stripe on the flag.
+   22. Draws the stripe layer (which consists of a single red stripe).
+   23. Translates the current transformation matrix so that the origin is positioned at the location where the next red stripe must be drawn.
+   24. Restores the graphics state to what is was prior to drawing the stripes.
+   25. Sets the fill color to the appropriate shade of blue for the star field. Note that this color has an opacity of 1.0. Although all the colors in this example are opaque, they don't need to be. You can create nice effects with layered drawing by using partially transparent colors. Recall that an alpha value of 0.0 specifies a transparent color.