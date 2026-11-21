

静态成员不能通过实例对象引用。相反，静态成员是通过类名引用的（例如，前面练习中的 Rectangle.ShapeName）。无法将 this 关键字引用与静态方法或属性一起使用，因为 this 只能用于访问实例对象。

## 理解封装

封装是一种信息隐藏机制，可使代码易于维护和理解。

认证就绪 你能描述封装在 .NET Framework 中的工作原理吗？2.2

封装是一种限制对类或类成员访问的机制，用于隐藏可能更改的设计决策。例如，如果一个类提供一个名为 CalculateSalary 的方法供其他类使用，则该方法应设为 public。但是，CalculateSalary 方法中的变量通常应设为 private，因为你不希望任何外部代码直接更改这些变量，从而影响 CalculateSalary 方法的功能。封装为类设计者提供了灵活性，可在需要时更改代码，而无需更改所有使用该代码的代码。此外，当你隐藏信息时，也会隐藏与之相关的复杂性。因此，借助封装，你可以编写更易于理解和维护的代码。

在前面的练习中，你看到封装在以下情况下发挥作用：

- 你将数据成员声明为 private，并通过构造函数强制执行数据字段初始化。由于数据成员对类的用户隐藏，Rectangle 类的开发者可以更改数据字段的名称，而无需对调用代码进行任何更改。
- 你使用属性来封装数据字段及其伴随逻辑，而不是直接公开数据字段。数据的检索和存储方式的复杂性对调用代码隐藏。

## 理解访问修饰符

访问修饰符控制类型或类型成员可以在哪里使用。

访问修饰符（例如 private 和 public）允许你控制类成员或类本身所需的访问级别。每个类型和类型成员都有一个访问级别，用于指定整个类或成员可以在代码中的哪些位置使用。访问级别可以使用表 1-1 中指定的访问修饰符之一进行设置。

注意 应该为类型成员使用最具限制性的、合理的访问级别。

## 表 1-1 访问修饰符

| 访问修饰符 | 说明 |
|---|---|
| public | 访问不受限制。 |
| private | 访问限于包含类。 |
| protected | 访问限于包含类以及直接或间接从包含类派生的任何类。你将在本课稍后的“理解继承”部分了解有关派生类的更多信息。 |
| internal | 访问限于同一程序集中的代码。 |
| protected internal | 此访问修饰符是 protected 或 internal 的组合。也就是说，访问限于同一程序集中的任何代码以及另一个程序集中的派生类。 |

编译 C# 代码时，包含在 dll 或 exe 文件中的输出可执行代码也称为程序集。程序集是可独立进行版本控制和安装的可执行代码单元。

如果未指定访问修饰符，则 internal 访问修饰符是类的默认值。前面练习中定义的 Rectangle 类默认具有 internal 访问权限。嵌套类的可访问性不能低于包含类的可访问性。

## 理解继承

继承是一种面向对象编程技术，允许你创建重用和扩展现有类功能的新类。

认证就绪 继承能让你做什么？2.2

继承使你能够创建重用、扩展和修改现有类中定义的功能的新类。继承功能的类称为派生类，被继承功能的类称为基类。

注意 与类不同，struct 不支持继承。有关 struct 的更多信息，请参阅第 2 课。

## 创建派生类

派生类继承基类的所有功能，还可以定义使其与基类不同的其他功能。

假设我们想要创建一组描述多边形（例如矩形或三角形）的类。这些类将具有一些共同属性，例如宽度和长度。在这种情况下，你可以创建一个带有 Width 和 Length 属性的基类 Polygon，派生类 Rectangle 和 Triangle 将继承这些属性，同时提供其自身的功能。以下练习将更详细地解释这一点。

## 创建派生类

准备就绪。使用前面练习中保存的项目，并执行以下步骤：

- 1. 按如下方式添加新的 Polygon 类：

```csharp
class Polygon
{
    public double Length { get; protected set; }
    public double Width { get; protected set; }
}
```

- 2. 按如下方式修改 Rectangle 类：

```csharp
class Rectangle : Polygon
{
    public Rectangle(double length, double width)
    {
        Length = length;
        Width = width;
    }
    public double GetArea()
    {
        return Width * Length;
    }
}
```

- 3. 按如下方式修改 Main 方法的代码：

```csharp
static void Main(string[] args)
{
    Rectangle rect = new Rectangle(10, 20);
    Console.WriteLine(
    "Width={0}, Length={1}, Area = {2}",
    rect.Width, rect.Length, rect.GetArea());
}
```

- 4. 选择“调试” > “启动但不调试”。控制台窗口将显示矩形的宽度、长度和面积。

- 5. 保存你的项目。

暂停。保持项目打开，以便在下一个练习中使用。

要定义派生类，请在派生类名称后加上冒号，然后跟上基类名称。在这里，Polygon 类是 Rectangle 类的基类。

Polygon 类中的 Length 和 Width 属性为 set 访问器声明了 protected 访问修饰符。这意味着对 set 访问器的访问仅在 Polygon 类及其派生类内部可用。你仍然可以在 Main 方法中获取 Length 和 Width 属性的值，但如果尝试为这些属性赋值，则会出错。

Rectangle 类从 Polygon 类继承所有非私有数据和行为。此外，Rectangle 类定义了基类中不具备的其他功能（GetArea 方法）。

## 创建抽象类和密封类

> *抽象类* 为可由多个派生类共享的基类提供通用定义。*密封类* 为类提供完整定义，但不能用作基类。

在前面的练习中，你在 Rectangle 类上定义了 GetArea 方法。假设你想要创建另一个类 Triangle，它是 Polygon 类型。现在，你需要在 Triangle 类中添加一个 GetArea 方法来计算三角形的面积。

通常，基类充当共享功能的存储库。在 Polygon 的情况下，多边形本身在不知道形状类型的情况下无法计算面积。但是，一般而言，我们可以期望所有 Polygon 类型的类都具有计算其面积的能力。此类期望可以借助 abstract 和 override 关键字转移到基类中。

## 创建抽象类

准备就绪。使用前面练习中保存的项目，然后执行以下步骤。

- 1. 按如下方式修改 Polygon 类：

```csharp
abstract class Polygon
{
    public double Length { get; protected set; }
    public double Width { get; protected set; }

    abstract public double GetArea();
}
```

- 2. 按如下方式修改 Rectangle 类：

```csharp
class Rectangle : Polygon
{
    public Rectangle(double length, double width)
    {
        Length = length;
        Width = width;
    }

    public override double GetArea()
    {
        return Width * Length;
    }
}
```

- 3. 无需修改 Main 方法。选择“调试” > “启动但不调试”。控制台窗口将显示矩形的宽度、长度和面积。

- 4. 保存你的项目。

暂停。保持项目打开，以便在下一个练习中使用。

> 注意
> 不能创建抽象类的实例。

此版本的 Polygon 类定义了一个名为 GetArea 的方法。将此方法包含在基类中的主要原因是，现在基类可以为派生类提供通用功能模板。但是，如前面所讨论的，Polygon 基类不具备足够的知识来计算形状的面积。可以通过将方法标记为 abstract 来处理此情况。抽象方法仅提供定义，不提供任何实现（方法体）。如果类中的任何成员是 abstract，则类本身需要标记为 abstract。抽象类不能被实例化。

派生类可以为抽象类提供实现以创建具体类（非抽象类）。派生类通过在派生类中重写抽象方法来提供抽象方法的实现。例如，在第 2 步中，Rectangle 类重写了基类的抽象 GetArea 方法并提供完整实现。因此，Rectangle 类不再是抽象类；它可以直接实例化。

相比之下，当实现完成且不希望类被继承时，会定义密封类。可以使用 sealed 关键字创建密封类：

```csharp
sealed class Square : Rectangle
{
    // class members here
}
```

