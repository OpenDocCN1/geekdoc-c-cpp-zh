# FIGURE A-12 The gwindow.h interface (page 3 of 9)

```
/* Method: drawImage
 * Usage: gw.drawImage(filename, pt);
 * gw.drawImage(filename, x, y);
 * gw.drawImage(filename, bounds);
 * gw.drawImage(filename, x, y, width, height);
 *
 * Draws the image from the specified file with its upper left corner at
 * the specified point. The forms of the call that include the bounds
 * scale the image so that it fits inside the specified rectangle.
 */
void drawImage(std::string filename, const GPoint & pt);
void drawImage(std::string filename, double x, double y);
void drawImage(std::string filename, const GRectangle & bounds);
void drawImage(std::string filename, double x, double y,
               double width, double height);
```

```
/* Method: drawLine
 * Usage: gw.drawLine(p0, p1);
 * gw.drawLine(x0, y0, x1, y1);
 *
 * Draws a line connecting the specified points.
 */
void drawLine(const GPoint & p0, const GPoint & p1);
void drawLine(double x0, double y0, double x1, double y1);
```

```
/* Method: drawPolarLine
 * Usage: GPoint p1 = gw.drawPolarLine(p0, r, theta);
 * GPoint p1 = gw.drawPolarLine(x0, y0, r, theta);
 *
 * Draws a line of length r in the direction theta from the initial point.
 * The angle theta is measured in degrees counterclockwise from the +x
 * axis. The method returns the end point of the line.
 */
GPoint drawPolarLine(const GPoint & p0, double r, double theta);
GPoint drawPolarLine(double x0, double y0, double r, double theta);
```

```
/* Method: drawOval
 * Usage: gw.drawOval(bounds);
 * gw.drawOval(x, y, width, height);
 *
 * Draws the frame of a oval with the specified bounds.
 */
void drawOval(const GRectangle & bounds);
void drawOval(double x, double y, double width, double height);
```