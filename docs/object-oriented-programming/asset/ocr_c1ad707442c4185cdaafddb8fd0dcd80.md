# A.6 Working with the Graphics Class

The Graphics class is used to draw different shapes on an applet. These shapes include single lines, rectangles, ovals, and the rest. In addition, the Graphics class provides the methods to fill colors in the various shapes, such as rectangle and oval. Table 23 lists various methods of the Graphics class:

| Method | Description |
| :--- | :--- |
| `abstract void clearRect(int x, int y, int width, height)` | Clears a rectangle by filling with background color. |
| `abstract void clipRect(int x, int y, int width, int height)` | Intersects a clip region with the specified rectangle. |
| `abstract void copyArea(int x, int y, int width, int height, int dx, int dy)` | Copies an area of the component as specified by a region given by dx and dy. Here, dx is the horizontal distance to copy the pixels and dy is the vertical distance to copy the pixels. |
| `abstract Graphics create()` | Creates a new Graphics object. |
| `Graphics create(int x, int y, int width, int height)` | Creates a new Graphics object based on a clip area specified with x, y, width, and height parameter. |
| `abstract void dispose()` | Disposes a graphics context. |
| `void draw3DRect(int x, int y, int width, int height, boolean raised)` | Draws a 3D highlighted outline of a rectangle. |
| `abstract void drawArc(int x, int y, int width, int height, int startAngle, int arcAngle)` | Draws a circular or elliptical arc. |
| `void drawBytes(byte[] data, int offset, int length, int x, int y)` | Draws text given by the byte array. |
| `void drawChars(char[] data, int offset, int length, int x, int y)` | Draws the text given by the character array. |
| `abstract boolean drawImage(Image img, int x, int y, Color bgcolor, ImageObserver observer)` | Draws image specified with img, x, y, bgcolor, and observer parameters. |
| `abstract boolean drawImage(Image img, int x, int y, int width, int height, Color bgcolor, ImageObserver observer)` | Draws image specified with img, x, y, and bgcolor parameters. |