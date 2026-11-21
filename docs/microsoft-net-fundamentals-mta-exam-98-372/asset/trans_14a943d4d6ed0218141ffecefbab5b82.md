

从派生类调用被重写的方法。这就是为什么矩形和三角形对象都会调用 Draw 方法的派生类版本。

## 使用 override 和 new 关键字

override 关键字在派生类中替换基类成员。new 关键字在派生类中创建同名新成员并隐藏基类实现。

当基类定义虚拟成员时，派生类有两种处理选项。派生类可以使用 override 关键字或 new 关键字。override 关键字优先于成员的基类定义。派生类对象将调用被重写的成员，而不是基类成员。

如果使用 new 关键字，将创建成员的新定义并隐藏基类成员。但是，如果将派生类转换为基类的实例，仍然可以调用类的隐藏成员。

## 使用 NEW 或 OVERRIDE 方法

准备就绪。执行以下步骤以使用基类中的 new 和 override 方法。

- 1. 将上一练习中的 Triangle 方法修改为以下内容：

```csharp
class Triangle : Polygon
{
    public new void Draw()
    {
        Console.WriteLine("Drawing: Triangle");
    }
}
```

- 2. 将上一练习中 Main 方法的代码修改为以下内容：

```csharp
Triangle t = new Triangle();
t.Draw();

Polygon p = t;
p.Draw();
```

- 3. 选择“调试” > “启动但不调试”。控制台窗口将显示以下输出：

Drawing: Triangle
Drawing: Polygon

- 4. 保存您的项目。

暂停。保持项目打开以供下一练习使用。

当直接在派生类对象上调用 Draw 方法时，将使用该方法的新版本。但是，如果在将派生类转换为基类时执行该方法，将执行隐藏的基类 Draw 方法版本。

> 注意
> 如果派生类中的方法前没有 new 或 override 关键字，编译器将发出警告，并且该方法的行为将好像存在 new 关键字一样。

> 注意
> System.Object 类提供 ToString 方法。按照惯例，应使用此方法返回类的人类可读表示。创建类型时，最好重写此方法以返回关于对象的可读信息。

### 核心要点
接口用于建立契约，通过该契约对象可以相互交互而无需了解实现细节。

### 认证准备
接口定义包含什么内容？
2.2

接口是使用 `interface` 关键字定义的。`interface` 定义由方法、属性、委托、事件或索引器的一组签名组成（委托和事件在第 3 课中讨论）。接口定义不能包含任何数据字段或任何实现细节（例如方法体）。

System 命名空间中已定义的常见接口是 `IComparable` 命名空间。这是一个定义如下的简单接口：

```csharp
interface IComparable
{
    int CompareTo(object obj);
}
```

> 注意
> 按照惯例，.NET Framework 中定义的所有接口都以大写 I 开头。虽然您可以随意命名接口，但最好遵循框架惯例。

## 使用 IComparable 接口

`IComparable` 接口具有一个方法（`CompareTo`），它接受一个对象并返回一个 `int`。此方法的返回值指示将给定参数与当前对象进行比较的结果。

根据 `CompareTo` 方法的文档：

- 如果实例等于参数，CompareTo 返回 0。
- 如果参数值小于实例或参数为 null，则返回正值。
- 如果参数值大于实例，则返回负值。
- 如果参数不是兼容类型，则引发 `ArgumentException`。

`IComparable` 如何决定如何比较两个 `Rectangle` 对象或两个 `Employee` 对象？它不决定。有兴趣进行此类比较的类必须通过为 `CompareTo` 方法提供方法体来实现 `IComparable` 接口。每个实现 `IComparable` 的类都可以在 `CompareTo` 方法中提供其自定义比较逻辑。事实上，.NET Framework 类库通常在需要比较操作的常见任务（例如排序）中使用 `IComparable`。

## 使用 ICOMPARABLE 接口

准备就绪。使用上一练习中保存的项目，然后执行以下步骤。

- 1. 将 `Rectangle` 类修改为以下内容：

```csharp
class Rectangle : Polygon, IComparable
{
    public double Length { get; set; }
    public double Width { get; set; }

    public override void Draw()
    {
        Console.WriteLine("Drawing: Rectangle");
    }
    public double GetArea()
    {
        return Length * Width;
    }
    public int CompareTo(object obj)
    {
        if (obj == null)
            return 1;
        if (!(obj is Rectangle))
            throw new ArgumentException();
        Rectangle target = (Rectangle)obj;
        double diff = this.GetArea() - target.GetArea();
        if (diff == 0)
            return 0;
        else if (diff > 0)
            return 1;
        else return -1;
    }
}
```

- 2. 将 Main 方法修改为以下内容：

```csharp
static void Main(string[] args)
{
    Rectangle rect1 = new Rectangle
    { Length = 10, Width = 20 };
    Rectangle rect2 = new Rectangle
    { Length = 100, Width = 200 };
    Console.WriteLine(rect1.CompareTo(rect2));
}
```

- 3. 选择“调试” > “启动但不调试”。控制台窗口将显示值（-1，因为 rect1 的面积小于 rect2 的面积）。

- 4. 保存您的项目。

暂停。保持项目打开以供下一练习使用。

Rectangle 类既继承自 Polygon 类，又实现 IComparable 接口。实现接口的类必须实现接口中声明的所有方法。

接口与抽象类相似，但存在显著差异。抽象类提供不完整的实现，而接口根本不提供任何实现。

类还可以实现多个接口，但仅限于从单个基类继承。那么，如何决定使用抽象类还是接口？一种决定方法是检查两个概念之间是否存在“是一种”关系。例如，如果 SalariedEmployee 和 Employee 之间存在继承关系，则可以使用抽象类来标准化派生类中的常见功能。相比之下，Employee 和 IComparable 之间不存在“是一种”关系。因此，比较功能最好实现为接口。

## 了解命名空间

在商业环境中编写代码时，您很快就会注意到自己正在处理大量类。其中一些类可能由您编写，但许多是由他人编写的（例如在其他团队工作的开发人员、供应商，以及 Microsoft 包含许多作为 .NET Framework 本身一部分的类）。命名空间提供了一种分层方式来组织代码并创建唯一的类名。在本节中，您将学习如何创建自己的命名空间层次结构，还将了解命名空间如何用于组织 .NET Framework 类库中的代码。

### 认证准备
.NET Framework 如何逻辑地组织类？2.1

### 认证准备
命名空间在应用程序中如何使用？2.3

**命名空间**是一种语言元素，允许您组织代码并创建全局唯一的类名。假设您创建一个名为 `Widget` 的类。很有可能其他公司也会发布包含名为 `Widget` 的类的代码。那么如何消除名称中的歧义呢？解决方案是在命名空间内组织代码。一种常见的惯例是在命名空间中使用公司名称。例如，您可以说：

```csharp
namespace CompanyA
{
    public class Widget { ... }
}
```

和

```csharp
namespace CompanyB
{
    public class Widget { ... }
}
```

命名空间 `CompanyA` 中的类可以通过其完全限定类名 `CompanyA.Widget` 唯一引用，而另一个 `Widget` 可以唯一标识为 `CompanyB.Widget`。

可以在两个或多个声明中定义命名空间。在以下示例中，类 `WidgetA` 和 `WidgetB` 都属于 `CompanyA` 命名空间：

```csharp
namespace CompanyA
{
    public class WidgetA { ... }
}
```

```csharp
namespace CompanyA
{
    public class WidgetB { ... }
}
```

此外，命名空间声明可以分布在多个代码文件和项目中。`CompanyA` 命名空间的某些类作为一个项目的一部分编译，而 `CompanyA` 命名空间的其他类作为另一个项目的一部分编译，这并不重要。在编译时，语言编译器可以跨多个程序集查找，以创建命名空间层次结构的统一视图。

不允许在命名空间（命名空间尚未解释）声明上使用访问修饰符，但命名空间隐含公共访问。顶级类（直接在命名空间下声明的类）只能是 `public` 或 `internal`。

