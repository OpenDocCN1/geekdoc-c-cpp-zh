# FIGURE A-9 The graphics.h interface (page 3 of 8)

```
/* Function: drawPolarLine
 * Usage: GPoint pl = drawPolarLine(p0, r, theta);
 * GPoint pl = drawPolarLine(x0, y0, r, theta);
 *
 * Draws a line of length r in the direction theta from the initial point.
 * The angle theta is measured in degrees counterclockwise from the +x
 * axis. The function returns the end point of the line.
 */
GPoint drawPolarLine(const GPoint & p0, double r, double theta);
GPoint drawPolarLine(double x0, double y0, double r, double theta);

/* Function: drawOval
 * Usage: drawOval(bounds);
 * drawOval(x, y, width, height);
 *
 * Draws the frame of a oval with the specified bounds.
 */
void drawOval(const GRectangle & bounds);
void drawOval(double x, double y, double width, double height);

/* Function: fillOval
 * Usage: fillOval(bounds);
 * fillOval(x, y, width, height);
 *
 * Fills the frame of a oval with the specified bounds.
 */
void fillOval(const GRectangle & bounds);
void fillOval(double x, double y, double width, double height);

/* Function: drawRect
 * Usage: drawRect(bounds);
 * drawRect(x, y, width, height);
 *
 * Draws the frame of a rectangle with the specified bounds.
 */
void drawRect(const GRectangle & bounds);
void drawRect(double x, double y, double width, double height);
```