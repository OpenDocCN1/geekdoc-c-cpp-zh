

![](img/750b92790cdabe8df976962ba8bc905d_566_0.png)

```python
def getWidth(self) :
    return abs(self._endX - self._startX)

def getHeight(self) :
    return abs(self._endY - self._startY)
```

最后，我们需要重写 moveBy 方法，使其除了调整左上角之外，还能调整起始点和结束点。

```python
def moveBy(self, dx, dy) :
    super().moveBy(dx, dy)
    self._startX = self._startX + dx
    self._startY = self._startY + dy
    self._endX = self._endX + dx
    self._endY = self._endY + dy
```

下面的程序说明了几何图形类的用法。有关几何图形类的实现，请参阅配套代码中 ch10/shapes.py 模块。

### ch10/testshapes.py

```python
## This program tests several of the geometric shape classes.
#
from graphics import GraphicsWindow
from shapes import Rectangle, Line

# Create the window.
win = GraphicsWindow()
canvas = win.canvas()

# Draw a rectangle.
rect = Rectangle(10, 10, 90, 60)
rect.setFill("light yellow")
rect.draw(canvas)

# Draw another rectangle.
rect.moveBy(rect.getWidth(), rect.getHeight())
rect.draw(canvas)

# Draw six lines of different colors.
colors = ["red", "green", "blue", "yellow", "magenta", "cyan"]
line = Line(10, 150, 300, 150)
for i in range(5) :
    line.setColor(colors[i])
    line.draw(canvas)
    line.moveBy(10, 10)
win.wait()
```

## 10.6.3 图形组

> 图形组包含一起绘制和移动的图形。

层次图中所示的 Group 子类实际上并不绘制几何图形。相反，它是一个图形容器。Group 类可用于将基本几何图形分组以创建复杂图形。例如，假设你使用一个矩形、一个表示门把手的圆和一个表示猫眼的圆来构建一扇门。这三个组件可以存储在一个 Group 中，其中各个图形的位置是相对于组的位置定义的。这样，整个组可以移动到不同的位置，而无需移动每个单独的图形。创建后，可以通过单次调用其 draw 方法来绘制整个组。此外，Group 可以存储其他组，因此你可以创建更复杂的场景。

当向 Group 对象添加新图形时，边界框的宽度和高度会扩大以围住新图形。图 10 说明了由三个图形组成的组的边界框。

要创建一个 Group，需提供其边界框左上角的坐标。该类定义了一个实例变量，用列表存储图形。

```python
class Group(GeometricShape) :
    ## Constructs the group with its bounding box positioned at (x, y).
    # @param x the x-coordinate of the upper-left corner of the bounding box
    # @param y the y-coordinate of the upper-left corner of the bounding box
    def __init__(self, x = 0, y = 0) :
        super().__init__(x, y)
        self._shapeList = []
```

![](img/750b92790cdabe8df976962ba8bc905d_567_0.png)

图 10 组的边界框

向组添加图形涉及多个步骤。首先，必须将图形追加到列表中：

```python
# Adds a shape to the group.
# @param shape the shape to be added
#
def add(self, shape) :
    self._shapeList.append(shape)
```

各个图形的位置是相对于组边界框左上角定义的。必须确保每个图形位于该点的下方和右侧。如果不是，则需要移动它。

```python
# Keep the shape within top and left edges of the bounding box.
if shape.getX() < 0 :
    shape.moveBy(-shape.getX(), 0)
if shape.getY() < 0 :
    shape.moveBy(0, -shape.getY())
```

组的宽度由组中任何成员的最右端确定。图形的最右端是 shape.getX() + shape.getWidth()。以下方法计算这些端点的最大值。

```python
def getWidth(self) :
    width = 0
    for shape in self._shapeList :
        width = max(width, shape.getX() + shape.getWidth())
    return width
```

组的高度（最底端）以同样的方式计算。

```python
def getHeight(self) :
    height = 0
    for shape in self._shapeList :
        height = max(height, shape.getY() + shape.getHeight())
    return height
```

将三个步骤合并的 add 方法的完整实现如下所示：

```python
# Adds a shape to the group.
# @param shape the shape to be added
#
def add(self, shape) :
    self._shapeList.append(shape)

# Keep the shape within top and left edges of the bounding box.
if shape.getX() < 0 :
    shape.moveBy(-shape.getX(), 0)
if shape.getY() < 0 :
    shape.moveBy(0, -shape.getY())
```

最后，整个组可以在画布上绘制。组中包含的图形是相对于其边界框左上角定义的。在绘制图形之前，必须将其移动到相对于组边界框左上角的位置。例如，如果矩形位于 (10, 5)，而组位于 (100, 25)，则矩形的左上角需绘制在 (110, 30) 位置。绘制图形后，必须将其移回其相对位置。

```python
# Draws all of the shapes on the canvas.
# @param canvas the graphical canvas on which to draw the shapes
def draw(self, canvas):
    for shape in self._shapeList:
        shape.moveBy(self.getX(), self.getY())
        shape.draw(canvas)
        shape.moveBy(-self.getX(), -self.getY())
```

为了说明 Group 子类的用法，我们重新设计了在 How To 2.2 中开发的 italianflag.py 程序。

### ch10/italianflag.py

```python
##
# This program draws two Italian flags using the geometric shape classes.
#
from graphics import GraphicsWindow
from shapes import Rectangle, Line, Group

# Define constants for the flag size.
FLAG_WIDTH = 150
FLAG_HEIGHT = FLAG_WIDTH * 2 // 3
PART_WIDTH = FLAG_WIDTH // 3

# Create the graphics window.
win = GraphicsWindow(300, 300)
canvas = win.canvas()

# Build the flag as a group shape.
flag = Group()
part = Rectangle(0, 0, PART_WIDTH, FLAG_HEIGHT)
part.setColor("green")
flag.add(part)

part = Rectangle(PART_WIDTH * 2, 0, PART_WIDTH, FLAG_HEIGHT)
part.setColor("red")
flag.add(part)

flag.addLine(PART_WIDTH, 0, PART_WIDTH * 2, 0)
flag.addLine(PART_WIDTH, FLAG_HEIGHT, PART_WIDTH * 2, FLAG_HEIGHT)

# Draw the first flag in the upper-left corner of the canvas.
flag.moveBy(10, 10)
flag.draw(canvas)

# Draw the second flag in the bottom-right corner of the canvas.
flag.moveBy(130, 180)
flag.draw(canvas)

win.wait()
```

![](img/750b92790cdabe8df976962ba8bc905d_569_0.png)

- 26. 假设 `oval` 类已使用构造函数 `__init__(self, x, y, width, height)` 进行设计，实现 `Circle` 类。
- 27. 如果我们想定义包装类 `Hexagon`，它应该从哪个超类派生？
- 28. 假设 Polygon 类有一个实例变量 `__vertexlist`，如工作示例 6.3 所示，如何实现 draw 方法？
- 29. 编写一个函数，接受一个图形和一个画布引用，绘制该图形，然后构建并以灰色绘制该图形的边界框。
- 30. 构建复杂图形时，可以使用 Group 作为超类定义新子类。定义 ItalianFlag 子类，使其成为一个组，用于从 italianflag.py 程序构建意大利国旗。

立即练习 现在你可以尝试本章末尾的练习：R10.9、P10.11。

## 章节摘要

### 解释继承、超类和子类的概念。

- 子类从超类继承数据和行为。
- 你始终可以使用子类对象来代替超类对象。

![](img/750b92790cdabe8df976962ba8bc905d_570_0.png)

### 在 Python 中实现子类。

- 子类继承其未重写的所有方法。
- 子类可以通过提供新实现来重写超类方法。
- 类头中括号内的类名表明该类继承自超类。

![](img/750b92790cdabe8df976962ba8bc905d_570_1.png)

### 了解如何以及何时调用超类构造函数。

- 超类负责定义其自身的实例变量。
- 子类构造函数必须显式调用超类构造函数。
- 使用 super 函数调用超类构造函数。

### 实现重写超类方法的方法。

- 重写方法可以扩展或替换超类方法的功能。
- 使用 super 函数调用超类方法。

### 使用多态处理相关类型的对象。

![](img/750b92790cdabe8df976962ba8bc905d_570_2.png)

- 当需要超类引用时，可以使用子类引用。
- 多态（“具有多种形态”）允许我们操作共享一组任务的对象，即使这些任务以不同的方式执行。
- 抽象方法是未指定实现的方法。

