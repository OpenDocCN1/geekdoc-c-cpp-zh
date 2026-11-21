

## 了解属性限制

属性在外观、行为和感觉上都像字段，当你使用它们读取或写入数据时也是如此。但是，它们不是真正的字段，且适用某些限制：

- 只有在结构体或类初始化之后，才能通过其属性赋值。以下代码示例是非法的，因为 `location` 变量未初始化（未使用 `new`）：

```
ScreenPosition location;
location.X = 40; // compile-time error: location variable not initialized
```

> 注意
> 这可能看起来微不足道，但如果 X 是字段而非属性，则代码是合法的。出于此原因，你应从一开始就使用属性而非字段来定义结构体和类，而非日后再将字段迁移到属性。在将字段更改为属性后，使用你的类和结构体的代码可能不再工作。你将在本章后面的“生成自动属性”部分再次讨论此主题。

- 不能将属性用作方法的 ref 或 out 参数（尽管可以将可写字段用作 ref 或 out 参数）。这很合理，因为属性并不真正指向内存位置；相反，它指向访问器方法，如以下示例所示：

```
MyMethod(ref location.X); // compile-time error
```

- 属性最多只能包含一个 get 访问器和一个 set 访问器。属性不能包含其他方法、字段或属性。

- get 和 set 访问器不能接受任何参数。正在赋值的数据会自动通过 `value` 变量传递给 set 访问器。

- 不能使用 `const` 声明属性，如下所示：

```
const int X
{
    get => ...
    set => ...
} // compile-time error
```

## 适当使用属性

属性是一项强大的功能。使用得当，它们可以帮助使代码更易于理解和维护。但是，它们不能替代仔细的面向对象设计，后者应关注对象的行为而非对象的属性。

仅通过常规方法或属性访问私有字段，本身并不能使你的代码设计良好。例如，银行账户持有余额，指示账户中可用的资金。因此，你可能会想在 BankAccount 类上创建一个 Balance 属性，如下所示：

```
class BankAccount
{
    private decimal _balance;
    ...
    public decimal Balance
    {
        get => this._balance;
        set => this._balance = value;
    }
}
```

这是一种糟糕的设计，因为它无法表示有人从账户取款或存款时所需的功能。（如果你知道有哪家银行允许你在不实际向账户存入资金的情况下直接增加账户余额，请告诉我！）

编程时，尝试在解决方案中表达你正在解决的问题，不要在大量低级语法中迷失。如以下示例所示，为 BankAccount 类提供 Deposit 和 withdraw 方法，而不是属性设置器：

```
class BankAccount
{
    private decimal _balance;
    ...
    public decimal Balance { get => this._balance; }
    public void Deposit(decimal amount) { ... }
    public bool Withdraw(decimal amount) { ... }
}
```

## 声明接口属性

你在第 13 章“创建接口和定义抽象类”中接触过接口。你可以使用接口定义属性以及方法。为此，你指定 get 或 set 关键字或两者皆指定，但将 get 或 set 访问器的主体替换为分号，如下所示：

```
interface IScreenPosition
{
    int X { get; set; }
    int Y { get; set; }
}
```

任何实现此接口的类或结构体都必须使用 get 和 set 访问器方法（或表达式体成员）实现 X 和 Y 属性。

```
struct ScreenPosition : IScreenPosition
{
    ...
    public int X
    {
        get { ... } // or get => ...
        set { ... } // or set => ...
    }
    public int Y
    {
        get { ... }
        set { ... }
    }
    ...
}
```

如果在类中实现接口属性，可以将属性实现声明为 virtual，这使派生类能够重写这些实现。

```
class ScreenPosition : IScreenPosition
{
    ...
    public virtual int X
    {
        get { ... }
        set { ... }
    }
    public virtual int Y
    {
        get { ... }
        set { ... }
    }
    ...
}
```

> **注意** 此示例显示一个类。请记住，在创建结构体时 virtual 关键字无效，因为结构体不支持继承。

你还可以选择使用第 13 章中介绍的显式接口实现语法来实现属性。属性的显式实现是非公共和非 virtual 的（且不能被重写）。

```
```csharp
struct ScreenPosition : IScreenPosition
{
    ...
    int IScreenPosition.X
    {
        get { ... }
        set { ... }
    }

    int IScreenPosition.Y
    {
        get { ... }
        set { ... }
    }

    ...
}
```
```

## 用属性替换方法

第 13 章教你如何创建一个绘图应用程序，用户可以在窗口的画布上放置圆形和正方形。在该章的练习中，你将 Circle 和 Square 类的共同功能提取到一个名为 DrawingShape 的抽象类中。DrawingShape 类提供 SetLocation 和 SetColor 方法，应用程序使用这些方法来指定屏幕上图形的位置和颜色。在以下练习中，你将修改 DrawingShape 类，以将图形的位置和颜色公开为属性。

### 使用属性

- 1. 如果 Visual Studio 2022 未运行，请启动它。

- 2. 打开 Drawing 解决方案，它位于你的“文档”文件夹中的 \Microsoft Press\VCSBS\Chapter 15\ Drawing Using Properties 文件夹中。

- 3. 在代码和文本编辑器窗口中显示 DrawingShape.cs 文件。

此文件包含第 13 章中的 DrawingShape 类，只不过，按照本章前面描述的建议，size 字段已重命名为 _size，x 和 y 字段已重命名为 _x 和 _y。

```
```csharp
abstract class DrawingShape
{
    protected int _size;
    protected int _x = 0, _y = 0;
    ...
}
```
```

- 4. 在代码和文本编辑器窗口中打开 Drawing 项目的 IDraw.cs 文件。

此接口指定 SetLocation 方法，如下所示：

```
interface IDraw
{
    void SetLocation(int xCoord, int yCoord);
    ...
}
```

此方法的目的是将传入的值设置为 DrawingShape 对象的 _x 和 _y 字段。此方法可以替换为一对属性。

- 5. 删除此方法，并用名为 X 和 Y 的一对属性定义替换它，如下所示：

```
interface IDraw
{
    int X { get; set; }
    int Y { get; set; }
    ...
}
```

- 6. 在 DrawingShape 类中，删除 SetLocation 方法，并用以下 X 和 Y 属性的实现替换它：

```
public int X
{
    get => this._x;
    set => this._x = value;
}

public int Y
{
    get => this._y;
    set => this._y = value;
}
```

- 7. 在代码和文本编辑器窗口中显示 DrawingPad.xaml.cs 文件并找到 drawingCanvas_Tapped 方法。

当用户点按屏幕或单击鼠标左键时，此方法将运行。它会在用户点按或单击的位置在屏幕上绘制一个正方形。

- 8. 找到调用 SetLocation 方法以设置屏幕上正方形位置的语句。它位于 if 语句块中，如以下所示：

```
if (mySquare is IDraw)
{
    IDraw drawSquare = mySquare;
    drawSquare.SetLocation((int)mouseLocation.X, (int)mouseLocation.Y);
    drawSquare.Draw(drawingCanvas);
}
```

