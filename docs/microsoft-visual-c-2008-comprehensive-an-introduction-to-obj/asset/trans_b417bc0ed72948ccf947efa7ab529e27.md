

```
using System;
public class BorderDemo
{
    public static void Main()
    {
        DisplayWithBorder("Ed");
        DisplayWithBorder("Theodore");
        DisplayWithBorder("Jennifer Ann");
    }
    public static void DisplayWithBorder(string word)
    {
        const int EXTRA_STARS = 4;
        const string SYMBOL = "*";
        int size = word.Length + EXTRA_STARS;
        for(int x = 0; x < size; ++x)
            Console.Write(SYMBOL);
        Console.WriteLine();
        Console.WriteLine();
        Console.WriteLine(SYMBOL + " " + word + " " + SYMBOL);
        for(int x = 0; x < size; ++x)
            Console.Write(SYMBOL);
        Console.WriteLine();
        Console.WriteLine("in");
    }
}
```

图 6-29 BorderDemo 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_254_0.png)

图 6-30 BorderDemo 程序的输出

你可以重载 DisplayWithBorder() 方法。重载方法涉及编写多个同名方法，但参数类型不同。例如，除了图 6-28 中显示的 DisplayWithBorder() 方法外，你还可以使用图 6-31 中显示的方法。

```
public static void DisplayWithBorder(int number)
{
    const int EXTRA_STARS = 4;
    const string SYMBOL = "*";
    int size = EXTRA_STARS + 1;
    int leftOver = number;
    int x;
    while(leftOver >= 10)
    {
        leftOver = leftOver / 10;
        ++size;
    }
    for(x = 0; x < size; ++x)
        Console.Write(SYMBOL);
    Console.WriteLine();
    Console.WriteLine(SYMBOL + " " + number + " " + SYMBOL);
    for(x = 0; x < size; ++x)
        Console.Write(SYMBOL);
    Console.WriteLine("\n\n");
}
```

图 6-31 带整数参数的 DisplayWithBorder() 方法

在图 6-31 中的 DisplayWithBorder() 方法版本中，参数是 int 类型。确定要显示多少个星号的方法是通过反复除以 10 来发现参数中的位数。例如，当方法的参数为 456 时，leftOver 初始化为 456。因为它至少为 10，所以除以 10，得到 45，size 增加到 2。然后 45 除以 10，得到 4，size 增加到 3。因为 4 不至少为 10，循环结束，程序已确定参数包含三位数。方法的其余部分执行方式与接受字符串参数的原始版本相同。

> 注意 如果向 DisplayWithBorder() 方法传递负整数，该方法将无法正确工作，因为负号占用额外的显示空间。要纠正此问题，你可以修改方法，在传入负参数时向边框添加一个额外符号，或者强制所有负数转换为其正数等效值。

如果程序中同时包含 DisplayWithBorder() 的两个版本，并且你使用字符串调用该方法，例如 DisplayWithBorder("Ed")，则执行图 6-28 中显示的方法的第一个版本。如果在调用 DisplayWithBorder() 时使用整数作为参数，例如 DisplayWithBorder(456)，则执行图 6-31 中显示的方法。图 6-32 显示了一个演示多个方法调用的程序，图 6-33 显示了输出。

```csharp
using System;
public class BorderDemo2
{
    public static void Main()
    {
        DisplayWithBorder("Ed");
        DisplayWithBorder(3);
        DisplayWithBorder(456);
        DisplayWithBorder(897654);
        DisplayWithBorder("Veronica");
    }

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

    public static void DisplayWithBorder(int number)
    {
        const int EXTRA_STARS = 4;
        const string SYMBOL = "*";
        int size = EXTRA_STARS + 1;
        int leftOver = number;

        while(leftOver >= 10)
        {
            leftOver = leftOver / 10;
            ++size;
        }

        for(x = 0; x < size; ++x)
            Console.Write(SYMBOL);
        Console.WriteLine();
        Console.WriteLine(SYMBOL + " " + number + " " + SYMBOL);
        for(x = 0; x < size; ++x)
            Console.Write(SYMBOL);
        Console.WriteLine("\n\n");
    }
}
```

图 6-32 BorderDemo2 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_257_0.png)

图 6-33 BorderDemo2 程序的输出

当方法具有相同的标识符但参数类型不同时，重载是正确的。例如，你可以编写多个具有相同标识符的方法，一个接受 int，另一个接受两个 int，还有一个接受三个 int。第四个版本可以接受一个 int 后跟一个 double，另一个可以接受一个 double 后跟一个 int。还有一个版本可以不接受参数。重载方法中的参数标识符无关紧要；只有方法标识符和参数列表类型会导致方法重载。

与其重载方法，不如选择使用不同名称的方法来接受各种数据类型，并在程序中放置一个决策来确定调用哪个版本的方法。但是，使用一个方法名称并让编译器确定使用哪个方法更方便。重载方法也使其他程序员在未来使用你的方法更加方便。经常，你在类中创建重载方法并非因为你立即需要它们，而是因为你知道客户端程序将来可能需要多个版本，并且程序员更容易记住一个合理的名称来处理功能相同（除了参数类型不同）的任务。

> 在本书中，你已经看到 Console.WriteLine() 方法与字符串参数、数值参数以及无参数一起使用。你还看到过在使用格式字符串以及多个变量时，它与多个参数一起使用。因此，你知道 Console.WriteLine() 是一个重载方法。

### 两个真相和一个谎言：重载方法

- 1. 以下方法是重载的：
  - public static void Method(int a)
  - public static void Method(double d)
- 2. 以下方法是重载的：
  - public static void Method(int a)
  - public static void Method(int a, int b)
- 3. 以下方法是重载的：
  - public static void Method(int a)
  - public static void Method(int a, int b, int c)
- 错误答案是 2。重载方法必须具有相同的名称，但参数列表不同。

## 避免歧义方法

当你重载方法时，存在创建歧义方法的风险——即编译器无法确定使用哪个方法的情况。每次调用方法时，编译器都会决定是否存在合适的方法；如果存在，则执行该方法，否则你会收到一条错误消息。

例如，假设你编写两个简单方法的版本，如图 6-34 中的程序所示。该类包含名为 SimpleMethod() 的两个方法版本——一个接受 double 和 int，另一个接受 int 和 double。

```
using System;
public class AmbiguousMethods
{
    public static void Main()
    {
        int iNum = 20;
        double dNum = 4.5;
        SimpleMethod(iNum, dNum); // calls first version
        SimpleMethod(dNum, iNum); // calls second version
        SimpleMethod(iNum, iNum); // error! Call is ambiguous.
    }
    public static void SimpleMethod(int i, double d)
    {
        Console.WriteLine("Method receives int and double");
    }
    public static void SimpleMethod(double d, int i)
    {
        Console.WriteLine("Method receives double and int");
    }
}
```

图 6-34 包含歧义方法调用的程序

