# 12.7.2 Exercises

+   1. Create a panel that draws several geometric shapes with different types of paints and strokes.
+   2. Use the `java.awt.geom.Area` type and create an interesting shape.
+   3. Use the `java.awt.geom.Path2D` type to make an interesting shape that includes at least one section that is not a line.
+   4. Use a gradient style paint and `Timer` to make a pattern where the colors move.
+   5. Use a dotted line on a wide stroke along with a `Timer` where the dotted line moves with the `Timer` ticks.
+   6. Write a script where you control the movement of a geometric figure with the arrows keys. Put another figure at the location of the mouse click draw them in a different color when the two intersect.
+   7. Polish up the evade game from the end of the chapter.

# 12.7.3 Projects

+   1. If you did project 1 (p.243) you should have noticed that looking at the numbers to figure out what is going on is quite a pain. To see if particles are moving properly it really does help to have a plot of their motion. For this project you will add a GUI with a custom-drawn panel onto that program so that you can draw where particles are located.
+   
+   The only challenge in doing this is getting from the coordinates that your particles are at to coordinates that fit in a normal window. There are two ways to do this. One is to do the math yourself. Specify a minimum and maximum value for x and y and use linear equations to transform from the range (min, max) to (0, width) or (0, height). You can also do this with an AffineTransform using a combination of scale and translate. There is benefit with each approach and neither is significantly harder than the other.
+   
+   To make the GUI more functional you could include TextFields that allow the user to change the values of Xmin, Xmax, Ymin, and Ymax. You could also include a CheckBox that lets the user select whether the background is cleared each time particles are drawn. Without clearing, you will see the paths of the particles as they move. With clearing you will only see whatever shapes you use to draw the particles.
+   
+   2. For this project you should write a script that reads in a text file of numbers and plots the data. You can pick what style of plotting you want to enable and what format the data should be in. As with the previous project, the main challenge in this is to convert from the coordinates that the data points are in to something that appears nicely on screen.
+   
+   3. The movie Tron (http://www.imdb.com/title/tt0084827/), released in 1982, included a number of different early arcade-style games. One of these, light cycles, can be simplified down to a level where it is very easy to write. For this project, you will do just that.
+   
+   In the game, the players ride cycles that leave colored walls behind them. Running