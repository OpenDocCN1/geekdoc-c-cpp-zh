

## 13.7.2 其他异常属性

类 Exception 提供其他属性，包括 HelpLink、Source 和 TargetSite：

- 属性 HelpLink 指定指向描述所发生问题的帮助文件的链接。如果不存在这样的文件，则此属性为 null。
- 属性 Source 指定导致异常的程序集（即应用或库）的名称。
- 属性 TargetSite 指定异常源自的方法。

## 13.7.3 演示异常属性和堆栈展开

我们的下一个示例（图 13.5）演示了类 Exception 的属性 Message、StackTrace 和 InnerException。此外，该示例正式介绍了堆栈展开——当在某个作用域中抛出异常但未捕获时，方法调用堆栈会被“展开”，并尝试在下一个外层 try 块中捕获异常。在讨论属性 StackTrace 和堆栈展开机制时，我们会跟踪调用堆栈上的方法。要查看正确的堆栈跟踪，应使用与第 13.2 节中介绍的类似步骤来执行此程序。

```
1 // Fig. 13.5: Properties.cs
2 // Stack unwinding and Exception class properties.
3 // Demonstrates using properties Message, StackTrace and InnerException.
4 using System;
5
6 class Properties
7 {
8 static void Main()
9 {
10 // call Method1; any Exception generated is caught
11 // in the catch block that follows
12 try
13 {
14 Method1();
15 }
16 catch (Exception exceptionParameter)
17 {
18 // output the string representation of the Exception, then output
19 // properties Message, StackTrace and InnerException
20 Console.WriteLine("exceptionParameter.ToString(): \n" +
21 exceptionParameter.ToString());
22 Console.WriteLine("\nexceptionParameter.Message: \n" +
23 exceptionParameter.Message);
24 Console.WriteLine("\nexceptionParameter.StackTrace: \n" +
25 exceptionParameter.StackTrace);
26 Console.WriteLine("\nexceptionParameter.InnerException: \n" +
27 exceptionParameter.InnerException);
28 }
29 }
```

图 13.5 | 堆栈展开和异常类属性。（第 1 部分，共 3 部分。）

```
// calls Method2
static void Method1()
{
    Method2();
}

// calls Method3
static void Method2()
{
    Method3();
}

// throws an Exception containing an InnerException
static void Method3()
{
    // attempt to convert string to int
    try
    {
        int.Parse("Not an integer");
    }
    catch (FormatException formatExceptionParameter)
    {
        // wrap FormatException in new Exception
        throw new Exception("Exception occurred in Method3",
            formatExceptionParameter);
    }
}
```

```
exceptionParameter.ToString():
System.Exception: Exception occurred in Method3 --->
System.FormatException: Input string was not in a correct format.
   at System.Number.StringToNumber(String str, NumberStyles options,
   NumberBuffer& number, NumberFormatInfo info, Boolean parseDecimal)
   at System.Number.ParseInt32(String s, NumberStyles style,
   NumberFormatInfo info)
   at System.Int32.Parse(String s)
   at Properties.Method3() in C:\Users\PaulDeitel\Documents\examples\
   ch13\Fig13_05\Properties\Properties\Properties.cs:line 49
--- End of inner exception stack trace ---
   at Properties.Method3() in C:\Users\PaulDeitel\Documents\examples\
   ch13\Fig13_05\Properties\Properties\Properties.cs:line 54
   at Properties.Method2() in C:\Users\PaulDeitel\Documents\examples\
   ch13\Fig13_05\Properties\Properties\Properties.cs:line 40
   at Properties.Method1() in C:\Users\PaulDeitel\Documents\examples\
   ch13\Fig13_05\Properties\Properties\Properties.cs:line 34
   at Properties.Main() in C:\Users\PaulDeitel\Documents\examples\
   ch13\Fig13_05\Properties\Properties\Properties.cs:line 14
exceptionParameter.Message:
Exception occurred in Method3
```

图 13.5 | 堆栈展开和异常类属性。（第 2 部分，共 3 部分。）

```
exceptionParameter.StackTrace:
 at Properties.Method3() in C:\Users\PaulDeitel\Documents\examples\
 ch13\Fig13_05\Properties\Properties.cs:line 54
 at Properties.Method2() in C:\Users\PaulDeitel\Documents\examples\
 ch13\Fig13_05\Properties\Properties.cs:line 40
 at Properties.Method1() in C:\Users\PaulDeitel\Documents\examples\
 ch13\Fig13_05\Properties\Properties.cs:line 34
 at Properties.Main() in C:\Users\PaulDeitel\Documents\examples\
 ch13\Fig13_05\Properties\Properties.cs:line 14
exceptionParameter.InnerException:
System.FormatException: Input string was not in a correct format.
 at System.Number.StringToNumber(String str, NumberStyles options,
 NumberBuffer& number, NumberFormatInfo info, Boolean parseDecimal)
 at System.Number.ParseInt32(String s, NumberStyles style,
 NumberFormatInfo info)
 at System.Int32.Parse(String s)
 at Properties.Method3() in C:\Users\PaulDeitel\Documents\examples\
 ch13\Fig13_05\Properties\Properties.cs:line 49
```

图 13.5 | 堆栈展开和异常类属性。（第 3 部分，共 3 部分）

程序执行从 Main 开始，Main 成为方法调用堆栈上的第一个方法。Main 中 try 块的第 14 行调用 Method1（在第 32–35 行声明），它成为堆栈上的第二个方法。如果 Method1 抛出异常，则第 16–28 行的 catch 块处理该异常并输出所发生异常的相关信息。Method1 的第 34 行调用 Method2（第 38–41 行），它成为堆栈上的第三个方法。然后 Method2 的第 40 行调用 Method3（第 44–57 行），它成为堆栈上的第四个方法。

```
Method3
Method2
Method1
Main
```

最近被调用的方法（Method3）出现在堆栈顶部；第一个被调用的方法（Main）出现在堆栈底部。Method3 中的 try 语句（第 47–56 行）调用方法 int.Parse（第 49 行），该方法尝试将字符串转换为 int。此时，int.Parse 成为调用堆栈上的第五个也是最后一个方法。

## 13.7.4 抛出带有 InnerException 的异常

因为传递给 int.Parse 的参数不是 int 格式，第 49 行抛出一个 FormatException，该异常在 Method3 的第 51 行被捕获。该异常终止了对 int.Parse 的调用，因此该方法从方法调用堆栈中展开（即移除）。然后 Method3 中的 catch 块创建并抛出一个 Exception 对象。传递给 Exception 构造函数的第一个参数是我们示例的自定义错误消息，“Exception occurred in Method3。”第二个参数——InnerException——“所捕获的 FormatException。”此新异常对象的 StackTrace 反映了抛出异常的位置（第 54–55 行）。现在 Method3 终止，因为 catch 块中抛出的异常未在方法体中被捕获。因此，控制权返回到调用堆栈中前一个方法（Method2）中调用 Method3 的语句。这会将 Method3 从方法调用堆栈中展开。

当控制权返回到 Method2 的第 40 行时，CLR 确定第 40 行不在 try 块中。因此，异常无法在 Method2 中被捕获，Method2 终止。这会将 Method2 从调用堆栈中展开，并将控制权返回到 Method1 的第 34 行。

同样，第 34 行不在 try 块中，因此 Method1 无法捕获异常。该方法终止并从调用堆栈中展开，将控制权返回到位于 try 块中的 Main 的第 14 行。Main 中的 try 块退出，catch 块（第 16–28 行）捕获异常。catch 块使用属性 Message、StackTrace 和 InnerException 来创建输出。堆栈展开会持续进行，直到某个 catch 块捕获异常或程序终止。

## 13.7.5 显示有关异常的信息

图 13.5 中的第一个输出块（我们已重新格式化以提高可读性）包含异常的字符串表示形式，该形式由对方法 ToString 的隐式调用返回。该字符串以异常类名称开头，后跟 Message 属性值。接下来的四个项目显示 InnerException 对象的堆栈跟踪。输出块的其余部分显示 Method3 中第 54–55 行抛出的异常的 StackTrace。StackTrace 属性表示异常抛出点时的方法调用堆栈状态，而不是异常最终被捕获时的状态。每个以“at”开头的 StackTrace 行都表示调用堆栈上的一个方法。这些行指示异常发生所在的方法、该方法所在的文件以及文件中抛出点的行号。内部异常信息包括内部异常堆栈跟踪。

> 错误预防提示 13.5
> 在捕获并重新抛出异常时，在重新抛出的异常中提供其他调试信息。为此，创建一个包含更具体调试信息的 Exception 子类对象，然后将原始捕获的异常传递给新异常对象的构造函数，以初始化 InnerException 属性。

(Exception occurred in Method3 (two lines) 只是显示 Method3 中抛出的异常的 Message 属性值（Exception occurred in Method3）。

第三个输出块显示 Method3 中抛出的异常的 StackTrace 属性。此 StackTrace 属性包含从 Method3 的第 54 行开始的堆栈跟踪，因为那是创建并抛出 Exception 对象的位置。堆栈跟踪始终从异常的抛出点开始。

最后，最后一个输出块显示 InnerException 属性的字符串表示形式，其中包括异常对象的命名空间和类名，以及其 Message 和 StackTrace 属性。

## 13.8 用户定义的异常类

在许多情况下，您可以使用 .NET Framework 类库中的现有异常类来指示程序中发生的异常。但是，在某些情况下，您可能希望创建特定于程序中发生问题的新异常类。用户定义的异常类应直接或间接派生自类 Exception。

