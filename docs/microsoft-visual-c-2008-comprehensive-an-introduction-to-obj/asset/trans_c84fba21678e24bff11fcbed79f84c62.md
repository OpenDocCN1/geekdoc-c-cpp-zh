

### 方法

在第 2 章中，你了解到当你调用带有 double 参数的方法时，会发生一个称为隐式转换的过程。

在图 6-34 的 Main() 方法中，先传递整数参数再传递 double 参数调用 SimpleMethod() 会执行该方法的第一个版本，而先传递 double 参数再传递整数参数调用 SimpleMethod() 会执行该方法的第二个版本。对于每次这样的调用，编译器都能为你发送的参数找到精确匹配。但是，如果使用两个整数参数调用 SimpleMethod()，如阴影语句所示，就会出现歧义情况，因为方法调用没有精确匹配。因为第一个整数可以提升为 double（匹配重载方法的第二个版本），或者第二个整数可以提升为 double（匹配第一个版本），编译器不知道该使用哪个版本的 SimpleMethod()，程序将无法编译或执行。图 6-35 显示了生成的错误消息。

```
C:\CB\Chapter 06>csc AmbiguousMethods.cs
Microsoft (R) Visual C# 2008 Compiler version 3.5.20706.1
for Microsoft (R) .NET Framework version 3.5
Copyright (C) Microsoft Corporation. All rights reserved.

AmbiguousMethods.cs(10,72): error CS0121: The call is ambiguous between the
    following methods or properties: 'AmbiguousMethods.SimpleMethod(int,
    double)' and 'AmbiguousMethods.SimpleMethod(double, int)'
C:\CB\Chapter 06>
```

图 6-35 由歧义方法调用生成的错误消息

### 方法

重载方法本身并不歧义——只有当你创建歧义情况时，它才会变得歧义。如果程序中包含可能歧义的方法，但你不进行歧义方法调用，该程序将正常运行。例如，如果从图 6-34 的程序中删除包含两个整数的 SimpleMethod() 调用，该程序将按预期运行。

### 方法

如果从图 6-34 的程序中删除 SimpleMethod() 的一个版本，那么使用两个整数参数的方法调用将可以工作，因为其中一个整数可以提升为 double。

可以通过为同名方法提供不同的参数列表来正确重载方法。名称相同、参数列表相同但返回类型不同的方法不是重载——它们是非法的。例如，以下两个方法不能在一个程序中共存：

```
public static int AMethod(int x)
public static void AMethod(int x)
```

编译器根据参数列表确定调用哪个方法的多个版本之一。当进行方法调用 AMethod(17) 时，编译器将不知道执行哪个方法，因为两种可能性都接受整数参数。同样，以下方法不能与之前的任何一个版本共存：

```
public static void AMethod(int someNumber)
```

尽管此方法为传递的值使用了不同的局部标识符，但对编译器来说，其参数列表仍然相同——一个单一的整数。

- 1. 以下方法可能存在歧义：
  - public static int Method1(int g)
  - public static int Method1(int g, int h)

- 2. 以下方法可能存在歧义：
  - public static double Method2(int j)
  - public static int Method2(int k)

- 3. 以下方法可能存在歧义：
  - public static void Method3(string m)
  - public static string Method3(string n)

## 你来做

### 调用方法

要编写一个程序，其中 Main() 方法调用另一个显示公司徽标的方法：

- 1. 在文本编辑器中打开一个新文件。输入使用 System 命名空间的语句，然后输入 DemoLogo 类的类头，并输入类的开始花括号。

```
using System;
public class DemoLogo
{
```

- 2. 为 DemoLogo 类输入 Main() 方法。此方法打印一行，然后调用 PrintCompanyLogo() 方法。

```
public static void Main()
{
    Console.Write("Our company is ");
    PrintCompanyLogo();
}
```

- 3. 添加一个打印公司两行徽标的方法。

```
public static void PrintCompanyLogo()
{
    Console.WriteLine("See Sharp Optical");
    Console.WriteLine("We prize your eyes");
}
```

- 4. 为类添加结束花括号 (})，然后将文件另存为 **DemoLogo.cs**。

- 5. 编译并执行程序。输出应如图 6-36 所示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_261_0.png)

图 6-36 DemoLogo 程序的输出

## 编写接收参数并返回值的方法

接下来，你将编写一个名为 `CalcPhoneCallPrice()` 的方法，它既接收参数又返回值。该方法的目的是获取电话通话长度（分钟）和每分钟费率，然后计算通话价格，假设每次通话除了每分钟费用外，还包含 25 美分的连接费。编写 `CalcPhoneCallPrice()` 方法后，你将编写一个 `Main()` 方法，使用四组不同的数据作为参数调用 `CalcPhoneCallPrice()` 方法。

### 创建包含接收两个参数并返回值的方法的类：

- 1. 打开文本编辑器并输入 `using System;` 语句。

- 2. 添加 `public class PhoneCall` 的类头和一个开始花括号。

- 3. 输入以下 `CalcPhoneCallPrice()` 方法。它接收一个整数和一个 `double` 作为参数。通话费计算为 0.25 加上分钟数乘以每分钟费率。该方法将通话费返回给调用方法。

```csharp
public static double CalcPhoneCallPrice(int minutes,
   double rate)
{
   const double BASE_FEE = 0.25;
   double callFee;
   callFee = BASE_FEE + minutes * rate;
   return callFee;
}
```

- 4. 为 `PhoneCall` 类添加 `Main()` 方法头。开始方法时声明两个数组；一个包含两个通话长度，另一个包含两个费率。你将使用通话长度和费率的所有可能组合来测试 `CalcPhoneCallPrice()` 方法。另外，声明一个名为 `priceOfCall` 的 double 变量，用于保存计算出的通话价格结果。

```csharp
public static void Main()
{
   int[] callLength = { 2, 5 };
   double[] rate = { 0.03, 0.12 };
   double priceOfCall;
```

- 5. 添加一条语句，打印列标题，下面可以列出通话长度、费率和价格的组合。三个列标题均右对齐，每个占据 10 个字符宽的字段。

```csharp
Console.WriteLine("{0, 10}{1, 10}{2, 10}",
"Minutes", "Rate", "Price");
```

- 6. 添加一对嵌套循环，依次将每个 callLength 和每个 rate 传递给 CalcPhoneCallPrice() 方法。每传递一对，结果将存储在 priceOfCall 变量中，并显示详细信息。使用嵌套循环可以传递每种通话时间和费率的组合，以便方便地测试多种值的可能性。

```csharp
for(int x = 0; x < callLength.Length; ++x)
{
    for(int y = 0; y < rate.Length; ++y)
    {
        priceOfCall = CalcPhoneCallPrice(callLength[x],
        rate[y]);
        Console.WriteLine("{0, 10}{1, 10}{2, 10}",
        callLength[x], rate[y],
        priceOfCall.ToString("C"));
    }
}
```

- 7. 为 Main() 方法添加一个结束花括号，并为 PhoneCall 类添加另一个。

- 8. 将文件另存为 PhoneCall.cs。编译并运行程序。输出如图 6-37 所示。它展示了当你为参数使用不同值时，单个方法如何产生各种结果。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_262_0.png)

图 6-37 PhoneCall 程序的输出

## 使用引用参数

当你希望方法能够访问调用方法中参数的内存地址时，会使用引用参数。例如，假设你有两个值，想要交换它们（或互换），使每个值等于另一个值的值。因为你想更改两个值，接受参数副本的方法将不起作用——一个方法最多只能返回一个值。因此，你可以使用引用参数为你的方法提供要更改的值的实际地址。

