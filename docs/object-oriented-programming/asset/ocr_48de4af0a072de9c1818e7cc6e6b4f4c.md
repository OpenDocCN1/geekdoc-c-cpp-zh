# Table 23: Discussing the Methods of the Graphics Class

| Method | Description |
| :--- | :--- |
| RectangleHeight | |
| void finalize() | Handles garbage collection of a graphics context. |
| abstract Shape getClip() | Gets the clipping area of an arbitrary shape. |
| abstract Rectangle getClipBounds() | Gets bounded rectangle of an arbitrary shape. |
| Rectangle getClipBounds(Rectangle r) | Gets bounded rectangle of a clipping area with r parameter. |
| abstract Color getColor() | Gets the current color of a graphics context. |
| abstract Font getFont() | Gets a font. |
| FontMetrics getFontMetrics() | Gets a font metrics of a font. |
| abstract FontMetrics getFontMetrics(Font f) | Gets a font metrics of a font. |
| boolean hitClip(int x, int y, int width, int height) | Returns true if the rectangular area intersects the rectangle of a clipping area. |
| abstract void setClip(int x, int y, int width, int height) | Sets a clip to a rectangle shape formed by the coordinates passed as parameter. |
| abstract void setClip(Shape clip) | Sets a clipping area to an arbitrary clip shape specified with the object (clip) of the Shape Interface. |
| abstract void setColor(Color c) | Sets this graphics context s color to the given color. |
| abstract void setFont(Font font) | Sets this graphics context s font to given font. |
| abstract void setPaintMode() | Sets the paint mode of a graphics context with current color. |
| abstract void setXORMode(Color c1) | Sets a paint mode to alternate between graphics context s current color and new given color using XOR operation. |
| abstract void translate(int x, int y) | Translates the origin of a graphics context with the specified point (x, y). |

You can use methods listed in Table 23 to draw shape, such as line, rectangle, oval, arc, and polygon, and get the current font and color of an applet.

In the next section, let's draw the following shapes by using the Graphics class:

+   * Lines
+   * Rectangles
+   * Ovals
+   * Arcs
+   * Polygon

Let's discuss these in detail one by one in the next subsections.