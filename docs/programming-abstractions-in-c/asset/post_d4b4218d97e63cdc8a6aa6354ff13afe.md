
### FIGURE 2-14 Implementation of the random number library

```cpp
/*
 * File: random.cpp
 *
 * This file implements the random.h interface.
 */
#include <cstdint>
#include <cmath>
#include <ctime>
#include "random.h"
using namespace std;

/* Private function prototype */
void initRandomSeed();

/*
 * Implementation notes: randomInteger
 * -----------------------------------
 * The code for randomInteger produces the number in four steps:
 *
 * 1. Generate a random real number d in the range [0 . . 1).
 * 2. Scale the number to the range [0 . . N) where N is the number of values.
 * 3. Translate the number so that the range starts at the appropriate value.
 * 4. Convert the result to the next lower integer.
 *
 * The implementation is complicated by the fact that both the expression
 *
 * RAND_MAX + 1
 *
 * and the expression for the number of values
 *
 * high - low + 1
 *
 * can overflow the integer range. These calculations must therefore be
 * performed using doubles instead of ints.
 */
int randomInteger(int low, int high) {
    initRandomSeed();
    double d = rand() / (double(RAND_MAX) + 1);
    double s = d * (double(high) - low + 1);
    return int(floor(low + s));
}
```

### FIGURE 2-14 Implementation of the random number library (continued)

```cpp
/* 
 * Implementation notes: randomReal 
 * 
 * The code for randomReal is similar to that for randomInteger, 
 * without the final conversion step. 
 */
double randomReal(double low, double high) {
   initRandomSeed();
   double d = rand() / (double(RAND_MAX) + 1);
   double s = d * (high - low);
   return low + s;
}
```

```cpp
/* 
 * Implementation notes: randomChance 
 * 
 * The code for randomChance calls randomReal(0, 1) and then checks 
 * whether the result is less than the requested probability. 
 */
bool randomChance(double p) {
   initRandomSeed();
   return randomReal(0, 1) < p;
}
```

```cpp
/* 
 * Implementation notes: setRandomSeed 
 * 
 * The setRandomSeed function simply forwards its argument to srand. 
 * The call to initRandomSeed is required to set the initialized flag. 
 */
void setRandomSeed(int seed) {
   initRandomSeed();
   srand(seed);
}
```

```cpp
/* 
 * Implementation notes: initRandomSeed 
 * 
 * The initRandomSeed function declares a static variable that keeps track 
 * of whether the seed has been initialized. The first time initRandomSeed 
 * is called, initialized is false, so the seed is set to the current time. 
 */
void initRandomSeed() {
   static bool initialized = false;
   if (!initialized) {
      srand((int) time(NULL));
      initialized = true;
   }
}
```

### 2.9 A brief tour of the graphics library

One of the challenges of using C++ as a teaching language is that C++ doesn’t offer a standard graphics library. Although it is perfectly possible to learn about data structures and algorithms without using graphics, having a graphics library makes the process a lot more fun. And because you’re likely to learn things more easily if you can have a little fun along the way, the Stanford libraries include an interface called graphics.h that supports simple two-dimensional graphics on the platforms you’re most likely to be using.

Before looking at the contents of the graphics.h interface, it makes sense to consider a simple example that illustrates the capabilities of the graphics library. Just as the first program in Chapter 1 was the classic “hello, world” program, it is appropriate to begin this section with the GraphicHelloWorld program shown in Figure 2-15, which draws “hello, world” in big letters across the graphics window. And just to give the output some color, the program draws the string in white letters on top of a large blue rectangle. The output of the program, which includes several annotations to illustrate the coordinate system used in the graphics library, appears at the top of the next page in Figure 2-16.

The first line in the main program for GraphicHelloWorld is a call to the function initGraphics, which has the effect of initializing the graphics window and displaying it on the screen. Inside the graphics window, coordinates are measured in units called pixels, which are the individual dots that cover the surface

### FIGURE 2-15 Graphical version of the HelloWorld program

```cpp
/*
 * File: GraphicHelloWorld.cpp
 * ---------------------------
 * This program writes "hello, world" in white on top of a blue
 * rectangle in the graphics window.
 */

#include "graphics.h"
using namespace std;

int main() {
   initGraphics();
   setColor("BLUE");
   fillRect(50, 50, 300, 150);
   setColor("SansSerif-Bold-48");
   setColor("WHITE");
   drawString("hello, world", 60, 140);
   return 0;
}
```

### FIGURE 2-16 Annotated output of GraphicHelloWorld

![](img/0b1a45d6f24e03accf8c3b950de16661_120_0.png)

of the display screen. By default, the `initGraphics` function creates a relatively small window. You can, however, specify an explicit window size by calling

```
initGraphics(width, height);
```

where `width` and `height` are the desired number of pixels in each dimension.

Coordinates in the graphics window are represented using a pair of values `(x, y)` where the `x` and `y` values represent the distance in that dimension from the **origin**, which is the point `(0, 0)` in the upper left corner of the window. As in traditional Cartesian coordinates, the value for `x` increases as you move rightward across the window. Having the location of the origin in the upper left corner, however, means that the `y` value increases as you move downward, which is precisely opposite to the usual Cartesian plane. Computer-based graphics packages invert the `y` coordinate because text moves downward on the page. By having `y` values increase as you move downward, successive lines of text appear at increasing values of `y`.

The rest of the code for `GraphicHelloWorld` consists of calls to functions in the `graphics.h` interface, which is summarized in Table 2-2. The descriptions of those functions are somewhat cursory, and may not be sufficient in themselves for you to understand the intricacies of the graphics library. Given that the graphics library is only an optional component of this textbook, however, it isn't appropriate to go through every one of those functions in complete detail.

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
