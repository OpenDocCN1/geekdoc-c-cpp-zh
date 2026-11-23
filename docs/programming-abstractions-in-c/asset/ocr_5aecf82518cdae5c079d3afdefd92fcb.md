| Function | Description |
| :--- | :--- |
| `initGraphics()`<br>`initGraphics(width, height)` | Initializes the graphics window. If width and height are omitted, this function creates a window with a default size. |
| `drawLine(x0, y0, x1, y1)` | Draws a line from the point (x0, y0) to the point (x1, y1). |
| `drawPolarLine(x, y, r, theta)` | Draw a line from the point (x, y) that extends r pixel units at angle theta relative to the +x axis. This function returns the endpoint of the line as a GPoint. |
| `drawRect(x, y, width, height)` | Draws the frame of the rectangle with the specified bounds. |
| `fillRect(x, y, width, height)` | Fills the rectangle with the specified bounds. |
| `drawOval(x, y, width, height)` | Draws the frame of the oval inscribed in the specified rectangle. |
| `fillOval(x, y, width, height)` | Fills the oval inscribed in the specified rectangle. |
| `drawArc(x, y, width, height, start, sweep)` | Draws an elliptical arc. The x, y, width, and height parameters specify the bounding rectangle of the complete ellipse. The start parameter indicates the angle at which the arc begins; the sweep parameter indicates how far the arc extends. Both angles are measured in degrees counterclockwise from the +x axis. |
| `fillArc(x, y, width, height, start, sweep)` | Fills the wedge-shaped area bounded by the elliptical arc that would be produced by drawArc and the radial lines connecting the endpoints of the arc to the center of the ellipse. |
| `drawImage(filename, x, y)` | Draws the image from the specified file with its upper left corner at the point (x, y). The graphics library looks for its image file in the current directory and then in a subdirectory called images. |
| `drawString(str, x, y)` | Draws the string str so that its baseline origin appears at the point (x, y). The string appears in the current font and color. |
| `getStringWidth(str)` | Returns the width of the string str in the current font. |
| `setFont(font)` | Sets the font, where font is in the form "family-style-size". |
| `getFont()` | Returns the current font in the form "family-style-size". |
| `setColor(color)` | Sets the current color The color parameter is either one of the standard color names or a string in the form "#rrggbb". |
| `getColor()` | Returns the current color in the form "#rrggbb". |
| `saveGraphicsState()` | Saves the state of the graphics context. |
| `restoreGraphicsState()` | Restores the graphics state from the most recent save. |
| `getWindowWidth()` | Returns the width of the graphics window in pixels. |
| `getWindowHeight()` | Returns the height of the graphics window in pixels. |
| `repaint()` | Initiates an immediate update of the graphics window. |
| `pause(milliseconds)` | Repaints the window and then pauses for the specified time. |