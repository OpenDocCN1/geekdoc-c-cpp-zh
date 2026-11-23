# FIGURE A-12 The gwindow.h interface (page 8 of 9)

```
/* Method: getWindowWidth
 * Usage: double width = gw.getWindowWidth();
 * ------------------------------
 * Returns the width of the graphics window in pixels.
 */
double getWindowWidth() const;

/* Method: getWindowHeight
 * Usage: double height = gw.getWindowHeight();
 * ------------------------------
 * Returns the height of the graphics window in pixels.
 */
double getWindowHeight() const;

/* Method: repaint
 * Usage: gw.repaint();
 * ------------------------------
 * Schedule a repaint on this window.
 */
void repaint();

/* Method: setWindowTitle
 * Usage: gw.setWindowTitle(title);
 * ------------------------------
 * Sets the title of the graphics window.
 */
void setWindowTitle(std::string title);

/* Method: getWindowTitle
 * Usage: string title = gw.getWindowTitle();
 * ------------------------------
 * Returns the title of the graphics window.
 */
std::string getWindowTitle() const;

#include "private/gwindowpriv.h"
};
```