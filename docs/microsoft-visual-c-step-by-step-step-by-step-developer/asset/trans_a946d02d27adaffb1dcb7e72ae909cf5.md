

- 19. 向 Circle 类添加以下 SetColor 方法：

```
void ICircle.SetColor(Color color)
{
    if (this.circle is not null)
    {
        SolidColorBrush brush = new SolidColorBrush(color);
        this.circle.Fill = brush;
    }
}
```

此方法是 ICircle 接口的一部分。此方法与 Square 类中的方法类似。

您已完成 Square 和 Circle 类。现在可以使用窗体对其进行测试。

## 测试 Square 和 Circle 类

- 1. 在设计视图窗口中显示 DrawingPad.xaml 文件。

- 2. 在窗体上，选择大型阴影区域。

窗体的阴影区域是 Canvas 对象。选择此区域是为了将焦点设置到该对象。

- 3. 在“属性”窗口中，选择“事件处理程序”按钮。（此按钮带有一个形似闪电的图标。）

- 4. 在事件列表中，找到 Tapped 事件，然后双击 Tapped 框。

Visual Studio 为 DrawingPad 类创建一个名为 drawingCanvas_Tapped 的方法，并在“代码和文本编辑器”窗口中显示它。这是一个事件处理程序，当用户用手指轻触画布或在画布上单击鼠标左键时运行。您可以在第 20 章“解耦应用程序逻辑和处理事件”中了解有关事件处理程序的更多信息。

- 5. 在 DrawingPad.xaml.cs 文件顶部，将以下 using 指令添加到列表中：

```
using Windows.UI;
```

Windows.UI 命名空间包含 Colors 类的定义，在绘制图形并设置其颜色时会用到它。

- 6. 将以下粗体显示的代码添加到 drawingCanvas_Tapped 方法中：

```
private void drawingCanvas_Tapped(object sender, TappedRoutedEventArgs e)
{
    Point mouseLocation = e.GetPosition(this.drawingCanvas);
    Square mySquare = new Square(100);
    if (mySquare is IDraw)
    {
        IDraw drawSquare = mySquare;
        drawSquare.SetLocation((int)mouseLocation.X, (int)mouseLocation.Y);
        drawSquare.Draw(drawingCanvas);
    }
}
```

此方法中的 TappedRoutedEventArgs 参数提供了关于鼠标位置的有用信息。特别是，GetPosition 方法返回一个 Point 结构，该结构包含鼠标的 x 和 y 坐标。您添加的代码会创建一个新的 Square 对象。然后它会检查该对象是否实现了 IDraw 接口。（这是一种良好做法，有助于确保如果您尝试通过对象未实现的接口来引用该对象，代码不会在运行时失败。）接下来，它使用此接口创建对该对象的引用。请记住，当您显式实现接口时，接口定义的方法只有通过创建对该接口的引用才可用。（SetLocation 和 Draw 方法对 Square 类是私有的，仅可通过 IDraw 接口使用。）然后，代码将 Square 图形的位置设置为用户手指或鼠标的位置。请注意，Point 结构中的 x 和 y 坐标实际上是 double 值，因此此代码将它们转换为 int。最后，代码调用 Draw 方法来显示 Square 对象。

- 7. 在 drawingCanvas_Tapped 方法末尾，添加以下粗体显示的代码：

```
private void drawingCanvas_Tapped(object sender, TappedRoutedEventArgs e)
{
    ...
    if (mySquare is IColor)
    {
        IColor colorSquare = mySquare;
        colorSquare.SetColor(Colors.BlueViolet);
    }
}
```

此代码测试 Square 类以验证其是否实现了 IColor 接口。如果是，代码会通过此接口创建对 Square 类的引用，并调用 SetColor 方法将 Square 对象的颜色设置为 Colors.BlueViolet。

> Important 您必须先调用 Draw，再调用 SetColor，因为 SetColor 方法仅在 Square 已呈现时才会设置其颜色。如果在 Draw 之前调用 SetColor，颜色将不会被设置，Square 对象也不会显示。

- 8. 返回设计视图窗口中的 DrawingPad.xaml 文件，然后选择 Canvas 对象。

- 9. 在事件列表中，找到 RightTapped 事件，然后双击 RightTapped 框。当用户使用手指在画布上轻触、按住然后释放，或在画布上右键单击时，会发生此事件。

- 10. 将以下粗体显示的代码添加到 drawingCanvas_RightTapped 方法中：

```
private void drawingCanvas_RightTapped(object sender, RightTappedRoutedEventArgs e)
{
    Point mouseLocation = e.GetPosition(this.drawingCanvas);
    Circle myCircle = new Circle(100);
    if (myCircle is IDraw)
    {
        IDraw drawCircle = myCircle;
        drawCircle.SetLocation((int)mouseLocation.X, (int)mouseLocation.Y);
        drawCircle.Draw(drawingCanvas);
    }

    if (myCircle is IColor)
    {
        IColor colorCircle = myCircle;
        colorCircle.SetColor(Colors.HotPink);
    }
}
```

此代码中的逻辑与 drawingCanvas_Tapped 方法中的逻辑类似，区别在于此代码绘制并填充的是圆形而非正方形。

- 11. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。

- 12. 当“绘图垫”窗口打开时，在窗口中显示的画布上任意位置轻触或单击。应会出现一个紫色正方形。

- 13. 在画布上任意位置轻触、按住并释放，或右键单击。应会出现一个粉色圆形。您可以单击鼠标左键和右键任意次；每次单击都会在鼠标位置绘制一个正方形或圆形。

![](img/9e8943a8ec32fe260d556824a524bdf0_356_0.png)

- 14. 返回 Visual Studio 并停止调试。

## 抽象类

您可以在许多不同的类中实现前一组练习中讨论过的 ILandBound 和 IGrazable 接口，具体取决于您希望在 C# 应用程序中建模多少种不同类型的哺乳动物。在这种情况下，派生类的部分共享常见实现是典型的。例如，以下两个类中的重复非常明显：

```
class Horse : Mammal, ILandBound, IGrazable
{
    ...
    void IGrazable.ChewGrass()
    {
        Console.WriteLine("Chewing grass ");
        // code for chewing grass
    }
}
```

```
class Sheep : Mammal, ILandBound, IGrazable
{
    ...
    void IGrazable.ChewGrass()
    {
        Console.WriteLine("Chewing grass ");
        // same code as horse for chewing grass
    }
}
```

代码中的重复是一个警示信号。如果可能，您应该重构代码以避免重复并降低相关的维护成本。实现此重构的一种方法是将常见实现放入专门为此目的创建的新类中。实际上，您可以将新类插入到类层次结构中，如以下代码示例所示：

```
class GrazingMammal : Mammal, IGrazable
{
    ...
    void IGrazable.ChewGrass()
    {
        // common code for chewing grass
        Console.WriteLine("Chewing grass ");
    }
}
```

```
class Horse : GrazingMammal, ILandBound
{
    ...
}
```

```
class Sheep : GrazingMammal, ILandBound
{
    ...
}
```

这是一个好解决方案，但仍有一点不太对劲：您实际上可以创建 GrazingMammal 类的实例（Mammal 类也是如此）。这说不通。GrazingMammal 类的存在是为了提供常见的默认实现。它的唯一目的是作为可继承的类。GrazingMammal 类是常见功能的抽象，而非独立的实体。

要声明不允许创建类的实例，可以使用 abstract 关键字将类声明为抽象类，如以下示例所示：

```
abstract class GrazingMammal : Mammal, IGrazable
{
    ...
}
```

如果您现在尝试实例化 GrazingMammal 对象，代码将无法编译：

```
GrazingMammal myGrazingMammal = new GrazingMammal(...); // illegal
```

## 抽象方法

抽象类可以包含抽象方法。抽象方法在原则上与虚拟方法（在第 12 章中介绍）类似，但它不包含方法体。派生类必须重写此方法。抽象方法不能是私有的。以下示例将 GrazingMammal 类中的 DigestGrass 方法定义为抽象方法；食草哺乳动物可能使用相同的代码来咀嚼草，但必须为 DigestGrass 方法提供自己的实现。如果在抽象类中提供默认实现说不通，但您希望确保继承类为该方法提供自己的实现，那么抽象方法很有用。

```
abstract class GrazingMammal : Mammal, IGrazable
{
    public abstract void DigestGrass();
    ...
}
```

> Note 乍一看，抽象类和带有默认方法实现的接口可能看起来相似，但它们本质上完全不同。抽象类可以包含字段、构造函数、析构函数、私有方法以及您通常在任何类中会找到的其他成员。接口只是对类应该是什么样子的规范。

## 密封类

使用继承并不总是容易，需要预先考虑。如果您创建接口或抽象类，就是在明确编写将来会被继承的内容。问题是，预测未来是一件困难的事。通过实践和经验，您可以培养出构建灵活、易于使用的接口、抽象类和类层次结构的技能，但这需要付出努力，并且需要对您正在建模的问题有深入的理解。换句话说，除非你

