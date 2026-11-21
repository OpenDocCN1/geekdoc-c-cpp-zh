

在着色语句中传递的参数从方法获取其值，因此在传入时不为它们提供值是合理的。相反，它们在方法中获取值并保留输出的值。图 6-25 显示了程序的典型执行。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_250_0.png)

图 6-25 InputMethodDemo 程序的输出

总之，当你需要一个方法来修改单个值时，你有两个选择：

- 你可以将值参数发送到方法，在方法内修改变量的局部版本，返回修改后的值，并将返回值赋给调用方法中的原始变量。
- 你可以发送引用参数或输出参数，并在方法内修改原始值。

当你希望方法修改多个变量时，使用引用参数或输出参数有一个主要优势。一个方法只能有一个返回类型，并且最多只能返回一个值。通过向方法使用引用参数或输出参数，你可以修改多个值。

> **注意** 与简单参数一样，在将数组传递给方法时，可以使用 out 或 ref。当你希望方法使用调用方法中命名数组的位置来创建新数组时，可以这样做。例如，假设 Main() 方法声明一个数组，不赋任何值或不使用 new 运算符分配内存，如下所示：
>
> double[] payRate;
>
> 然后你可以将数组传递给具有以下标头的方法：
>
> AssignValues(out double[] money);
>
> 你可以通过使用以下语句来实现：
>
> AssignValues(out payRate);
>
> 在 AssignValues() 方法中，你可以将数组初始化为 money = new double[6]; 从而创建一个新数组

## 使用参数数组

当你不知道最终可能向方法发送多少个参数时，可以声明一个参数数组——即在方法标头中使用关键字 params 声明的局部数组。此类方法接受任意数量的参数。

例如，具有以下标头的方法接受字符串数组：
public static void DisplayStrings (params string[] people)

在调用此方法时，你可以使用一个、两个或任意数量的字符串作为实际参数；在方法内部，它们将被视为数组。图 6-26 显示了一个程序，该程序三次调用 DisplayStrings()——一次传递一个字符串参数，一次传递三个字符串参数，一次传递一个字符串数组。在每种情况下，该方法都能正确工作，将传递的字符串视为数组并适当显示它们。图 6-27 显示了输出。

```
using System;
public class ParamsDemo
{
    public static void Main()
    {
        string[] names = {"Mark", "Paulette", "Carol", "James"};
        DisplayStrings("Ginger");
        DisplayStrings("George", "Maria", "Thomas");
        DisplayStrings(names);
    }
    public static void DisplayStrings (params string[] people)
    {
        foreach(string person in people)
        Console.Write("{0} ", person);
        Console.WriteLine("\n-------------------------");
    }
}
```

图 6-26 ParamsDemo 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_251_0.png)

图 6-27 ParamsDemo 程序的输出

> **注意** 你可以通过使用诸如 `Display(params Object[] things)` 这样的方法标头来创建更灵活的方法。然后，传递的参数可以是任何类型——字符串、整数、其他类等。该方法可以如下实现：
>
> ```
> public static void Display(params Object[] things)
> {
>     foreach(Object obj in things)
>         Console.Write("{0} ", obj);
>     Console.WriteLine("\n------------------------------------");
> }
> ```
> 所有数据类型都是对象；你将在第 7 章中了解更多关于 Object 类的信息。

> **注意** 在方法声明中，`params` 关键字之后不允许有其他参数，并且一个方法声明中只允许有一个 `params` 关键字。

## 二真一假：在方法中使用 ref、out 和 params 参数

- 1. 值参数在没有修饰符的情况下声明，并接收传入参数的副本；该参数必须已赋值。
- 2. 引用参数使用 `ref` 修饰符声明，接收内存地址，且传入的参数必须已赋值。
- 3. 输出参数使用 `out` 修饰符声明，接收内存地址，且传入的参数必须未赋值。
- 但是，输出参数必须在方法结束前接收一个值。当你使用输出参数时，它不必包含原始值，但可以包含一个值。

## 重载方法

**重载**涉及使用一个术语来表示多种含义。当你使用英语时，你经常重载单词。当你说“打开门”、“睁开眼睛”和“打开计算机文件”时，你描述了三种非常不同的操作，它们使用不同的方法并产生不同的结果。但是，任何精通英语的人都不会在理解你的意思上遇到困难，因为动词“打开”在其后面的名词的上下文中被理解。

> **提示** 重载方法是多态性的一个示例——即方法能够根据上下文适当操作的能力。你最初在第 1 章中了解了 `polymorphism` 术语。

> **注意** 某些 C# 运算符被重载。例如，两个值之间的 + 表示加法，但值左侧的单个 + 表示该值为正。+ 符号根据与其一起使用的参数具有不同的含义。在第 7 章中，你将学习如何重载运算符，以便它们在你自己的类中具有你想要的含义。

> 方法的名称和参数列表构成了方法的签名。

当你重载 C# 方法时，你会编写多个共享名称的方法。编译器根据你与方法一起使用的参数来理解你的意思。例如，假设你创建一个方法来显示带边框的字符串。该方法接收一个字符串，并使用字符串的 Length 属性来确定使用多少个星号来在字符串周围构建边框。图 6-28 显示了该方法。

```
public static void DisplayWithBorder(string word)
{
    const int EXTRA_STARS = 4;
    const string SYMBOL = "*";
    int size = word.Length + EXTRA_STARS;
    int x;
    for(x = 0; x < size; ++x)
        Console.Write(SYMBOL);
    Console.WriteLine();
    Console.WriteLine(SYMBOL + " " + word + " " + SYMBOL);
    for(x = 0; x < size; ++x)
        Console.Write(SYMBOL);
    Console.WriteLine("\n\n");
}
```

图 6-28 带有字符串参数的 DisplayWithBorder() 方法

当程序调用 DisplayWithBorder() 方法并传递一个字符串值（例如 DisplayWithBorder("Ed")）时，该方法计算一个大小，即字符串长度加 4，然后在单行上绘制那么多符号。然后，该方法在下一行显示一个符号、一个空格、该字符串、另一个空格和另一个符号。该方法通过再次显示一行符号和一些空行来结束。图 6-29 显示了一个使用该方法的示例程序，图 6-30 显示了输出。

假设你对 DisplayWithBorder() 方法的输出非常满意，以至于想要使用类似的方法来显示你公司的每周销售目标数字。问题是，每周销售目标金额存储为整数，因此无法传递给现有方法。你可以采用几种方法之一：

- 你可以将整数销售目标转换为字符串并使用现有方法。这是一种可接受的方法，但它要求你在任何使用边框显示整数的程序中都要记住写一个额外步骤。
- 你可以创建一个具有唯一名称（例如 DisplayWithBorderUsingInt()）的新方法，并使用它来接受整数参数。这种方法的缺点是，当你使用不同数据类型时，必须记住不同的方法名称。

