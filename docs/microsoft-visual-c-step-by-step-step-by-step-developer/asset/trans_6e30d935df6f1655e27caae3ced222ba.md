

- 4. 在“添加新项目 – 绘图”对话框的左侧窗格中，选择 Visual C#，然后选择“代码”。在中间窗格中，选择“接口”模板。在“名称”框中，键入 IDraw.cs，然后选择“添加”。

Visual Studio 将创建 IDraw.cs 文件并将其添加到你的项目中。IDraw.cs 文件将出现在“代码和文本编辑器”窗口中，并应如下所示：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Drawing
{
    interface IDraw
    {
    }
}
```

- 5. 在 IDraw.cs 文件中，将以下 using 指令添加到文件顶部的列表中：

```
using Windows.UI.Xaml.Controls;
```

你将在此接口中引用 Canvas 类。Canvas 类位于适用于通用 Windows 平台 (UWP) 应用的 Windows.UI.Xaml.Controls 命名空间中。

- 6. 将此处以粗体显示的方法添加到 IDraw 接口：

```
interface IDraw
{
    void SetLocation(int xCoord, int yCoord);
    void Draw(Canvas canvas);
}
```

- 7. 在“项目”菜单上，再次选择“添加新项目”。

- 8. 在“添加新项目 – 绘图”对话框中，在中间窗格中选择“接口”模板。在“名称”框中，键入 IColor.cs，然后选择“添加”。

Visual Studio 将创建 IColor.cs 文件并将其添加到你的项目中。IColor.cs 文件将出现在“代码和文本编辑器”窗口中。

- 9. 在 IColor.cs 文件中，在文件顶部，将以下 using 指令添加到列表中：

```
using Windows.UI;
```

你将在此接口中引用 Color 类，该类位于适用于 UWP 应用的 Windows.UI 命名空间中。

- 10. 将此处以粗体显示的方法添加到 IColor 接口定义中：

```
interface IColor
{
    void SetColor(Color color);
}
```

## 创建 Square 和 Circle 类并实现接口

你现在已定义 IDraw 和 IColor 接口。下一步是创建实现它们的一些类。在以下练习中，你将创建两个名为 Square 和 Circle 的新形状类。这些类将实现这两个接口。

- 1. 在“项目”菜单上，选择“添加类”。

- 2. 在“添加新项目 – 绘图”对话框中，在中间窗格中，验证是否已选择“类”模板。在“名称”框中，键入 Square.cs，然后选择“添加”。

Visual Studio 将创建 Square.cs 文件并在“代码和文本编辑器”窗口中显示它。

- 3. 在 Square.cs 文件顶部，将以下 using 指令添加到列表中：

```
using Windows.UI;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Shapes;
using Windows.UI.Xaml.Controls;
```

- 4. 修改 Square 类的定义，使其实现 IDraw 和 IColor 接口，如此处以粗体显示：

```
class Square : IDraw, IColor
{
}
```

- 5. 将此处以粗体显示的以下私有变量添加到 Square 类：

```
class Square : IDraw, IColor
{
    private int sideLength;
    private int locX = 0, locY = 0;
    private Rectangle rect = null;
}
```

这些变量将保存画布上 Square 对象的位置和大小。Rectangle 类位于适用于 UWP 应用的 Windows.UI.Xaml.Shapes 命名空间中。你将使用此类来绘制正方形。

- 6. 将此处以粗体显示的以下构造函数添加到 Square 类：

```
class Square : IDraw, IColor
{
    ...
    public Square(int sideLength)
    {
        this.sideLength = sideLength;
    }
}
```

此构造函数初始化 sideLength 字段并指定正方形每条边的长度。

- 7. 在 Square 类的定义中，将鼠标悬停在 IDraw 接口上。选择出现的灯泡上下文菜单，然后选择“显式实现所有成员”，如此处所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_351_0.png)

此功能会导致 Visual Studio 生成 IDraw 接口中方法的默认实现。如果你愿意，也可以手动将方法添加到 Square 类。以下示例显示 Visual Studio 生成的代码：

```
void IDraw.Draw(Canvas canvas)
{
    throw new NotImplementedException();
}

void IDraw.SetLocation(int xCoord, int yCoord)
{
    throw new NotImplementedException();
}
```

这些方法当前均会引发 NotImplementedException 异常。你需要使用自己的代码替换这些方法的主体。

- 8. 在 IDraw.SetLocation 方法中，将引发 NotImplementedException 异常的现有代码替换为此处以粗体显示的以下语句：

```
void IDraw.SetLocation(int xCoord, int yCoord)
{
    this.locX = xCoord;
    this.locY = yCoord;
}
```

此代码将通过参数传递的值存储在 Square 对象的 locX 和 locY 字段中。

- 9. 将 IDraw.Draw 方法中生成的异常代码替换为此处以粗体显示的语句：

```
void IDraw.Draw(Canvas canvas)
{
    this.rect = new Rectangle();
    this.rect.Height = this.sideLength;
    this.rect.Width = this.sideLength;
    Canvas.SetTop(this.rect, this.locY);
    Canvas.SetLeft(this.rect, this.locX);
    canvas.Children.Add(this.rect);
}
```

此方法通过在画布上绘制 Rectangle 形状来呈现 Square 对象。（正方形只是所有四条边长度相同的矩形。）Rectangle 的高度和宽度是通过使用 sideLength 字段的值来设置的。Rectangle 形状在画布上的位置是通过使用 Canvas 类的静态 SetTop 和 SetLeft 方法来设置的，然后将 Rectangle 形状添加到画布中。（这会导致其显示。）

- 10. 将 IColor 接口中的 SetColor 方法添加到 Square 类中，如此处所示：

```
void IColor.SetColor(Color color)
{
    if (this.rect is not null)
    {
        SolidColorBrush brush = new SolidColorBrush(color);
        this.rect.Fill = brush;
    }
}
```

此方法检查 Square 对象是否已实际显示。（如果尚未呈现，rect 字段将为 null。）该代码使用 SolidColorBrush 对象将指定颜色设置为 rect 字段的 Fill 属性。（SolidColorBrush 类的工作原理超出了本讨论的范围。）

- 11. 在“项目”菜单上，选择“添加类”。

- 12. 在“添加新项目 – 绘图”对话框中，在“名称”框中，键入 Circle.cs，然后选择“添加”。Visual Studio 将创建 Circle.cs 文件并在“代码和文本编辑器”窗口中显示它。

- 13. 在 Circle.cs 文件顶部，将以下 using 指令添加到列表中：

```
using Windows.UI;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Shapes;
using Windows.UI.Xaml.Controls;
```

- 14. 修改 Circle 类的定义，使其实现 IDraw 和 IColor 接口，如此处以粗体显示：

```
class Circle : IDraw, IColor
{
}
```

- 15. 将此处以粗体显示的以下私有变量添加到 Circle 类：

```
class Circle : IDraw, IColor
{
    private int diameter;
    private int locX = 0, locY = 0;
    private Ellipse circle = null;
}
```

这些变量将保存画布上 Circle 对象的位置和大小。Ellipse 类提供了你将用来绘制圆形的功能。

- 16. 将此处以粗体显示的构造函数添加到 Circle 类：

```
class Circle : IDraw, IColor
{
    ...
    public Circle(int diameter)
    {
        this.diameter = diameter;
    }
}
```

此构造函数初始化 diameter 字段。

- 17. 将 IDraw 接口中的以下 SetLocation 方法添加到 Circle 类：

```
void IDraw.SetLocation(int xCoord, int yCoord)
{
    this.locX = xCoord;
    this.locY = yCoord;
}
```

> 注意 此方法与 Square 类中的方法相同。你将在本章后面看到如何重构代码以避免这种重复。

- 18. 将此处所示的 Draw 方法添加到 Circle 类：

```
void IDraw.Draw(Canvas canvas)
{
    this.circle = new Ellipse();
    this.circle.Height = this.diameter;
    this.circle.Width = this.diameter;
    Canvas.SetTop(this.circle, this.locY);
    Canvas.SetLeft(this.circle, this.locX);
    canvas.Children.Add(this.circle);
}
```

此方法也是 IDraw 接口的一部分。它与 Square 类中的 Draw 方法类似，只是它通过在画布上绘制 Ellipse 形状来呈现 Circle 对象。（圆形是宽度和高度相同的椭圆。）与 SetLocation 方法一样，你将在本章后面看到如何重构此代码以减少任何重复。

