

接下来，main 调用方法 doesNotThrowException（第 17 行）。doesNotThrowException 的 try 块（第 49–52 行）中未抛出异常，因此程序跳过 catch 块（第 53–56 行），但 finally 块（第 57–61 行）仍然执行。控制流转到 finally 块之后的语句（第 63 行）。然后控制返回到 main，程序终止。

> **常见编程错误 11.6**
> 当控制进入 finally 块时，如果异常尚未被捕获，并且 finally 块抛出了在 finally 块中未被捕获的异常，则第一个异常将丢失，finally 块中的异常将返回到调用方法。

> **错误预防提示 11.5**
> 避免在 finally 块中放置可能抛出异常的代码。如果需要此类代码，请在 finally 块内将代码包含在 try...catch 中。

> **常见编程错误 11.7**
> 假设从 catch 块抛出的异常将由该 catch 块或与同一 try 语句关联的任何其他 catch 块处理，可能会导致逻辑错误。

> **良好编程实践 11.2**
> 异常处理旨在从程序代码的主干中删除错误处理代码，以提高程序的清晰度。不要在每条可能抛出异常的语句周围都放置 try...catch...finally。这会使程序难以阅读。相反，应在代码的重要部分周围放置一个 try 块，在该 try 块之后跟随处理每个可能异常的 catch 块，并在 catch 块之后跟随一个 finally 块（如果需要的话）。

## 11.7 堆栈展开和从异常对象获取信息

当在特定作用域中抛出异常但未捕获时，方法调用堆栈会被“展开”，并尝试在下一个外层 try 块中捕获异常。此过程称为堆栈展开。展开方法调用堆栈意味着未捕获异常的方法终止，该方法中的所有局部变量超出作用域，控制返回到最初调用该方法的语句。如果 try 块包围该语句，则尝试捕获异常。如果 try 块未包围该语句或异常未被捕获，则会再次发生堆栈展开。图 11.5 演示了堆栈展开，main 中的异常处理程序展示了如何访问异常对象中的数据。

### 堆栈展开

在 main 中，try 块（第 8–11 行）调用 method1（在第 35–38 行声明），method1 又调用 method2（在第 41–44 行声明），method2 再调用 method3（在第 47–50 行声明）。method3 的第 49 行抛出一个 Exception 对象——这是抛出点。因为第 49 行的 throw 语句未包含在 try 块中，所以发生堆栈展开——method3 在第 49 行终止，然后将控制返回到 method2 中调用 method3 的语句（即第 43 行）。因为没有 try 块包围第 43 行，所以发生堆栈展开

```java
// Fig. 11.5: UsingExceptions.java
// Stack unwinding and obtaining data from an exception object.

public class UsingExceptions
{
   public static void main( String[] args )
   {
      try
      {
         method1(); // call method1
      } // end try
      catch ( Exception exception ) // catch exception thrown in method1
      {
         System.err.printf( "%s\n\n", exception.getMessage() );
         exception.printStackTrace(); // print exception stack trace

         // obtain the stack-trace information
         StackTraceElement[] traceElements = exception.getStackTrace();

         System.out.println( "\nStack trace from getStackTrace:" );
         System.out.printf( "Class\\File\\Line\\Method" );

         // loop through traceElements to get exception description
         for ( StackTraceElement element : traceElements )
         {
            System.out.printf( "%s%s", element.getClassName(),
               element.getFileName() );
            System.out.printf( "%s%s", element.getLineNumber(),
               element.getMethodName() );
         } // end for
      } // end catch
   } // end main

   // call method2; throw exceptions back to main
   public static void method1() throws Exception
   {
      method2();
   } // end method method1

   // call method3; throw exceptions back to method1
   public static void method2() throws Exception
   {
      method3();
   } // end method method2

   // throw Exception back to method2
   public static void method3() throws Exception
   {
      throw new Exception( "Exception thrown in method3" );
   } // end method method3
} // end class UsingExceptions
```

在 method3 中抛出异常

java.lang.Exception: 在 method3 中抛出异常
	at UsingExceptions.method3(UsingExceptions.java:49)
	at UsingExceptions.method2(UsingExceptions.java:43)
	at UsingExceptions.method1(UsingExceptions.java:37)
	at UsingExceptions.main(UsingExceptions.java:10)

来自 getStackTrace 的堆栈跟踪：

| 类 | 文件 | 行 | 方法 |
|-------|------|------|--------|
| UsingExceptions | UsingExceptions.java | 49 | method3 |
| UsingExceptions | UsingExceptions.java | 43 | method2 |
| UsingExceptions | UsingExceptions.java | 37 | method1 |
| UsingExceptions | UsingExceptions.java | 10 | main |

图 11.5 | 堆栈展开和从异常对象获取数据。（第 2 部分，共 2 部分。）

again——method2 在第 43 行终止，并将控制返回到 method1 中调用 method2 的语句（即第 37 行）。因为没有 try 块包围第 37 行，所以又发生一次堆栈展开——method1 在第 37 行终止，并将控制返回到 main 中调用 method1 的语句（即第 10 行）。第 8–11 行的 try 块包围此语句。异常尚未被处理，因此 try 块终止，第一个匹配的 catch 块（第 12–31 行）捕获并处理异常。如果没有匹配的 catch 块，并且异常未在每个抛出它的方法中声明，则会发生编译错误。请记住，这并非总是如此——对于未检查异常，应用程序会编译通过，但运行时会产生意外结果。

### 从异常对象获取数据

请记住，异常派生自类 Throwable。类 Throwable 提供 printStackTrace 方法，用于向标准错误流输出堆栈跟踪（在 11.2 节中讨论）。这在测试和调试中通常很有帮助。类 Throwable 还提供 getStackTrace 方法，用于检索可能由 printStackTrace 打印的堆栈跟踪信息。类 Throwable 的 getMessage 方法返回存储在异常中的描述字符串。

> **错误预防提示 11.6**
> 应用程序中未捕获的异常会导致 Java 的默认异常处理程序运行。这会显示异常名称、指示发生问题的描述性消息以及完整的执行堆栈跟踪。在单线程执行的应用程序中，应用程序终止。在多线程应用程序中，导致异常的线程终止。

> **错误预防提示 11.7**
> Throwable 方法 toString（由所有 Throwable 子类继承）返回一个包含异常类名称和描述性消息的 String。

图 11.5 中的 catch 处理程序（第 12–31 行）演示了 getMessage、printStackTrace 和 getStackTrace。如果我们想将堆栈跟踪信息输出到标准错误流以外的流，可以使用 getStackTrace 返回的信息并将其输出到另一个流，或使用方法 printStackTrace 的一个重载版本。将数据发送到其他流在第 17 章中讨论。第 14 行调用异常的 getMessage 方法以获取异常描述。第 15 行调用异常的 printStackTrace 方法以输出指示异常发生位置的堆栈跟踪。第 18 行调用异常的 getStackTrace 方法以获取作为 StackTraceElement 对象数组的堆栈跟踪信息。第 24–30 行获取数组中的每个 StackTraceElement 并调用其方法 getClassName、getFileName、getLineNumber 和 getMethodName，分别获取该 StackTraceElement 的类名、文件名、行号和方法名。每个 StackTraceElement 表示方法调用堆栈上的一次方法调用。程序输出显示，printStackTrace 打印的堆栈跟踪信息遵循模式：className.methodName(fileName lineNumber)，其中 className、methodName 和 fileName 分别表示异常发生所在的类、方法和文件的名称，lineNumber 表示异常在文件中发生的位置。你在图 11.11 的输出中看到了这一点。方法 getStackTrace 启用对异常信息的自定义处理。将 printStackTrace 的输出与从 StackTraceElements 创建的输出进行比较，可以看出两者包含相同的堆栈跟踪信息。

> **软件工程观察 11.10**
> 
> 永远不要为 catch 处理程序提供空体——这实际上会忽略异常。至少使用 printStackTrace 输出错误消息以指示存在问题。

## 11.8 链式异常

有时，方法会通过抛出特定于当前应用程序的不同异常类型来响应异常。如果 catch 块抛出新异常，则原始异常的信息和堆栈跟踪将丢失。早期的 Java 版本没有提供机制将原始异常信息与新异常的信息包装在一起，以提供显示原始问题发生位置的完整堆栈跟踪。这使得调试此类问题尤其困难。链式异常使异常对象能够保留来自原始异常的完整堆栈跟踪信息。图 11.6 演示了链式异常。

```java
1 // Fig. 11.6: UsingChainedExceptions.java
2 // Chained exceptions.
3
4 public class UsingChainedExceptions
5 {
6    public static void main( String[] args )
7    {
8       try
9       {
```

