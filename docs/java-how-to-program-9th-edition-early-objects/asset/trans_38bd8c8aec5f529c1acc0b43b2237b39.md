

```
10     method1(); // call method1
11     } // end try
12     catch ( Exception exception ) // exceptions thrown from method1
13     {
14         exception.printStackTrace();
15     } // end catch
16
17     } // end main
18
19     // call method2; throw exceptions back to main
20     public static void method1() throws Exception
21     {
22         try
23         {
24             method2(); // call method2
25         } // end try
26         catch ( Exception exception ) // exception thrown from method2
27         {
28             throw new Exception( "Exception thrown in method1", exception );
29         } // end catch
30
31     } // end method1
32
33     // call method3; throw exceptions back to method1
34     public static void method2() throws Exception
35     {
36         try
37         {
38             method3(); // call method3
39         } // end try
40         catch ( Exception exception ) // exception thrown from method3
41         {
42             throw new Exception( "Exception thrown in method2", exception );
43         } // end catch
44
45     } // end method2
46
47     // throw Exception back to method2
48     public static void method3() throws Exception
49     {
50         throw new Exception( "Exception thrown in method3" );
51     } // end method3
52
53     } // end class UsingChainedExceptions
```

```
java.lang.Exception: Exception thrown in method1
    at UsingChainedExceptions.method1(UsingChainedExceptions.java:27)
    at UsingChainedExceptions.main(UsingChainedExceptions.java:10)
Caused by: java.lang.Exception: Exception thrown in method2
    at UsingChainedExceptions.method2(UsingChainedExceptions.java:40)
    at UsingChainedExceptions.method1(UsingChainedExceptions.java:23)
    ... 1 more
Caused by: java.lang.Exception: Exception thrown in method3
    at UsingChainedExceptions.method3(UsingChainedExceptions.java:47)
    at UsingChainedExceptions.method2(UsingChainedExceptions.java:36)
    ... 2 more
```

该程序包含四个方法——main（第 6–16 行）、method1（第 19–29 行）、method2（第 32–42 行）和 method3（第 45–48 行）。main 方法的 try 块中第 10 行调用 method1。method1 的 try 块中第 23 行调用 method2。method2 的 try 块中第 36 行调用 method3。在 method3 中，第 47 行抛出一个新的 Exception。由于该语句不在 try 块中，method3 终止，并将异常返回到调用方法（method2）的第 36 行。该语句在 try 块中；因此，try 块终止，异常在第 38–41 行被捕获。catch 块中第 40 行抛出一个新异常。在这种情况下，会调用带有两个参数的 Exception 构造函数。第二个参数表示导致问题的原始异常。在本程序中，该异常发生在第 47 行。因为异常从 catch 块抛出，method2 终止并将新异常返回到调用方法（method1）的第 23 行。同样，该语句在 try 块中，因此 try 块终止，异常在第 25–28 行被捕获。catch 块中第 27 行抛出一个新异常，并将捕获的异常作为第二个参数传递给 Exception 构造函数。因为异常从 catch 块抛出，method1 终止并将新异常返回到调用方法（main）的第 10 行。main 的 try 块终止，异常在第 12–15 行被捕获。第 14 行打印堆栈跟踪。请注意，在程序输出中，前三行显示最近抛出的异常（即 method1 中第 27 行的异常）。接下来的四行表示从 method2 的第 40 行抛出的异常。最后，最后四行表示从 method3 的第 47 行抛出的异常。另请注意，逆向阅读输出时，它显示还剩下多少个链式异常。

## 11.9 声明新的异常类型

大多数 Java 程序员使用来自 Java API、第三方供应商和免费可用的类库（通常可从 Internet 下载）的现有类来构建 Java 应用程序。这些类的方法通常在出现问题时被声明为抛出适当的异常。你编写代码来处理这些现有异常，以使程序更加健壮。如果你构建其他程序员将使用的类，你可能会发现声明自己的异常类很有用，这些异常类特定于其他程序员使用你的可重用类时可能出现的问题。

**软件工程观察 11.11**

如果可能，请使用现有异常类而不是创建新异常类来指示方法中的异常。Java API 包含许多可能适合你的方法需要指示的问题类型的异常类。

新异常类必须扩展现有异常类，以确保该类可以与异常处理机制一起使用。与任何其他类一样，异常类可以包含字段和方法。典型的新异常类仅包含四个构造函数：一个不接受参数并将默认错误消息 String 传递给超类构造函数；一个接收作为 String 的自定义错误消息并将其传递给超类构造函数；一个接收作为 String 的自定义错误消息和一个 Throwable（用于异常链）并将两者都传递给超类构造函数；以及一个接收 Throwable（用于异常链）并将其传递给超类构造函数。

**良好编程实践 11.3**

将每种严重的运行时故障类型与适当命名的 Exception 类关联起来，可以提高程序的清晰度。

**软件工程观察 11.12**

定义自己的异常类型时，请研究 Java API 中的现有异常类，并尝试扩展相关的异常类。例如，如果你要创建一个新类来表示方法尝试除以零的情况，你可能会扩展类 ArithmeticException，因为除以零发生在算术运算期间。如果现有异常类不适合除以零错误，请决定你的新类应该是受检异常类还是未受检异常类。如果客户端应该被要求处理异常，则新异常类应为受检异常（即，扩展 Exception 但不扩展 RuntimeException）。客户端应用程序应该能够合理地从这种异常中恢复。如果客户端代码应该能够忽略异常（即，异常是未受检的），则新异常类应扩展 RuntimeException。

在第 22 章“自定义泛型数据结构”中，我们提供了一个自定义异常类的示例。我们声明了一个名为 List 的可重用类，它能够存储对象引用列表。在 List 为空时，通常对 List 执行的一些操作是不允许的，例如从列表的前面或后面删除项目。出于这个原因，一些 List 方法抛出异常类 EmptyListException 的异常。

**良好编程实践 11.4**

按照惯例，所有异常类名称都应以单词 Exception 结尾。

## 11.10 前置条件和后置条件

程序员花费大量时间来维护和调试代码。为了便于这些任务并改善整体设计，你可以指定方法执行前后的预期状态。这些状态分别称为前置条件和后置条件。

**前置条件**在方法被**调用**时必须为真。前置条件描述了对方法参数的约束，以及方法在开始执行之前对程序当前状态的任何其他期望。如果不满足前置条件，则方法的行为是**未定义**的——它可能抛出异常、使用非法值继续执行，或尝试从错误中恢复。如果不满足前置条件，你不应期望一致的行为。

**后置条件**在方法成功返回后**之后**为真。后置条件描述了对返回值以及方法可能具有的任何其他副作用的约束。定义方法时，你应该记录所有后置条件，以便其他人在调用你的方法时知道预期结果，并且你应该确保如果前置条件确实满足，你的方法遵守所有后置条件。

当不满足前置条件或后置条件时，方法通常会抛出异常。例如，检查 String 方法 charAt，它具有一个 int 参数——String 中的索引。作为前置条件，方法 charAt 假设 index 是

