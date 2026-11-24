```
diameter = diameter - 2 * RING_WIDTH
x = x + RING_WIDTH
y = y + RING_WIDTH
```

Finally, the parameters of the outer circle, which is drawn first, must be initialized before the first iteration of the loop. The diameter of the outer circle is equal to the size of the target. Its bounding box is offset from the window border by TARGET_OFFSET pixels in both the horizontal and vertical directions.

```
diameter = target_size
x = TARGET_OFFSET
y = TARGET_OFFSET
```

# Step 6 Draw the bull's eye in the center.

After drawing the black and white rings, we still have to draw the bull's eye in the center as a red filled circle. When the loop terminates, the circle parameters (position and diameter) will be set to the values needed to draw that circle.

# Step 7 Implement your solution in Python.

The complete program is provided below. Note that we use the setBackground canvas method to set the background color of the canvas to a light gray instead of the default white. (See Appendix D for a complete description of the graphics module.)

# ch04/bullseye.py

```
1 ##
2 # Draws a target with a bull's eye using the number of rings specified by the user.
3 #
4 #
5 from graphics import GraphicsWindow
6 #
7 # Define constant variables.
8 MIN_NUM_RINGS = 2
9 MAX_NUM_RINGS = 10
10 RING_WIDTH = 25
11 TARGET_OFFSET = 10
12 #
13 # Obtain number of rings in the target.
14 numRings = int(input("Enter # of rings in the target: "))
15 while numRings < MIN_NUM_RINGS or numRings > MAX_NUM_RINGS :
16 print("Error: the number of rings must be between",
17 "MIN_NUM_RINGS, "and", MAX_NUM_RINGS)
18 numRings = int(input("Re-enter # of rings in the target: "))
19 #
20 # Determine the diameter of the outermost circle. It has to be drawn first.
21 diameter = (numRings + 1) * RING_WIDTH * 2
22 #
23 # Determine the size of the window based on the size of the outer circle.
24 winSize = diameter + 2 * TARGET_OFFSET
25 #
26 # Create the graphics window and get the canvas.
27 win = GraphicsWindow(winSize, winSize)
28 canvas = win.canvas()
29 #
30 # Use a light gray background for the canvas.
31 canvas.setBackground("light gray")
32 #
33 # Draw the rings, alternating between black and white.
34 x = TARGET_OFFSET
```