# FIGURE A-12 The gwindow.h interface (page 1 of 9)

```
/*
 * File: gwindow.h
 * --------------------------
 * This class defines a graphics window.
 */

#ifndef _gwindow_h
#define _gwindow_h

#include <string>
#include "gtypes.h"
#include "vector.h"

/*
 * Class: GWindow
 * --------------------------
 * This class represents a graphics window that can be displayed on the
 * screen.
 */

class GWindow {
public:

/*
 * Constructor: GWindow
 * Usage: GWindow gw(width, height);
 * --------------------------
 * Creates a window of the specified size but does not display it on the
 * screen until the client calls setVisible(true).
 */

GWindow(double width, double height);

/*
 * Method: close
 * Usage: gw.close();
 * --------------------------
 * Deletes the window from the screen. Calling any method on a window that
 * has been closed generates an error.
 */

void close();

/*
 * Method: clear
 * Usage: gw.clear();
 * --------------------------
 * Clears the contents of the graphics window.
 */

void clear();
```