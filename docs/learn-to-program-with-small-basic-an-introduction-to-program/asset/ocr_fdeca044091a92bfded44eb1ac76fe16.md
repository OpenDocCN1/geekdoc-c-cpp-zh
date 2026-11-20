```
20 Turtle.Turn(360 / repeatCount)
21 EndFor
```

# Listing 5-11: Rotating two similar polygons

This program rotates two hexagons (the first has a side length of 30, and the second has a side length of 40) eight times. The outer loop in line 8 repeats up to the number in repeatCount. Each time the program loops, the code performs three actions:

+   1. Draw the first polygon using the side length in sideLen1 on line 10.
+   2. Draw the second polygon using the side length in sideLen2 on line 15.
+   3. Turn the turtle to get ready for the next round of the loop (line 20).

![](bbox=[0.745, 0.25, 0.9, 0.355])

Figure 5-18 shows the output of this program.

Now try using the repeatCount values in Figure 5-19 to create lots of different patterns. Try setting sideLen1 = 40 and sideLen2 = 60!

![](bbox=[0.25, 0.46, 0.42, 0.6])

![](bbox=[0.45, 0.46, 0.62, 0.6])

![](bbox=[0.65, 0.46, 0.85, 0.6])

![](bbox=[0.25, 0.66, 0.42, 0.8])

![](bbox=[0.45, 0.66, 0.62, 0.8])

![](bbox=[0.65, 0.66, 0.85, 0.8])

# Figure 5-19: Some of the patterns you can create by experimenting with Listing 5-11

Experiment with this program to see what other shapes you can discover!