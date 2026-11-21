
构造函数。只有一种情况会执行一个构造函数版本，即客户端同时使用 ID 号和工资作为构造函数参数时。将来，如果需要向类中添加其他语句（例如，确保构造时 ID 号至少为五位数的判断），则该判断将仅添加到构造函数的两参数版本中，所有其他版本都可以使用它。

## 了解构造函数

- 1. 你创建的每个类都会自动提供一个无参数的公共构造函数。
- 2. 如果你为类编写构造函数，则该类没有默认构造函数。
- 3. 你编写的任何构造函数都必须与其类同名，且构造函数不能有返回类型。

错误的陈述是 #2。如果你为类编写无参数构造函数，它将成为默认构造函数，并且你会失去自动提供的版本。如果你只编写需要参数的构造函数，则该类不再包含默认构造函数。

## 使用对象初始化器

对象初始化器允许你在实例化时为类的任何可访问成员或属性赋值，而无需调用带参数的构造函数。例如，假设已创建一个带有公共 IdNumber 属性和无参数构造函数的 Employee 类，你可以按如下方式编写对象初始化器：

```
Employee aWorker = new Employee {IdNumber = 101};
```

在此语句中，101 被赋值给 aWorker 对象的 IdNumber 属性。赋值在一对花括号内进行；类名后不使用圆括号。执行此语句时，类的无参数默认构造函数首先执行，然后进行对象初始化器赋值。

例如，图 9-27 显示了一个包含 IdNumber 和 Salary 属性以及为 Salary 赋值的默认构造函数的 Employee 类。对象初始化器是 C# 3.0 中的新功能。为了演示目的，构造函数显示当前对象的 ID 号和工资。图中还显示了一个实例化一个 Employee 对象并显示其值的程序，图 9-28 显示了输出。在阴影语句中创建对象时，构造函数执行，将 99.99 赋值给 Salary，并显示第一行输出，表明 IDNumber 仍为 0。在 Main() 方法中构造对象后，将显示下一行输出，表明 ID 号的赋值发生在构造之后。

```csharp
using System;
public class DemoObjectInitializer
{
    public static void Main()
    {
        Employee aWorker = new Employee {IdNumber = 101};
        Console.WriteLine("Employee #{0} exists. Salary is {1}." ,
            aWorker.IdNumber, aWorker.Salary);
    }
}
class Employee
{
    public int IdNumber {get; set;}
    public double Salary {get; set;}
    public Employee()
    {
        Salary = 99.99;
        Console.WriteLine("Employee #{0} created. Salary is {1}." ,
            IdNumber, Salary);
    }
}
```

### 图 9-27 DemoObjectInitializer 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_409_0.png)

### 图 9-28 DemoObjectInitializer 程序的输出

要使用对象初始化器，类必须有一个默认构造函数。也就是说，你要么不创建任何构造函数，要么创建一个不需要参数的构造函数。

可以使用对象初始化器进行多个赋值，方法是用逗号分隔它们，如下所示：

```
Employee myAssistant = new Employee {IdNumber = 202,
Salary = 25.00};
```

这一行代码的结果与以下三条语句相同：

```
Employee myAssistant = new Employee();
myAssistant.IdNumber = 202;
myAssistant.Salary = 25.00;
```

使用对象初始化器可以创建多个具有不同初始赋值的对象，而无需提供多个构造函数来覆盖每种可能的情况。此外，使用对象初始化器可以创建具有相同数据类型不同属性不同起始值的对象。例如，考虑图 9-29 中的 Box 类，它包含多个相同类型的属性。构造函数将 Height、Width 和 Depth 属性设置为 1。你可以编写一个接受整数参数并将其赋值给 Height 的构造函数（其他维度使用默认值 1），但随后你无法编写另一个接受整数参数并将其赋值为 Width 的重载构造函数，因为构造函数会产生歧义。但是，通过使用对象初始化器，你可以创建对象并为其赋予所需的属性。图 9-30 显示了一个声明三个 Box 对象的程序，每个对象都有不同的分配维度，图 9-31 显示了输出，证明每个属性都已适当赋值。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_410_0.png)

> 对象初始化器在 LINQ 语句中还有其他用途。你将在“数据查询和 LINQ”章节中了解 LINQ。

```
class Box
{
    public int Height {get; set;}
    public int Width {get; set;}
    public int Depth {get; set;}
    public Box()
    {
        Height = 1;
        Width = 1;
        Depth = 1;
    }
}
```

### 图 9-29 Box 类

```
using System;
public class DemoObjectInitializer2
{
    public static void Main()
    {
        Box box1 = new Box {Height = 3};
        Box box2 = new Box {Width = 15};
        Box box3 = new Box {Depth = 268};
        DisplayDimensions(1, box1);
        DisplayDimensions(2, box2);
        DisplayDimensions(3, box3);
    }
    internal static void DisplayDimensions(int num, Box box)
    {
        Console.WriteLine("Box {0}: Height: {1} Width: {2} Depth: {3}",
            num, box.Height, box.Width, box.Depth);
    }
}
```

### 图 9-30 DemoObjectInitializer2 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_411_0.png)

### 图 9-31 DemoObjectInitializer2 程序的输出

## 使用对象初始化器

假设一个正常工作的程序包含以下对象初始化器：
Invoice oneBill = new Invoice {Amount = 0};

- 1. 你知道 Invoice 类包含默认构造函数。
- 2. 你知道 Amount 是公共的。
- 3. 你知道 Invoice 类包含单个属性。

> 错误的陈述是 #3。Invoice 类可能包含任意数量的属性，但是，此语句中只初始化了一个属性。

## 重载运算符

C# 运算符是你用于对对象执行操作的符号。你已使用过许多运算符，包括算术运算符（如 + 和 -）和逻辑运算符（如 == 和 <）。看似相同的操作或命令可能会产生不同的操作。这种情况在所有计算机编程语言中都很常见，而不仅仅是面向对象语言。例如，在大多数编程语言以及电子表格和数据库等应用程序中，+ 运算符有多种含义。其中一些包括：

- - 在值前单独使用（称为一元形式），+ 表示正值，如表达式 +7。
- - 在两个整数之间（称为二元形式），+ 表示整数加法，如表达式 5 + 9。
- - 在两个浮点数之间（也称为二元形式），+ 表示浮点加法，如表达式 6.4 + 2.1。

将值表示为正与使用 + 运算符执行算术是不同的操作，因此 + 被多次重载，因为它可以接受一个或两个参数，并且在每种情况下都有不同的含义。它还可以接受不同的操作数类型——你使用 + 来添加两个 int、两个 double、一个 int 和一个 double，以及各种其他组合。每种用法在幕后都会导致不同的操作。

你已经了解到，当像加号这样的语言特性根据上下文具有多种含义时，它就是重载的。

除了重载之外，编译器在将 + 符号用于混合算术时，通常还需要执行强制转换或隐式转换。例如，在 C# 中将整数和浮点数相加时，在执行相应的加法代码之前，整数会被强制转换为浮点数。你在第 2 章中了解过转换。

就像在整数和 double 之间使用 + 来相加很方便一样，在 Employee 或 Book 等对象之间使用 + 来相加也可能很方便。要能够在自己的对象上使用算术符号，必须重载这些符号。

C# 运算符根据它们接受一个还是两个参数分别被分类为一元运算符或二元运算符。重载规则如下列表所示。
