

大于等于零且小于 String 的长度。如果满足前置条件，后置条件说明该方法将返回参数 index 指定的 String 中的位置处的字符。否则，该方法抛出 IndexOutOfBoundsException。我们信任方法 charAt 满足其后置条件，前提是我们满足前置条件。我们无需关心该方法实际如何检索索引处的字符的细节。

通常，方法的前置条件和后置条件作为其规范的一部分进行描述。在设计自己的方法时，应在方法声明之前的注释中说明前置条件和后置条件。

## 11.11 断言

在实现和调试类时，有时有必要说明在方法的特定点应该为真的条件。这些条件称为断言，通过在开发过程中捕获潜在错误并识别可能的逻辑错误，帮助确保程序的有效性。前置条件和后置条件是两种断言。前置条件是关于方法被调用时方法状态的断言，后置条件是关于方法执行完毕后程序状态的断言。

虽然可以将断言作为注释来指导程序开发，但 Java 包含两种版本的 assert 语句，用于以编程方式验证断言。assert 语句求值一个布尔表达式，如果为 false，则抛出 AssertionError（Error 的子类）。assert 语句的第一种形式是

```
assert expression;
```

如果 expression 为 false，则抛出 AssertionError。第二种形式是

```
assert expression1 : expression2;
```

它求值 expression1，如果 expression1 为 false，则以 expression2 作为错误消息抛出 AssertionError。

你可以使用断言以编程方式实现前置条件和后置条件，或验证任何其他有助于确保代码正确运行的中间状态。图 11.7 演示了 assert 语句。第 11 行提示用户输入 0 到 10 之间的数字，然后第 12 行读取该数字。第 15 行确定用户输入的数字是否在有效范围内。如果数字超出范围，assert 语句报告错误；否则，程序正常继续。

```
// Fig. 11.7: AssertTest.java
// Checking with assert that a value is within range
import java.util.Scanner;

public class AssertTest
{
   public static void main( String[] args )
   {
      Scanner input = new Scanner( System.in );
      System.out.print( "Enter a number between 0 and 10: " );
      int number = input.nextInt();
      // assert that the value is >= 0 and <= 10
      assert ( number >= 0 && number <= 10 ) : "bad number: " + number;
      System.out.printf( "You entered %d\n", number );
   } // end main
} // end class AssertTest
```

```
Enter a number between 0 and 10: 5
You entered 5
```

```
Enter a number between 0 and 10: 50
Exception in thread "main" java.lang.AssertionError: bad number: 50
at AssertTest.main(AssertTest.java:15)
```

图 11.7 | 使用 assert 检查值是否在范围内。（第 2 部分，共 2 部分。）

你主要使用断言来调试应用程序并识别逻辑错误。执行程序时必须显式启用断言，因为它们会降低性能且对程序用户来说是不必要的。为此，请使用 Java 命令的 –ea 命令行选项，如

```
java -ea AssertTest
```

编写良好的程序在正常执行时，用户不应遇到任何 AssertionError。此类错误应仅指示实现中的错误。因此，你绝不应该捕获 AssertionError。相反，你应该允许程序在发生错误时终止，以便你可以看到错误消息，然后定位并修复问题的根源。由于应用程序用户可以选择在运行时不启用断言，因此你不应在生产代码中使用 assert 来指示运行时问题——为此目的应使用异常机制。

## 11.12 (Java SE 7 新增) Multi-catch：在一个 catch 中处理多个异常

try 块后面跟随多个 catch 块以处理各种类型的异常，这种情况相对常见。如果多个 catch 块的主体相同，可以使用 Java SE 7 的新 multi-catch 功能在单个 catch 处理程序中捕获这些异常类型并执行相同任务。multi-catch 的语法是：

```
catch ( Type1 | Type2 | Type3 e )
```

每个异常类型之间用竖线 (|) 分隔。前面的代码行指示可以在异常处理程序中捕获指定类型之一（或这些类型的任何子类）。multi-catch 中可以指定任意数量的 Throwable 类型。

## 11.13 (Java SE 7 新增) try-with-resources：自动资源释放

通常，资源释放代码应放在 finally 块中，以确保无论在相应的 try 块中使用资源时是否发生异常，都会释放资源。一种替代表示法——try-with-resources 语句（Java SE 7 新增）——简化了获取一个或多个资源、在 try 块中使用它们并在相应的 finally 块中释放它们的代码编写。例如，文件处理应用程序（第 17 章）可以使用 try-with-resources 语句处理文件，以确保在不再需要文件时正确关闭文件。每个资源必须是实现 AutoCloseable 接口的类的对象——这样的类有一个 close 方法。try-with-resources 语句的一般形式是

```java
try ( ClassName theObject = new ClassName() )
{
   // use theObject here
}
catch ( Exception e )
{
   // catch exceptions that occur while using the resource
}
```

其中 ClassName 是实现 AutoCloseable 接口的类。此代码创建 ClassName 类型的对象并在 try 块中使用它，然后调用其 close 方法来释放对象使用的任何资源。try-with-resources 语句在 try 块结束时隐式调用 theObject 的 close 方法。你可以在 try 后面的括号中通过分号 (;) 分隔来分配多个资源。

## 11.14 小结

在本章中，你学习了如何使用异常处理来处理错误。你了解到异常处理使你能够从程序执行的“主线”中删除错误处理代码。我们展示了如何使用 try 块来封装可能抛出异常的代码，以及如何使用 catch 块来处理可能出现的异常。你了解了异常处理的终止模型，该模型规定在异常被处理后，程序控制不会返回到抛出点。我们讨论了受检异常与非受检异常，以及如何使用 throws 子句指定方法可能抛出的异常。你学习了如何使用 finally 块来释放资源，无论是否发生异常。你还学习了如何抛出和重新抛出异常。我们展示了如何使用 printStackTrace、getStackTrace 和 getMessage 方法获取有关异常的信息。接下来，我们介绍了链式异常，它允许你用新异常信息包装原始异常信息。然后，我们展示了如何创建自己的异常类。我们介绍了前置条件和后置条件，以帮助使用你方法的程序员理解在调用方法和方法返回时分别必须为真的条件。当前置条件和后置条件未满足时，方法通常会抛出异常。我们讨论了 assert 语句及其如何帮助你调试程序。特别是，assert 可用于确保满足前置条件和后置条件。最后，我们介绍了 Java SE 7 的新异常处理特性，包括用于在同一 catch 处理程序中处理多种异常类型的 multi-catch 以及用于在 try 块中使用资源后自动释放资源的 try-with-resources 语句。在下一章中，我们将开始关于使用 UML 进行面向对象设计的两章可选案例研究的第一部分。

## 摘要

### 第 11.1 节 简介
- 异常是程序执行期间发生的问题的指示。
- 异常处理使程序员能够创建可以解决异常的应用程序。

### 第 11.2 节 示例：不使用异常处理的除以零
- 当方法检测到问题且无法处理时，会抛出异常（p. 440）。
- 异常的堆栈跟踪（p. 441）在消息中包含异常名称，该消息指示发生的问题以及异常发生时的完整方法调用堆栈。
- 程序中发生异常的点称为抛出点（p. 441）。

### 第 11.3 节 示例：处理 ArithmeticExceptions 和 InputMismatchExceptions
- try 块（p. 444）封装可能抛出异常的代码以及如果发生该异常不应执行的代码。
- 异常可能通过 try 块中明确提到的代码、对其他方法的调用，甚至通过 try 块中的代码发起的深层嵌套方法调用而浮现。
- catch 块（p. 444）以关键字 catch 和异常参数开头，后跟处理异常的代码块。当 try 块检测到异常时，此代码会执行。
- 未捕获的异常是指没有匹配的 catch 块的异常。
- 未捕获的异常（p. 445）会导致程序提前终止，如果该程序只包含一个线程。否则，只有发生异常的线程会终止。程序的其余部分将继续运行，但可能会产生不良结果。
- 至少一个 catch 块或 finally 块（p. 444）必须紧跟在 try 块之后。
- catch 块在括号中指定一个异常参数，用于标识要处理的异常类型。参数的名称使 catch 块能够与捕获的异常对象进行交互。
- 如果在 try 块中发生异常，try 块会立即终止，程序控制权转移到第一个参数类型与抛出异常类型匹配的 catch 块。
- 异常被处理后，程序控制权不会返回到抛出点，因为 try 块已过期。这称为异常处理的终止模型（p. 445）。
- 如果发生异常时有多个匹配的 catch 块，则只执行第一个。
- throws 子句（p. 446）指定方法可能抛出的异常的逗号分隔列表，出现在方法参数列表之后和方法体之前。

### 第 11.4 节 何时使用异常处理
- 异常处理处理同步错误（p. 447），这些错误发生在语句执行时。
- 异常处理并非设计用于处理与异步事件相关的问题（p. 447），这些事件与程序的控制流并行且独立发生。

