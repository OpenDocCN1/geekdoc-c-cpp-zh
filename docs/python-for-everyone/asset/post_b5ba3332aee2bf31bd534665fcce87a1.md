
- **c.drawText(x, y, text)**
  This method draws text on the canvas. The text is drawn relative to the anchor point (x, y). The default position of the anchor point is the northwest corner of the bounding box that supports the text. If the string contains newline characters, multiple lines of text will be drawn.

  **Parameters:**
  - x, y The coordinates of the anchor point
  - text The string containing the text to be drawn

  **Returns:**
  - An integer value that uniquely identifies the text on the canvas

- **c.drawVector(x1, y1, x2, y2)**
  This method draws a line between two points with an arrowhead at the end point.

  **Parameters:**
  - x1, y1 The coordinates of the starting point given as integers
  - x2, y2 The coordinates of the end point given as integers

  **Returns:**
  - An integer value that uniquely identifies the vector on the canvas

- **c.height()**
  This method returns the height (vertical size) of the canvas.

  **Returns:**
  - The height of the canvas

- **c.width()**
  This method returns the width (horizontal size) of the canvas.

  **Returns:**
  - The width of the canvas

- **c.setAnchor(position)**
  This method sets the anchor position used when drawing new text on the canvas. The position is a point on the bounding box that surrounds the text; it is specified as a geographic direction.

  **Parameter:**
  - position The anchor position given as a string, which must be one of "n", "s", "e", "w", "nw", "ne", "sw", "se", or "center"

- **c.setArcStyle(style)**
  This method sets the style used to draw new arcs on the canvas. An arc can be drawn three ways: as a pie slice in which lines are drawn from the perimeter to the circle's center, as an arc in which only the perimeter section is drawn, or as a chord in which the ends of the arc are connected with a straight line.

  **Parameter:**
  - style The arc style given as string, which must be one of "slice", "arc", or "chord"

- **c.setBackground(name)**
- **c.setBackground(red, green, blue)**
  This method sets the background color of the canvas. The color can be specified by name or by the values of its red, green, and blue components.

  **Parameters:**
  - name The color name given as a string
  - red, green, blue Integers in the range 0 through 255

- **c.setColor(name)**
- **c.setColor(red, green, blue)**
  This method sets both the fill and outline color used to draw new shapes and text on the canvas to the same color. The color can be specified by name or by the values of its red, green, and blue components.

  **Parameters:**
  - name The color name given as a string
  - red, green, blue Integers in the range 0 through 255

- **c.setFill()**
- **c.setFill(name)**
- **c.setFill(red, green, blue)**
  This method sets the color used to fill new shapes drawn on the canvas. The color can be specified by name or by the values of its red, green, and blue components. If no argument is given, the fill color is cleared.

  **Parameters:**
  - `name` The color name given as a string
  - `red`, `green`, `blue` Integers in the range 0 through 255

- **c.setFont(family, style, size)**
  This method sets the font used to draw new text on the canvas. A font is specified by three characteristics: family, size, and style.

  **Parameters:**
  - `family` The font name given as a string, which must be one of "arial", "courier", "times", or "helvetica"
  - `style` The font style given as a string, which must be one of "normal", "bold", "italic", or "bold italic"
  - `size` The point size of the font given as a positive integer

- **c.setHeight(size)**
  This method changes the height of the canvas.

  **Parameter:**
  - `size` A positive integer indicating the new height

- **c.setJustify(style)**
  This method sets the justification used when drawing multiple lines of text on the canvas.

  **Parameter:**
  - `style` The justification style given as a string, which must be one of "left", "right", or "center"

- **c.setLineWidth(size)**
  This method sets the width of new lines drawn on the canvas.

  **Parameter:**
  - `size` An integer value >= 0

- **c.setLineStyle(style)**
  This method sets the style used to draw new lines on the canvas. Lines can be solid or dashed.

  **Parameter:**
  - `style` The line style given as a string, which must be either "solid" or "dashed"

- **c.setOutline()**
- **c.setOutline(name)**
- **c.setOutline(red, green, blue)**
  This method sets the color used to draw new lines and text on the canvas. The color can be specified by name or by the values of its red, green, and blue components. If no argument is given, the outline color is cleared.

  **Parameters:**
  - `name` The color name given as a string
  - `red`, `green`, `blue` Integers in the range 0 through 255

- **c.setWidth(size)**
  This method changes the width of the canvas.

  **Parameter:**
  - `size` A positive integer indicating the new width

## ImageWindow Class

- **w = ImageWindow()**
- **w = ImageWindow(width, height)**
  This function creates a new image window in which an RGB color image can be displayed. The size defaults to 400 by 400 pixels unless the width and height values are provided.

  **Parameters:** width, height The size of the image contained in the window
  **Returns:** The image window object

- **w.close()**
  This method closes the image window and permanently removes it from the desktop. An image window cannot be used after it has been closed.

- **w.getPixel(row, col)**
  This method returns the color of a specific pixel in the image as a 3-tuple containing the red, green, and blue component values.

  **Parameters:** row, col The vertical and horizontal coordinates of the pixel
  **Returns:** A tuple containing the color component values

- **w.hide()**
  This method hides or iconizes the image window. The window remains open and usable, but it is not visible on the desktop. If the window is not valid, an exception is raised.

- **w.isValid()**
  This method determines whether the image window is valid (opened).

  **Returns:** True if the image window is valid (opened) or False if it is closed

- **w.setPixel(row, col, red, green, blue)**
- **w.setPixel(row, col, color)**
  This method sets the color of a specific pixel in the image. The color can be specified by individual values for its red, green, and blue components or by a 3-tuple that contains the three component values (red, green, blue).

  **Parameters:**
  - row, col The vertical and horizontal coordinates of the pixel
  - color A tuple containing three integers in the range 0 through 255
  - red, green, blue Integers in the range 0 through 255

- **w.setTitle(title)**
  This method sets the text to be displayed in the title bar of the window.

  **Parameter:** title The window title given as a string.

- **w.show()**
  This method displays the image window on the desktop. If the window is not valid, an exception is raised.

- **w.wait()**
  This method keeps the image window open and waits for the user to click the “close” button in the title bar or for the program to call the close method.

## Binary Numbers

Decimal notation represents numbers as powers of 10, for example

```
1729_decimal = 1 x 10^3 + 7 x 10^2 + 2 x 10^1 + 9 x 10^0
```

There is no particular reason for the choice of 10, except that several historical number systems were derived from people’s counting with their fingers. Other number systems, using a base of 12, 20, or 60, have been used by various cultures throughout human history. However, computers use a number system with base 2 because it is far easier to build electronic hardware that work with two values, which can be represented by a current being either off or on, than it would be to represent 10 different values of electrical signals. A number written in base 2 is also called a _binary_ number.

For example,

```
1101_binary = 1 x 2^3 + 1 x 2^2 + 0 x 2^1 + 1 x 2^0 = 8 + 4 + 1 = 13
```

For digits after the “decimal” point, use negative powers of 2.

```
1.101_binary = 1 x 2^0 + 1 x 2^-1 + 0 x 2^-2 + 1 x 2^-3
= 1 + 1/2 + 1/8
= 1 + 0.5 + 0.125 = 1.625
```

In general, to convert a binary number into its decimal equivalent, simply evaluate the powers of 2 corresponding to digits with value 1, and add them up. Table 1 shows the first powers of 2.

To convert a decimal integer into its binary equivalent, keep dividing the integer by 2, keeping track of the remainders. Stop when the number is 0. Then write the remainders as a binary number, starting with the _last_ one. For example,

- 100 ÷ 2 = 50 remainder 0
- 50 ÷ 2 = 25 remainder 0
- 25 ÷ 2 = 12 remainder 1
- 12 ÷ 2 = 6 remainder 0
- 6 ÷ 2 = 3 remainder 0
- 3 ÷ 2 = 1 remainder 1
- 1 ÷ 2 = 0 remainder 1

Therefore, 100_decimal = 1100100_binary.
