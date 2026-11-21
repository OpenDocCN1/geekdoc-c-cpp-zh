

## 了解可选的 static 修饰符

此外，您可以将方法声明为 **静态** 或 **非静态**。如果使用关键字修饰符 `static`，则表示可以在不引用对象的情况下调用方法。相反，您引用类。例如，如果您有一个名为 PayrollApplication 的类，其中包含名为 DeductUnionDues() 的静态方法，则可以使用类名、点号和方法名调用该方法，如下所示：

```
PayrollApplication.DeductUnionDues();
```

如果从同一类中的另一个方法调用该方法，可以使用类名作为前缀，但这不是必需的。

如果未指示方法为静态，则默认情况下它是非静态，并且只能与对象一起使用。静态方法不能调用非静态方法。（但是，非静态方法可以调用静态方法。）当您在“使用类和对象”一章中开始创建自己的类对象时，将编写许多非静态方法，并且对这些术语用法的理解会变得更加清晰。尽管可以在类中组合静态和非静态方法（和数据），但目前本书将遵循以下两条规则：

- 在控制台应用程序中创建的所有方法都将是静态。
- 稍后在本章中，您将了解在 Form 类中创建的 GUI 应用程序的方法将是非静态。

## 了解返回类型

每个方法都有一个 **返回类型**，指示方法将向调用它的任何其他方法返回什么类型的值。如果方法不返回值，则其返回类型为 void。方法的返回类型更简洁地称为 **方法类型**。稍后在本章中，您将创建返回值的方法；目前，这些方法将是 void 方法。

> 当方法的返回类型为 void 时，大多数 C# 程序员不会在方法末尾使用 return 语句。但是，您可以使用以下语句结束 void 方法，该语句表示不返回任何内容：
> return;

> 当您编写类似 inputString = Console.ReadLine(); 的语句时，您已使用了 ReadLine() 方法的返回值。
> ReadLine() 方法调用可以赋值给字符串这一事实意味着其返回类型为 string。

## 了解方法标识符

每个方法都有一个名称，该名称必须是合法的 C# 标识符；也就是说，它不能包含空格，并且必须以字母或下划线开头。按照惯例，许多程序员以动词开头命名方法，因为方法会导致操作。常规方法名称示例包括 DeductTax() 和 DisplayNetPay()。

每个方法名称后面都跟着一组括号。有时这些括号包含参数，但在最简单的方法中，括号是空的。方法的参数是一个变量，用于保存调用方法时传递给该方法的数据。参数和实参这两个术语密切相关。实参是方法调用中的数据，而参数在方法执行时接收实参的值。

## 创建简单方法

总而言之，在控制台应用程序中编写的第一个方法将是公共、静态 和 void，并且具有空参数列表。因此，您可以按照图 7-2 所示编写 ShowWelcomeMessage() 方法。根据其声明，该方法是公共 和 静态 的。它不返回任何内容，因此其返回类型为 void。其标识符是 ShowWelcomeMessage，并且它不接收任何内容，因此括号是空的。方法体由三个 WriteLine() 语句组成，出现在花括号内。

```
public static void ShowWelcomeMessage()
{
   Console.WriteLine("Welcome");
   Console.WriteLine("It's a pleasure to serve you");
   Console.WriteLine("Enjoy the program");
}
```

图 7-2 ShowWelcomeMessage() 方法

您可以在方法体中放置任何想要的语句，并且可以在方法中声明变量。当在方法中声明变量时，该变量仅从该点到方法结束期间可知；同一类中的其他方法不知道该变量。程序元素的作用域是可以使用它的代码段。

您可以将方法放在其自己的文件中，如下一节所示。您也可以将方法放在将使用它的程序的文件中，但不能将方法放在任何其他方法内。图 7-3 显示了可以在 HelloClass 程序文件中放置 ShowWelcomeMessage() 方法的两个位置——在 Main() 方法标头之前或在 Main() 方法的右花括号之后。

```
using System;
public class HelloClass
{
    // The ShowWelcomeMessage() method could go here
    public static void Main()
    {
        Console.WriteLine("Hello");
    }
    // Alternatively, the ShowWelcomeMessage() method could go here
    // But it cannot go in both places
}
```

图 7-3 方法的放置位置

如果 Main() 方法调用 ShowWelcomeMessage() 方法，则只需将 ShowWelcomeMessage() 方法的名称作为 Main() 方法体中的语句即可。图 7-4 显示了带有方法调用（阴影显示）的完整程序，图 7-5 显示了输出。

```
using System;
public class HelloClass
{
    public static void Main()
    {
        ShowWelcomeMessage();
        Console.WriteLine("Hello");
    }
    public static void ShowWelcomeMessage()
    {
        Console.WriteLine("Welcome");
        Console.WriteLine("It's a pleasure to serve you");
        Console.WriteLine("Enjoy the program");
    }
}
```

图 7-4 带有调用 ShowWelcomeMessage() 方法的 Main() 方法的 HelloClass 程序

ShowWelcomeMessage() 方法必须是静态，因为它从 Main() 调用，而 Main() 也是静态，并且未创建对象来使用 ShowWelcomeMessage() 方法。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_304_0.png)

图 7-5 HelloClass 程序的输出

当 Main() 方法执行时，它会调用 ShowWelcomeMessage() 方法，然后显示“Hello”。因为 Main() 方法在显示“Hello”之前调用 ShowWelcomeMessage() 方法，所以构成欢迎消息的三行首先出现在输出中。

两个不同的类中每个都可以有名为 ShowWelcomeMessage() 的自己的方法。第二类中的此类方法将与第一类中同名的方法完全不同。

## 编写没有参数和返回值的方法

- 1. 方法标头必须包含声明的可访问性。
- 2. 方法标头必须包含返回类型。
- 3. 方法标头必须包含标识符。

错误的陈述是 #1。在方法标头中声明可访问性是可选的。如果不使用访问修饰符，则方法默认为 私有。

## 编写需要单个参数的方法

某些方法需要其他信息。如果方法不能接收实参，那么您将不得不编写无限数量的方法来覆盖每种可能的情况。例如，当您预约牙医时，您不需要为一年中的每一天和每天的每个可能时间使用不同的方法。相反，您可以将日期和时间作为信息提供给方法，无论您提供什么日期和时间，该方法都会正确执行。如果您设计一个方法来对数值进行三倍处理，那么向 Triple() 方法提供一个表示要三倍处理的值的实参是有意义的，而不是必须开发 Triple1() 方法、Triple2() 方法等等。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_305_0.png)

您已经使用过一个方法，向其提供了各种各样的参数。在任何调用中，System.WriteLine() 方法都可以接收无限数量的字符串之一作为参数——“Hello”、“Goodbye”等等。无论您向 WriteLine() 方法发送什么消息，该消息都会正确显示。

当您编写接受参数的方法声明时，需要在方法声明括号内包含以下项目：

- 参数的类型
- 参数的本地标识符（名称）

例如，考虑一个名为 DisplaySalesTax() 的公共方法，它将售价乘以 7% 并显示结果。可用的 DisplaySalesTax() 方法的标头可能如下：

```
public static void DisplaySalesTax(double saleAmount)
```

您可以将方法声明中的括号视为进入方法的漏斗——列在那里的数据参数会“落入”方法中。

括号中的参数 double saleAmount 表示 DisplaySalesTax() 方法将接收 double 类型的值。在方法中，该值将称为 saleAmount。图 7-6 显示了一个完整的方法。

```
public static void DisplaySalesTax(double saleAmount)
{
    double tax;
    const double RATE = 0.07;
    tax = saleAmount * RATE;
    Console.WriteLine("The tax on {0} is {1}",
        saleAmount.ToString("C"), tax.ToString("C"));
}
```

图 7-6 DisplaySalesTax() 方法

