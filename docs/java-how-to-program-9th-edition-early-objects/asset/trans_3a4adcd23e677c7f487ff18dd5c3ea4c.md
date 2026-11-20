

多个 catch 块，其类型与异常类型或该类型的超类相同。例如，我们可以在针对 ArithmeticException 类型的 catch 块之后跟一个针对 Exception 类型的 catch 块——两者都会匹配 ArithmeticException，但只有第一个匹配的 catch 块会执行。

### 错误预防提示 11.2
单独捕获子类类型容易出错，如果你忘记显式测试一个或多个子类类型；捕获超类可保证捕获所有子类的对象。将超类类型的 catch 块放在所有其他子类 catch 块之后，可确保最终捕获所有子类异常。

### 常见编程错误 11.5
在捕获子类异常类型的其他 catch 块之前放置捕获超类异常类型的 catch 块，将阻止那些 catch 块执行，因此会发生编译错误。

## 11.6 finally 块

获取某些类型资源的程序必须显式将其归还给系统，以避免所谓的资源泄漏。在 C 和 C++ 等编程语言中，最常见的资源泄漏类型是内存泄漏。Java 会对程序不再使用的内存执行自动垃圾回收，从而避免大多数内存泄漏。但是，其他类型的资源泄漏仍可能发生。例如，不再需要但未正确关闭的文件、数据库连接和网络连接可能无法供其他程序使用。

### 错误预防提示 11.3
一个微妙的问题是，Java 并未完全消除内存泄漏。Java 在对象不再有任何引用之前不会对其进行垃圾回收。因此，如果你错误地保留了对不再需要的对象的引用，就会发生内存泄漏。为帮助避免此问题，当引用类型变量不再需要时，请将其设置为 null。

finally 块（由 finally 关键字后跟花括号括起来的代码组成，有时称为 finally 子句）是可选的。如果存在，它放在最后一个 catch 块之后。如果没有 catch 块，finally 块紧跟在 try 块之后。

无论相应的 try 块中是否抛出异常，finally 块都会执行。如果 try 块通过使用 return、break 或 continue 语句退出，或者仅通过执行其右花括号退出，finally 块也会执行。如果应用程序通过从 try 块中调用方法 System.exit 而提前退出，finally 块将不会执行。我们在第 17 章中演示了此方法，它会立即终止应用程序。

由于 finally 块几乎总是执行，它通常包含资源释放代码。假设在 try 块中分配了一个资源。如果没有发生异常，则跳过 catch 块，控制流转到 finally 块，该块释放资源。控制流随后转到 finally 块之后的第一条语句。如果在 try 块中发生异常，则 try 块终止。如果程序在相应的某个 catch 块中捕获异常，则它会处理异常，然后 finally 块释放资源，控制流转到 finally 块之后的第一条语句。如果程序未捕获异常，finally 块仍会释放资源，并尝试在调用方法中捕获该异常。

### 错误预防提示 11.14
finally 块是释放在 try 块中获取的资源（例如打开的文件）的理想位置，这有助于消除资源泄漏。

### 性能提示 11.1
始终显式释放资源，并在资源不再需要的最早时机释放。这样可以尽早使资源可供重用，从而提高资源利用率。

如果 try 块中发生的异常无法由该 try 块的任何 catch 处理程序捕获，则程序会跳过 try 块的其余部分，控制流转到 finally 块。然后，程序将异常传递给下一个外层 try 块——通常在调用方法中——其中关联的 catch 块可能会捕获它。此过程可以通过多个 try 块层级发生。此外，异常也可能未被捕获。

如果 catch 块抛出异常，finally 块仍会执行。然后，异常被传递给下一个外层 try 块——同样，通常在调用方法中。

图 11.4 演示了即使在相应的 try 块中未抛出异常，finally 块也会执行。该程序包含静态方法 main（第 6–18 行）、throwException（第 21–44 行）和 doesNotThrowException（第 47–64 行）。方法 throwException 和 doesNotThrowException 被声明为 static，因此 main 可以直接调用它们，而无需实例化 UsingExceptions 对象。

```
// Fig. 11.4: UsingExceptions.java
// try...catch...finally exception handling mechanism.

public class UsingExceptions
{
   public static void main( String[] args )
   {
      try
      {
         throwException(); // call method throwException
      } // end try
      catch ( Exception exception ) // exception thrown by throwException
      {
         System.err.println( "Exception handled in main" );
      } // end catch
   } // end main

   // demonstrate try...catch...finally
   public static void throwException() throws Exception
   {
      try // throw an exception and immediately catch it
      {
         System.out.println( "Method throwException" );
         throw new Exception(); // generate exception
      } // end try
      catch ( Exception exception ) // catch exception thrown in try
      {
         System.err.println(
         "Exception handled in method throwException" );
         throw exception; // rethrow for further processing
      } // code here would not be reached; would cause compilation errors
      finally // executes regardless of what occurs in try...catch
      {
         System.err.println( "Finally executed in throwException" );
      } // end finally
      // code here would not be reached; would cause compilation errors
   } // end method throwException

   // demonstrate finally when no exception occurs
   public static void doesNotThrowException()
   {
      try // try block does not throw an exception
      {
         System.out.println( "Method doesNotThrowException" );
      } // end try
      catch ( Exception exception ) // does not execute
      {
         System.err.println( exception );
      } // end catch
      finally // executes regardless of what occurs in try...catch
      {
         System.err.println(
         "Finally executed in doesNotThrowException" );
      } // end finally
      System.out.println( "End of method doesNotThrowException" );
   } // end method doesNotThrowException
} // end class UsingExceptions
```

方法 throwException
在方法 throwException 中处理异常
在 throwException 中执行了 finally
在 main 中处理异常
方法 doesNotThrowException
在 doesNotThrowException 中执行了 finally
方法 doesNotThrowException 结束

System.out 和 System.err 是流——字节序列。System.out（称为标准输出流）显示程序的输出，而 System.err（称为标准错误流）显示程序的错误。这些流的输出可以重定向（即发送到命令提示符以外的位置，例如文件）。使用两个不同的流使您可以轻松将错误消息与其他输出分开。例如，System.err 的数据输出可以发送到日志文件，而 System.out 的数据输出可以显示在屏幕上。为简单起见，本章不会重定向 System.err 的输出，而是将此类消息显示到命令提示符。您将在第 17 章中了解有关流的更多信息。

### 使用 throw 语句抛出异常
方法 main（图 11.4）开始执行，进入其 try 块并立即调用方法 throwException（第 10 行）。方法 throwException 抛出一个 Exception。第 26 行的语句称为 throw 语句——它被执行以指示发生了异常。迄今为止，您只捕获了由调用的方法抛出的异常。您可以使用 throw 语句自行抛出异常。与 Java API 方法抛出的异常一样，这向客户端应用程序指示发生了错误。throw 语句指定要抛出的对象。throw 的操作数可以是任何从类 Throwable 派生的类。

### 软件工程观察 11.7
在任何 Throwable 对象上调用 toString 时，其生成的字符串包括传递给构造函数的描述字符串，或者如果未提供字符串，则仅为类名。

### 软件工程观察 11.8
可以抛出不包含所发生问题信息的对象。在这种情况下，仅知道发生了特定类型的异常可能为处理程序提供足够信息以正确处理问题。

### 软件工程观察 11.9
可以从构造函数中抛出异常。当在构造函数中检测到错误时，应抛出异常以避免创建格式不正确的对象。

## 重新抛出异常

图 11.4 第 32 行重新抛出异常。当 catch 块在接收到异常后，决定无法处理该异常或只能部分处理它时，就会重新抛出异常。重新抛出异常会将异常处理（或其中一部分）推迟到与外层 try 语句关联的另一个 catch 块。重新抛出异常是通过使用 throw 关键字，后跟刚刚捕获的异常对象的引用来完成的。不能从 finally 块重新抛出异常，因为 catch 块中的异常参数（局部变量）不再存在。

当发生重新抛出时，下一个封闭的 try 块会检测到重新抛出的异常，并且该 try 块的 catch 块会尝试处理它。在这种情况下，下一个封闭的 try 块位于方法 main 的第 8–11 行。然而，在重新抛出的异常被处理之前，finally 块（第 37–40 行）会执行。然后，方法 main 在 try 块中检测到重新抛出的异常，并在 catch 块（第 12–15 行）中处理它。

