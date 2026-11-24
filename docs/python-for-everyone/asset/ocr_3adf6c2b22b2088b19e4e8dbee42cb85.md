```
def setColor(self, color):
    self._fill = color
    self._outline = color
```

Note the use of the default argument in the setFill and setOutline methods. A value of None is used when no color is to be used. We specify it here to allow these methods to be used in the same fashion as the corresponding GraphicsCanvas methods; the call canvas.setFillColor() (with no argument) sets the fill color to None.

The following method moves the shape by a given amount:

```
## Moves the shape to a new position by adjusting its (x, y) coordinates.
## param dx: the amount to move in x-direction
## param dy: the amount to move in y-direction

def moveBy(self, dx, dy):
    self._x = self._x + dx
    self._y = self._y + dy
```

Finally, we define the draw method that will be used to draw an individual shape. As indicated earlier, this method has to be overridden for each subclass's specific shape. But there is a common operation that all subclasses have to perform before drawing: setting the drawing colors. Thus, we define the base class's draw method to set the colors. You will see how it is called by the draw method in each subclass in the next section.

```
## Draws the shape on a canvas.
## param canvas: the graphical canvas on which to draw the shape

def draw(self, canvas):
    canvas.setFill(self._fill)
    canvas.setOutline(self._outline)
```

# 10.6.2 Basic Shapes

The class hierarchy contains a number of subclasses for drawing shapes. In this section we limit our focus to only three: the Rectangle, Square, and Line.

A shape class constructor must initialize the coordinates of its upper-left corner.

A rectangle is a geometric shape that is specified by its upper-left corner, width, and height. The Rectangle class inherits from GeometricShape. The constructor passes the upper-left corner to the superclass and stores the width and height.

```
class Rectangle(GeometricShape):
    ## Constructs a width x height rectangle with the upper-left corner at (x, y).
    ## param x: the x-coordinate of the upper-left corner
    ## param y: the y-coordinate of the upper-left corner
    ## param width: the horizontal size
    ## param height: the vertical size
    def __init__(self, x, y, width, height):
        super().__init__(x, y)
        self._width = width
        self._height = height
```

The draw method is overridden in the Rectangle subclass to include the call to the appropriate canvas method:

```
# Overrides the superclass method to draw the rectangle.
def draw(self, canvas):
    super().draw(canvas)
    canvas.drawRect(self.getX(), self.getY(), self._width, self._height)
```