# FIGURE A-12 The gwindow.h interface (page 7 of 9)

/* Method: setColor
 * Usage: gw.setColor(color);
 *
 * Sets the color used for drawing. The color parameter is usually one of
 * the predefined color names from Java: BLACK, BLUE, CYAN, DARK_GRAY,
 * GRAY, GREEN, LIGHT_GRAY, MAGENTA, ORANGE, PINK, RED, WHITE, or YELLOW.
 * The case of the individual letters in the color name is ignored, as are
 * spaces and underscores, so that the Java color DARK_GRAY could be
 * written as "Dark Gray".
 *
 * The color can also be specified as a string in the form "#rrggbb" where
 * rr, gg, and bb are pairs of hexadecimal digits indicating the red,
 * green, and blue components of the color.
 */
void setColor(std::string color);

/* Method: getColor
 * Usage: string color = gw.getColor();
 *
 * Returns the current color as a string in the form "#rrggbb". In this
 * string, the values rr, gg, and bb are two-digit hexadecimal values
 * representing the red, green, and blue components of the color,
 * respectively.
 */
std::string getColor() const;

/* Method: saveGraphicsState
 * Usage: gw.saveGraphicsState();
 *
 * Saves the state of the graphics context. This function is used in
 * conjunction with restoreGraphicsState() to avoid changing the state set
 * up by the client.
 */
void saveGraphicsState();

/* Method: restoreGraphicsState
 * Usage: gw.restoreGraphicsState();
 *
 * Restores the graphics state from the most recent call to
 * saveGraphicsState() .
 */
void restoreGraphicsState();