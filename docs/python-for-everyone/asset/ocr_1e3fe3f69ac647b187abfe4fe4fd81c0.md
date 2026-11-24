The constructor of the `GeometricShape` base class needs to define the common instance variables. We pass the x- and y-coordinates as arguments to the constructor:

```
class GeometricShape :
    ## Construct a basic geometric shape.
    ## @param x the x-coordinate of the shape
    ## @param y the y-coordinate of the shape
    #
    def __init__(self, x, y) :
        self.__x = x
        self.__y = y
        self.__fill = None
        self.__outline = "black"
```

Next, we implement the accessor methods, which return the values stored in the instance variables:

```
## Gets the leftmost x-position of the shape.
## @return the x-coordinate
#
def getX(self) :
    return self.__x
```

```
## Gets the topmost y-position of the shape.
## @return the y-coordinate
#
def getY(self) :
    return self.__y
```

The `getWidth` and `getHeight` methods return zero. These methods should be overridden by subclasses.

```
## Gets the width of the shape.
## @return the width
#
def getWidth(self) :
    return 0
```

```
## Gets the height of the shape.
## @return the height
#
def getHeight(self) :
    return 0
```

We define three mutator methods for setting the colors. Two methods set the outline or fill color individually, and the third method sets both to the same color:

```
## Sets the fill color.
## @param color the fill color
#
def setFill(self, color = None) :
    self.__fill = color
```

```
## Sets the outline color.
## @param color the outline color
#
def setOutline(self, color = None) :
    self.__outline = color
```

```
## Sets both the fill and outline colors to the same color.
## @param color the new color
#
```