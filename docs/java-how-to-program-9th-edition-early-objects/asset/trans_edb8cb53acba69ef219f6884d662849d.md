

## Section 11.5 Java Exception Hierarchy

- 所有 Java 异常类都直接或间接继承自类 Exception。
- 程序员可以使用自己的异常类扩展 Java 异常层次结构。
- 类 Throwable 是类 Exception 的超类，因此也是所有异常的超类。只有 Throwable 对象可以与异常处理机制一起使用。
- 类 Throwable（第 447 页）有两个子类：Exception 和 Error。
- 类 Exception 及其子类表示可能在 Java 程序中发生并被应用程序捕获的问题。
- 类 Error 及其子类表示可能在 Java 运行时系统中发生的问题。错误很少发生，通常不应由应用程序捕获。
- Java 将异常分为两类（第 448 页）：受检异常和未受检异常。
- Java 编译器不会检查未受检异常是否被捕获或声明。未受检异常通常可以通过正确的编码来防止。
- RuntimeException 的子类表示未受检异常。所有从类 Exception 继承但不从 RuntimeException（第 448 页）继承的异常类型都是受检异常。
- 如果编写 catch 块来捕获超类类型的异常对象，它也可以捕获该类所有子类的对象。这允许对相关异常进行多态处理。

## Section 11.6 finally block

- 获取某些类型资源的程序必须将其归还给系统，以避免所谓的资源泄漏（第 450 页）。资源释放代码通常放在 finally 块中（第 450 页）。
- finally 块是可选的。如果存在，它放在最后一个 catch 块之后。
- 无论在相应的 try 块或其任何相应的 catch 块中是否抛出异常，finally 块都将执行。
- 如果该 try 块的任何关联 catch 处理程序都无法捕获异常，控制将转到 finally 块。然后异常将传递给下一个外层 try 块。
- 如果 catch 块抛出异常，finally 块仍然会执行。然后异常将传递给下一个外层 try 块。
- throw 语句（第 453 页）可以抛出任何 Throwable 对象。
- 当 catch 块在接收到异常后决定无法处理该异常或只能部分处理该异常时，异常会被重新抛出（第 453 页）。重新抛出异常会将异常处理（或其部分）推迟到另一个 catch 块。
- 当发生重新抛出时，下一个封闭的 try 块会检测到重新抛出的异常，并且该 try 块的栈块会尝试处理它。

## Section 11.7 Stack Unwinding and Obtaining Information from an Exception Object

- 当在特定作用域中抛出但未捕获异常时，方法调用栈会被展开，并尝试在下一个外层 try 语句中捕获异常。
- 类 Throwable 提供 printStackTrace 方法来打印方法调用栈。这在测试和调试中通常很有帮助。
- 类 Throwable 还提供 getStackTrace 方法来获取与 printStackTrace（第 456 页）打印的相同堆栈跟踪信息。
- 类 Throwable 的 getMessage 方法（第 456 页）返回存储在异常中的描述字符串。
- 方法 getStackTrace（第 456 页）将堆栈跟踪信息作为 StackTraceElement 对象的数组获取。每个 StackTraceElement 表示方法调用栈上的一个方法调用。
- StackTraceElement 方法（第 457 页）getClassName、getFileName、getLineNumber 和 getMethodName 分别获取类名、文件名、行号和方法名。

## Section 11.8 Chained Exceptions

- 链式异常（第 457 页）使异常对象能够维护完整的堆栈跟踪信息，包括导致当前异常的先前异常的信息。

## Section 11.9 Declaring New Exception Types

- 新异常类必须扩展现有异常类，以确保该类可以与异常处理机制一起使用。

## Section 11.10 Preconditions and Postconditions

- 方法的前置条件（第 460 页）在调用方法时必须为真。
- 方法的后置条件（第 460 页）在方法成功返回后为真。
- 在设计自己的方法时，应在方法声明前的注释中说明前置条件和后置条件。

## Section 11.11 Assertions

- 断言（第 461 页）有助于捕获潜在错误并识别可能的逻辑错误。
- assert 语句（第 461 页）允许以编程方式验证断言。
- 要在运行时启用断言，请在运行 Java 命令时使用 -ea 开关。

## Section 11.12 Multi-catch: Handling Multiple Exceptions in One catch

- Java SE 7 的多捕获（第 462 页）使您能够在单个 catch 处理程序中捕获多个异常类型，并对每种异常类型执行相同的任务。多捕获的语法为：

```
catch ( Type1 | Type2 | Type3 e )
```

- 每个异常类型之间用竖线（|）分隔。

## Section 11.13 try-with-resources: Automatic Resource Deallocation

- try-with-resources 语句（第 463 页）简化了编写获取资源、在 try 块中使用它并在相应的 finally 块中释放资源的代码。相反，您在 try 关键字后的括号中分配资源并在 try 块中使用资源；然后该语句在 try 块结束时隐式调用资源的 close 方法。
- 每个资源必须是实现 AutoCloseable 接口（第 463 页）的类的对象——这样的类有一个 close 方法。
- 您可以通过分号（;）分隔多个资源，在 try 后的括号中分配多个资源。

## Self-Review Exercises

- 11.1 列出五个常见的异常示例。
- 11.2 说明几个原因，说明为什么不应将异常处理技术用于常规程序控制。
- 11.3 为什么异常特别适合处理由 Java API 中类的方法产生的错误？
- 11.4 什么是“资源泄漏”？
- 11.5 如果 try 块中未抛出异常，当 try 块执行完成时，控制将转到哪里？
- 11.6 说明使用 catch( Exception exceptionName ) 的一个关键优势。
- 11.7 常规应用程序应该捕获 Error 对象吗？解释。
- 11.8 如果没有 catch 处理程序与抛出对象的类型匹配，会发生什么？
- 11.9 如果多个 catch 块与抛出对象的类型匹配，会发生什么？
- 11.10 程序员为什么要在 catch 块中指定超类类型作为类型？
- 11.11 使用 finally 块的关键原因是什么？
- 11.12 当 catch 块抛出异常时会发生什么？
- 11.13 语句 throw exceptionReference 在 catch 块中做什么？
- 11.14 当该块抛出异常时，try 块中的局部引用会发生什么？

## Answers to Self-Review Exercises

- 11.1 内存耗尽、数组索引越界、算术溢出、除以零、无效方法参数。
- 11.2 (a) 异常处理旨在处理不常发生且通常导致程序终止的情况，而不是时常发生的情况。(b) 使用常规控制结构的控制流通常比使用异常更清晰、更高效。(c) 额外的异常可能会妨碍真正的错误类型异常。跟踪更多数量的异常情况会变得更加困难。
- 11.3 Java API 中类的方法不太可能执行满足所有用户独特需求的错误处理。
- 11.4 当执行中的程序在不再需要资源时未能正确释放该资源时，就会发生“资源泄漏”。
- 11.5 该 try 语句的 catch 块将被跳过，程序在最后一个 catch 块之后恢复执行。如果存在 finally 块，则先执行它；然后程序在 finally 块之后恢复执行。
- 11.6 形式 catch( Exception exceptionName ) 捕获 try 块中抛出的任何类型的异常。一个优势是没有抛出的异常可以漏网而不被捕获。然后您可以决定处理异常或可能重新抛出它。
- 11.7 错误通常是底层 Java 系统的严重问题；大多数程序不希望捕获 Errors，因为它们无法从中恢复。
- 11.8 这会导致在下一个封闭的 try 语句中继续查找匹配项。如果存在 finally 块，它将在异常转到下一个封闭的 try 语句之前执行。如果没有具有匹配 catch 块的封闭 try 语句且异常已声明（或未受检），则会打印堆栈跟踪并当前线程提前终止。如果异常是受检异常，但未被捕获或声明，则会发生编译错误。
- 11.9 try 块之后的第一个匹配的 catch 块将被执行。
- 11.10 这使程序能够捕获相关类型的异常并以统一的方式处理它们。但是，单独处理子类类型以进行更精确的异常处理通常很有用。
- 11.11 finally 块是释放资源以防止资源泄漏的首选方式。
- 11.12 首先，如果存在 finally 块，控制将传递给它。然后异常将由封闭 try 块（如果存在）关联的 catch 块（如果存在）处理。
- 11.13 它在当前 try 语句的 finally 块执行后，将异常重新抛出以供封闭 try 语句的异常处理程序处理。

