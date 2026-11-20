

## 11.9 声明新异常类型

大多数 Java 程序员使用 Java API、第三方供应商和免费可用的类库（通常可从 Internet 下载）中的现有类来构建 Java 应用程序。这些类的方法通常在出现问题时被声明为抛出适当的异常。你编写代码来处理这些现有异常，以使你的程序更加健壮。

如果你构建其他程序员将使用的类，通常适合声明你自己的异常类，这些异常类针对另一位程序员使用你的可重用类时可能出现的问题。

### 新异常类型必须扩展现有异常类型

新异常类必须扩展现有异常类，以确保该类可以与异常处理机制一起使用。异常类与其他任何类一样；但是，典型的新异常类除了四个构造函数外不包含任何成员：

- 一个不接受参数并将默认错误消息 String 传递给超类构造函数的构造函数
- 一个接收自定义错误消息作为 String 并将其传递给超类构造函数的构造函数
- 一个接收自定义错误消息作为 String 和一个 Throwable（用于异常链）并将两者都传递给超类构造函数的构造函数
- 一个接收 Throwable（用于异常链）并将其传递给超类构造函数的构造函数。

**Good Programming Practice 11.2**
将每种严重的运行时故障类型与适当命名的 Exception 类关联起来，可以提高程序的清晰度。

**Software Engineering Observation 11.15**
大多数程序员不需要声明自己的异常类。在定义自己的异常类之前，请研究 Java API 中现有的异常类，并尝试选择一个已经存在的类。如果没有合适的现有类，请尝试扩展相关的异常类。例如，如果你正在创建一个新类来表示方法尝试除以零的情况，你可能会扩展类 ArithmeticException，因为除以零发生在算术运算期间。如果现有类不适合作为你的新异常类的超类，请决定你的新类应该是受检异常类还是未受检异常类。如果客户端被要求处理异常，则新异常类应该是受检异常（即，扩展 Exception 但不扩展 RuntimeException）。客户端应用程序应该能够合理地从这种异常中恢复。如果客户端代码应该能够忽略异常（即，异常是未受检的），则新异常类应该扩展 RuntimeException。

**Good Programming Practice 11.3**
按照惯例，所有异常类名都应以单词 Exception 结尾。

## 11.10 前置条件和后置条件

程序员花费大量时间来维护和调试代码。为了便于这些任务并改善整体设计，你可以指定方法执行前后的预期状态。这些状态分别称为前置条件和后置条件。

### 前置条件

当方法被调用时，前置条件必须为真。前置条件描述了方法参数的约束以及方法对程序在开始执行前当前状态的任何其他预期。如果前置条件未满足，则方法的行为是未定义的——它可能抛出异常、使用非法值继续执行或尝试从错误中恢复。如果前置条件不满足，你不应期望一致的行为。

### 后置条件

当方法成功返回后，后置条件为真。后置条件描述了返回值的约束以及方法可能具有的任何其他副作用。在定义方法时，你应该记录所有后置条件，以便其他人在调用你的方法时知道预期结果，并且你应该确保如果前置条件确实满足，你的方法遵守所有后置条件。

### 当前置条件或后置条件未满足时抛出异常

当前置条件或后置条件未满足时，方法通常会抛出异常。例如，检查 String 方法 charAt，它有一个 int 参数——String 中的索引。作为前置条件，方法 charAt 假设 index 大于或等于零且小于 String 的长度。如果满足前置条件，后置条件指出该方法将返回参数 index 指定的 String 中的位置上的字符。否则，该方法抛出 IndexOutOfBoundsException。我们相信，只要满足前置条件，方法 charAt 就满足其后置条件。我们无需关心该方法实际如何检索索引处的字符的细节。

通常，方法的前置条件和后置条件作为其规范的一部分来描述。在设计自己的方法时，你通常会在方法声明之前的注释中说明前置条件和后置条件。

## 11.11 断言

在实现和调试类时，有时有必要说明在方法的特定点上应该为真的条件。这些条件称为断言，通过在开发过程中捕获潜在错误和识别可能的逻辑错误，有助于确保程序的有效性。前置条件和后置条件是两种断言。前置条件是关于方法调用时程序状态的断言，后置条件是关于方法完成后程序状态的断言。

虽然断言可以作为注释来指导你在程序开发过程中，但 Java 包含两种版本的 assert 语句，用于以编程方式验证断言。assert 语句评估一个布尔表达式，如果为假，则抛出 AssertionError（Error 的子类）。assert 语句的第一种形式是

```
assert expression;
```

如果 expression 为假，则抛出 AssertionError。第二种形式是

```
assert expression1 : expression2;
```

它评估 expression1，如果 expression1 为假，则以 expression2 作为错误消息抛出 AssertionError。

你可以使用断言以编程方式实现前置条件和后置条件，或验证任何其他有助于确保代码正确运行的中间状态。图 11.8 演示了 assert 语句。第 9 行提示用户输入 0 到 10 之间的数字，然后第 10 行读取该数字。第 13 行确定用户输入的数字是否在有效范围内。如果数字超出范围，assert 语句报告错误；否则，程序正常继续。

```
1 // Fig. 11.8: AssertTest.java
2 // Checking with assert that a value is within range
3 import java.util.Scanner;
4
5 public class AssertTest {
6    public static void main(String[] args) {
7       Scanner input = new Scanner(System.in);
8
9       System.out.print("Enter a number between 0 and 10: ");
10      int number = input.nextInt();
11
12      // assert that the value is >= 0 and <= 10
13      assert (number >= 0 && number <= 10) : "bad number: " + number;
14
15      System.out.printf("You entered %d\n", number);
16   }
17 }
```

```
Enter a number between 0 and 10: 5
You entered 5
```

```
Enter a number between 0 and 10: 50
Exception in thread "main" java.lang.AssertionError: bad number: 50
at AssertTest.main(AssertTest.java:13)
```

图 11.8 | 使用 assert 检查值是否在范围内。

你主要使用断言来调试应用程序并识别逻辑错误。执行程序时必须显式启用断言，因为它们会降低性能，并且对程序用户来说是不必要的。为此，请使用 java 命令的 -ea 命令行选项，如下所示

```
java -ea AssertTest
```

**Software Engineering Observation 11.16**
用户不应遇到 AssertionErrors——这些断言错误应仅在程序开发期间使用。出于这个原因，你不应捕获 AssertionErrors。相反，允许程序终止，以便你可以看到错误消息，然后定位并修复问题的根源。你不应在生产代码中使用 assert 来指示运行时问题（如我们在图 11.8 中为演示目的所做的那样）——为此目的使用异常机制。

## 11.12 try-with-resources：自动资源释放

通常，资源释放代码应放在 finally 块中，以确保无论在相应的 try 块中使用资源时是否发生异常，都会释放资源。一种替代表示法——try-with-resources 语句——简化了编写获取一个或多个资源、在 try 块中使用它们并在相应的 finally 块中释放它们的代码。例如，文件处理应用程序可以使用 try-with-resources 语句来处理文件，以确保在不再需要文件时正确关闭它——我们将在第 15 章中演示这一点。每个资源必须是实现 AutoCloseable 接口的类的对象，因此提供 close 方法。

try-with-resources 语句的一般形式是

```
try (ClassName theObject = new ClassName()) {
   // use theObject here, then release its resources at
   // the end of the try block
}
catch (Exception e) {
   // catch exceptions that occur while using the resource
}
```

其中 ClassName 是实现 AutoCloseable 的类。此代码创建一个 ClassName 对象，在 try 块中使用它，然后在 try 块结束时调用其 close 方法——或者，如果发生异常，则在 catch 块结束时调用——然后释放对象的资源。你可以在 try 后面的括号中通过分号 (;) 分隔来创建多个 AutoCloseable 对象。你将在第 15 章和第 24 章中看到 try-with-resources 语句的示例。

### Java SE 9：try-with-resources 可以使用实际上是 final 的变量

Java SE 8 引入了实际上是 final 的局部变量。如果编译器可以推断变量在声明后实际上是 final 的，因为其封闭方法在变量声明和初始化后从不修改该变量，则该变量实际上是 final 的。此类变量经常与 lambda 一起使用（第 17 章，Lambda 和流）。

从 Java SE 9 开始，你可以创建一个 AutoCloseable 对象并将其分配给显式声明为 final 或实际上是 final 的局部变量。然后，你可以在 try-with-resources 语句中使用它，该语句在 try 块结束时释放对象的资源。

