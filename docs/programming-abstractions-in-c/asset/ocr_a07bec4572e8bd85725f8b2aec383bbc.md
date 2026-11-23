# FIGURE A-12 The gwindow.h Interface (page 9 of 9)

```
/** Function: getFullScreenWidth
 * Usage: width = getFullScreenWidth();
 *
 *
 * Returns the width of the entire display screen.
 */
double getFullScreenWidth();
```

```
/** Function: getFullScreenHeight
 * Usage: height = getFullScreenHeight();
 *
 *
 * Returns the height of the entire display screen.
 */
double getFullScreenHeight();
```

```
/** Function: getGraphicsWindow
 * Usage: getGraphicsWindow();
 *
 * Returns a reference to the graphics window created by initGraphics.
 * Because GWindow objects cannot be copied, the result of
 * getGraphicsWindow must be used directly and cannot be assigned to a
 * variable.
 */
GWindow & getGraphicsWindow();
```

```
/** Function: convertColorToRGB
 * Usage: int rgb = convertColorToRGB(colorName);
 *
 *
 * Converts a color name into an integer that encodes the red, green, and
 * blue components of the color.
 */
int convertColorToRGB(std::string colorName);
```

```
/** Function: convertRGBToColor
 * Usage: int colorName = convertRGBToColor(rgb);
 *
 *
 * Converts an rgb value into a color name in the form "#rrggbb". Each of
 * the rr, gg, and bb values are two-digit hexadecimal numbers indicating
 * the intensity of that component.
 */
std::string convertRGBToColor(int rgb);
#endif
```