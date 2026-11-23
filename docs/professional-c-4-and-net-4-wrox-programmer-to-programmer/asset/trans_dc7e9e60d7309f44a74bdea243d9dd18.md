

```
{ // initialization code
} // rest of class definition
```

编写静态构造函数的一个原因是，如果你的类有一些静态字段或属性，需要在类首次使用之前从外部源进行初始化。

.NET 运行时不保证静态构造函数何时执行，因此你不应在其中放置任何依赖于特定时间执行（例如程序集加载时）的代码。同样，也无法预测不同类静态构造函数的执行顺序。不过，可以保证的是静态构造函数最多只运行一次，并且会在你的代码对类进行任何引用之前被调用。在 C# 中，静态构造函数通常在对类的任何成员进行首次调用之前立即执行。

请注意，静态构造函数没有任何访问修饰符。它永远不会被其他 C# 代码调用，而是始终由 .NET 运行时在加载类时调用，因此 public 或 private 等任何访问修饰符都没有意义。出于同样的原因，静态构造函数永远不能接受任何参数，且一个类只能有一个静态构造函数。显而易见，静态构造函数只能访问类的静态成员，不能访问实例成员。

请注意，可以在同一个类中定义静态构造函数和无参数实例构造函数。尽管参数列表相同，但不会产生冲突。这是因为静态构造函数在加载类时执行，而实例构造函数在创建实例时执行——因此不会混淆哪个构造函数会被执行。

请注意，如果有多个类包含静态构造函数，则首先执行的静态构造函数是未定义的。这意味着你不应在静态构造函数中放置任何依赖于其他静态构造函数是否已执行的代码。不过，如果任何静态字段已被赋予默认值，这些值将在调用静态构造函数之前分配。

下一个示例说明了静态构造函数的用法，其思路基于一个带有用户首选项（可能存储在某个配置文件中）的程序。为简单起见，我们假设只有一个用户首选项——一个名为 BackColor 的量，它可能表示应用程序中要使用的背景颜色。而且，因为我们不想深入探讨从外部源读取数据的代码细节，我们假设首选项是一个反映周末和工作日的背景颜色。程序所做的只是在控制台窗口中显示该首选项——但这足以让你看到静态构造函数的工作原理。

```
namespace Wrox.ProCSharp.StaticConstructorSample
{
    public class UserPreferences
    {
        public static readonly Color BackColor;

        static UserPreferences()
        {
            DateTime now = DateTime.Now;
            if ((now.DayOfWeek == DayOfWeek.Saturday)
                || (now.DayOfWeek == DayOfWeek.Sunday))
                BackColor = Color.Green;
            else
                BackColor = Color.Red;
        }

        private UserPreferences()
        {
        }
    }
}
```

此代码展示了如何将颜色首选项存储在静态变量中，并在静态构造函数中对其进行初始化。该字段声明为只读，这意味着它的值只能在构造函数中设置。你将在本章后面详细了解只读字段。代码使用了微软作为框架类库一部分提供的几个有用结构体：System.DateTime 和 System.Drawing.Color。DateTime 实现了一个静态属性——Now，它返回当前时间——以及一个实例属性——DayOfWeek，它用于确定日期时间表示的是星期几。Color（在在线第 48 章“使用 GDI+ 进行图形处理”中讨论）用于存储颜色。它实现了各种静态属性，例如本示例中使用的 Red 和 Green，它们返回常用颜色。要使用 Color，你需要在编译时引用 System.Drawing.dll 程序集，并且必须为 System.Drawing 命名空间添加 using 语句：

```
using System;
using System.Drawing;
```

你可以使用以下代码测试静态构造函数：

```
class MainEntryPoint
{
    static void Main(string[] args)
    {
        Console.WriteLine("User-preferences: BackColor is: " +
            UserPreferences.BackColor.ToString());
    }
}
```

编译并运行此代码将产生以下输出：

User-preferences: BackColor is: Color (Red)

当然，如果代码在周末执行，你的颜色首选项将是 Green。

## 从其他构造函数调用构造函数

你有时可能会遇到这样的情况：一个类中有多个构造函数，可能是为了容纳一些可选参数，而这些构造函数有一些共同的代码。例如，请考虑以下内容：

```
class Car
{
    private string description;
    private uint nwheels;
    public Car(string description, uint nwheels)
    {
        this.description = description;
        this.nwheels = nwheels;
    }
    public Car(string description):this(description, 4)
    {
        // etc
    }
}
```

在此上下文中，`this` 关键字只是导致调用参数匹配最接近的构造函数。请注意，任何构造函数初始化器都会在构造函数体之前执行。假设运行以下代码：

```
Car myCar = new Car("Proton Persona");
```

在此示例中，两参数构造函数在一参数构造函数体中的任何代码之前执行（尽管在此特定情况下，由于一参数构造函数体中没有代码，因此没有区别）。

C# 构造函数初始化器可以包含对同一类中另一个构造函数的一次调用（使用刚才介绍的语法），或对直接基类中构造函数的一次调用（使用相同的语法，但使用关键字 `base` 而不是 `this`）。不能在初始化器中放置多个调用。

## readonly 字段

常量作为包含不可更改值的变量的概念，是 C# 与大多数编程语言共有的。然而，常量不一定能满足所有要求。偶尔，你可能会有一些变量，其值不应更改，但直到运行时才知道该值。C# 提供了另一种在此场景中有用的变量类型：`readonly` 字段。

`readonly` 关键字比 `const` 更具灵活性，允许在你希望某个字段是常量，但又需要执行一些操作来确定其初始值的情况下使用。规则是，你可以在构造函数中为 `readonly` 字段赋值，但不能在其他任何地方赋值。`readonly` 字段也可以是实例字段而非静态字段，类的每个实例可以有不同的值。这意味着，与 `const` 字段不同，如果你希望 `readonly` 字段是静态的，必须将其声明为静态。

假设你有一个用于编辑文档的 MDI 程序，出于许可原因，你想限制可以同时打开的文档数量。现在假设你正在销售不同版本的软件，客户有可能升级其许可证以同时打开更多文档。显然，这意味着你不能在源代码中硬编码最大数量。你可能需要一个字段来表示这个最大数量。每次启动程序时，都必须读取该字段——也许是从注册表项或其他文件存储中读取——因此你的代码可能如下所示：

```
public class DocumentEditor
{
    public static readonly uint MaxDocuments;
    static DocumentEditor()
    {
        MaxDocuments = DoSomethingToFindOutMaxNumber();
    }
}
```

在此示例中，该字段是静态的，因为每个运行中的程序实例只需要存储一次最大文档数量。这就是为什么它在静态构造函数中初始化。如果你有一个实例 `readonly` 字段，你将在实例构造函数中对其初始化。例如，你编辑的每个文档大概都有一个创建日期，你不希望用户更改它（因为那相当于篡改过去）。请注意，该字段也是 `public` —— 通常不需要将 `readonly` 字段设为私有，因为按定义它们不能被外部修改（同样的原则也适用于常量）。

