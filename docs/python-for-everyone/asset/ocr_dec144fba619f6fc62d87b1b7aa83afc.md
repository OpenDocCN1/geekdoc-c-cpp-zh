| Method | Description |
| :--- | :--- |
| `w = GraphicsWindow()`<br>`w = GraphicsWindow(width, height)` | Creates a new graphics window with an empty canvas. The size of the canvas is 400 x 400 unless another size is specified. |
| `w.canvas()` | Returns the object representing the canvas contained in the graphics window. |
| `w.wait()` | Keeps the graphics window open and waits for the user to click the “close” button. |

created when you create the GraphicsWindow object. The canvas method gives you access to the object representing that canvas. It will be used in the next step.

+   4. Create your drawing.
+   Geometric shapes and text are drawn on the canvas using methods defined in the GraphicsCanvas class. These methods will be described in the following sections. For now, we’ll draw a rectangle:
+   canvas.drawRect(15, 10, 20, 30)

+   5. Wait for the user to close the graphics window:
+   win.wait()

After drawing the scene on the canvas, the program has to stop or pause and wait for the user to close the window (by clicking the close button). Without this statement, the program would terminate immediately and the graphics window would disappear, leaving no time for you to see your drawing.

The simple program below produces the graphics window shown in Figure 6.

```
ch02/window.py

1 ##
2 # This program creates a graphics window with a rectangle. It provides the
3 # template used with all of the graphical programs used in the book.
4 #
5 #
6 #
7 from graphics import GraphicsWindow
8 # Create the window and access the canvas.
9 win = GraphicsWindow()
10 canvas = win.canvas()
11 # Draw on the canvas.
12 canvas.drawRect(5, 10, 20, 30)
13 #
14 # Wait for the user to close the window.
15 win.wait()
```