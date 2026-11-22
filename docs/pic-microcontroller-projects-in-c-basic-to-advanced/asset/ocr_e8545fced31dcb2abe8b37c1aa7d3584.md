0–127, valid y coordinates are 0–63, and valid colors are 0–2, where 0 clears the dot, 1 places a dot, and 2 inverts the dot.

```
Example Call: Glcd_Dot(0, 10, 1); // Place a dot at x = 0, y = 10
```

# Glcd_Line

This function draws a line on the GLCD. The arguments passed to the function are

+   - x_start: x coordinate of the line starting position (0 to 127)
+   - y_start: y coordinate of the line starting position (0 to 63)
+   - x_end: x coordinate of the line ending position (0 to 127)
+   - y_end: y coordinate of the line ending position (0 to 63)
+   - colour: The colour value between 0 and 2. 0 is white, 1 is black, and 2 inverts each dot.

```
Example Call: Glcd_Line(0, 0, 5, 10, 1); // Draw a line from (0,0) to (5,10)
```

# Glcd_V_Line

This function draws a vertical line on the GLCD. The arguments passed to the function are

+   - y_start: y coordinate of the line starting position (0 to 63)
+   - y_end: y coordinate of the line ending position (0 to 63)
+   - x_pos: x coordinate of the vertical line (0 to 127)
+   - colour: The colour value between 0 and 2. 0 is white, 1 is black, and 2 inverts each dot.

```
Example Call: Glcd_V_Line(4, 10, 5, 1); // Draw a line from (5,4) to (5,10)
```

# Glcd_H_Line

This function draws a horizontal on the GLCD. The arguments passed to the function are

+   - x_start: x coordinate of the line starting position (0 to 127)
+   - x_end: x coordinate of the line ending position (0 to 127)
+   - y_pos: y coordinate of the vertical line (0 to 63)
+   - colour: The colour value between 0 and 2. 0 is white, 1 is black, and 2 inverts each dot.

```
Example Call: Glcd_H_Line(15, 55, 25, 1); // Draw a line from (15,25) to (55,25)
```

# Glcd_Rectangle

This function draws a rectangle on the GLCD. The arguments passed to the function are

+   - x_upper_left: x coordinate of the upper left corner of rectangle (0 to 127)
+   - y_upper_left: y coordinate of the upper left corner of rectangle (0 to 63)