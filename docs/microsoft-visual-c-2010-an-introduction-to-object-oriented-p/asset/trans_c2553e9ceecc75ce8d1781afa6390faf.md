

## 创建对象

- 1. 声明类会创建一种新数据类型的一个对象。
- 2. 声明类后，必须使用 new 运算符为该类的对象分配内存并实例化它。
- 3. 对象实例化后，可以使用对象标识符、一个点和方法调用来访问其公共成员。

> 错误的陈述是 #1。声明类不会创建任何实际对象。该声明仅描述该类的对象将是什么样子。

## 创建属性

经常，你与对象一起调用的方法用于更改其字段的状态。例如，你可能想要设置或更改聚会的日期或时间。在 Employee 类中，你可以编写一个如 SetIdNumber() 这样的方法来设置员工的 idNumber 字段，如下所示：

```
public void SetIdNumber(int number)
{
    idNumber = number;
}
```

然后，在实例化名为 myAssistant 的 Employee 对象后，你可以使用类似以下的语句调用该方法：

```
myAssistant.SetIdNumber(785);
```

虽然这种技术可行，并且可能在其他编程语言中使用，但 C# 程序员更经常创建属性来执行类似任务。属性是类的一个成员，用于提供对类字段的访问；属性定义字段将如何被设置和检索。属性结合了私有字段和公共方法的最佳特性：

- * 与公共方法一样，它们保护私有数据免受外部访问。
- * 与字段一样，它们的名称使用方式与简单变量名相同。创建属性后，客户端程序中的语法会变得更自然、更易于理解。

属性具有 **访问器**，用于指定访问类字段时执行的语句。具体来说，属性包含用于设置对象字段的 **set 访问器** 和用于检索存储值的 **get 访问器**。

> 当属性具有 set 访问器时，程序员说该属性可以“写入”。当它具有 get 访问器时，程序员说该属性可以“读取”。当属性只有 get 访问器（而没有 set 访问器）时，它是一个 **只读属性**。

> C# 程序员将属性称为“智能字段”。

> 在 C# 中，get 和 set 访问器通常分别称为 **获取器** 和 **设置器**。

### 图 9-8 具有定义属性的 Employee 类

图 9-8 显示了一个 Employee 类，其中名为 IdNumber 的属性已在阴影区域定义。属性声明类似于变量声明；它包含访问修饰符、数据类型和标识符。它也类似于方法，后面跟着包含语句的花括号。按照惯例，属性标识符与它操作的字段相同，只是首字母大写。在属性标识符之后，你在花括号之间定义访问器。图 9-8 中的 IdNumber 属性同时包含 get 和 set 访问器；属性声明可以包含 get 访问器、set 访问器或两者。

```
class Employee
{
    private int idNumber;
    public int IdNumber
    {
        get
        {
            return idNumber;
        }
        set
        {
            idNumber = value;
        }
    }
    public void WelcomeMessage()
    {
        Console.WriteLine("Welcome from Employee #{0}", IdNumber);
        Console.WriteLine("How can I help you?");
    }
}
```

> 注意属性的大小写。例如，在 IdNumber 的 get 访问器中，如果返回 IdNumber 而不是 idNumber，你会启动一个无限循环——该属性会不断访问自身。

在图 9-8 的 WelcomeMessage() 方法中，显示了 IdNumber 属性。或者，该方法可以继续使用 idNumber 字段（如图 9-3 所示），因为该方法与字段属于同一个类。程序员们对于类的方法是应使用字段还是属性来访问其自身方法存在分歧。一种流行的观点是，如果 get 和 set 访问器设计良好，则应在所有地方使用它们，即使在类内部也是如此。有时，你希望字段为只读，因此不创建 set 访问器。在这种情况下，你可以在类方法中使用该字段（按照惯例，首字母小写）。

在本书中，你在程序图中看到过以粗体显示的关键字。单词 get 和 set 不是 C# 关键字——例如，你可以在 C# 程序中声明一个名为 get 的变量。但是，在属性中，get 和 set 具有特殊含义，不允许在那里声明为标识符。在 Visual Studio 集成开发环境中，单词 get 和 set 在属性中显示为蓝色，但在其他地方显示为黑色。虽然单词“value”在属性中具有特殊含义，但它在 Visual Studio IDE 中不显示颜色，因此在本书中未以粗体显示。

在特定情况下充当关键字的标识符称为上下文关键字。C# 有六个上下文关键字：get、set、value、partial、where 和 yield。

属性中的每个访问器看起来像一个方法，只是标识符中不包含括号。set 访问器像一个接受参数并将其赋给变量的方法。但是，它不是方法，你也不与它一起使用括号。get 访问器返回与属性关联的字段的值，但你不编码返回类型；get 访问器的返回类型隐式为其所在属性的类型。

在方法中使用 set 和 get 访问器时，不使用单词“set”或“get”。相反，要设置值，请使用赋值运算符（=），要获取值，只需使用属性名称。例如，如果你声明一个名为 myChef 的 Employee，可以像变量一样简单地分配 IdNumber，如下所示：

```
Employee myChef = new Employee();
myChef.IdNumber = 2345;
```

在第二条语句中，IdNumber 属性被设置为 2345。等号右边的值作为名为 value 的隐式参数发送到 set 访问器。（隐式参数是未声明且自动获取其值的参数。）在语句 myChef.IdNumber = 2345; 中，常量 2345 被发送到 set 访问器，在那里它成为 value 的值。在 set 访问器中，value 被赋给类字段 idNumber。idNumber 字段不能直接从 Main() 设置，因为它是私有的；但是，IdNumber 属性可以通过其 set 访问器设置，因为该属性是公共的。

编写 get 访问器允许你像使用简单变量一样使用属性。例如，已声明 Employee 的 ID 号可以使用以下方式显示：

```
Console.WriteLine("ID number is {0}", myChef.IdNumber);
```

表达式 myChef.IdNumber（使用以小写 i 开头的字段名）在客户端程序中不允许，因为 idNumber 是私有的；但是，属性的公共 get 访问器允许显示 myChef.IdNumber。图 9-9 显示了一个使用图 9-8 中定义了访问器的 Employee 类的完整应用程序。图 9-10 显示了输出。

```
using System;
public class CreateEmployeee2
{
   public static void Main()
   {
      Employee myChef = new Employee();
      myChef.IdNumber = 2345;
      Console.WriteLine("ID number is {0}",
         myChef.IdNumber);
      myChef.WelcomeMessage();
   }
}
```

### 图 9-9 使用包含属性的 Employee 类的 CreateEmployeee2 应用程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_391_0.png)

### 图 9-10 CreateEmployeee2 应用程序的输出

此时，声明除了从字段检索值或向字段赋值之外什么也不做的 get 和 set 访问器可能看起来像是费力不讨好。毕竟，如果类字段是公共的而不是私有的，你会直接使用它并避免创建属性的工作。但是，将类字段设为私有并仅按你认为合适的方式允许访问器操作它们是惯例（并且符合面向对象原则）。隐藏数据是面向对象编程的重要特性，控制数据值的设置和使用方式也是如此。此外，你可以自定义访问器以适应你想要对某些类字段的检索和访问方式施加的限制。例如，你可以编写一个 set 访问器来限制 Employee 类中的 ID 号，如下所示：

```
set
{
    if(value < 500)
        idNumber = value;
    else
        idNumber = 500;
}
```

这个 set 访问器将确保 Employee idNumber 永远不会大于 500。如果客户端可以直接访问私有 idNumber 字段，你就无法控制可以在那里分配什么值，但当你为类编写自定义 set 访问器时，你将完全控制允许的数据值。

## 使用自动实现的属性

虽然你可以在属性的 get 和 set 访问器中包含任意数量的自定义语句，但最常见的情况是 set 访问器只是将值赋给相应的类字段，而 get 访问器只是返回字段值。由于 get 和 set 访问器中的代码通常既标准又简短，程序员有时会采用几种简写方法之一来编写属性。

例如，程序员可能不使用图 9-8 中的 11 行代码来编写 IdNumber 属性，而是在五行上编写该属性，如下所示：

```
public int IdNumber
{
    get{return idNumber;}
    set{idNumber = value;}
}
```

