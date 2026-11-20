

```java
try
{
    System.out.print("Line 4: Enter the " +
    "dividend: "); //Line 4
    dividend = console.nextInt(); //Line 5
    System.out.println(); //Line 6

    System.out.print("Line 7: Enter the " +
    "divisor: "); //Line 7
    divisor = console.nextInt(); //Line 8
    System.out.println(); //Line 9

    quotient = dividend / divisor; //Line 10
    System.out.println("Line 11: Quotient = "
    + quotient); //Line 11
}
catch (ArithmeticException aeRef) //Line 12
{
    System.out.println("Line 13: Exception "
    + aeRef.toString()); //Line 13
}
catch (InputMismatchException imeRef) //Line 14
{
    System.out.println("Line 15: Exception "
    + imeRef.toString()); //Line 15
}
}
```

示例运行：（在这些示例运行中，用户输入处有阴影。）

### 示例运行 1：

第 4 行：请输入被除数：45
第 7 行：请输入除数：2
第 11 行：商 = 22

### 示例运行 2：

第 4 行：请输入被除数：18
第 7 行：请输入除数：0
第 13 行：异常 java.lang.ArithmeticException：除以零

### 示例运行 3：

第 4 行：请输入被除数：2753
第 7 行：请输入除数：2f1
第 15 行：异常 java.util.InputMismatchException

本程序的工作原理如下：main 方法从第 1 行开始。第 2 行的语句声明 int 变量 dividend、divisor 和 quotient。try 块从第 3 行开始。第 4 行的语句提示用户输入被除数的值；第 5 行的语句将此数字存储在变量 dividend 中。第 7 行的语句提示用户输入除数的值，第 8 行的语句将此数字存储在变量 divisor 中。第 10 行的语句用 dividend 的值除以 divisor 的值，并将结果存储在 quotient 中。第 11 行的语句输出 quotient 的值。

第一个 catch 块从第 12 行开始，用于捕获 ArithmeticException。下一个 catch 块从第 14 行开始，用于捕获 InputMismatchException。

在示例运行 1 中，程序未抛出任何异常，因为用户输入了有效数据。

在示例运行 2 中，输入的除数值为 0。因此，当 dividend 被 divisor 除时，第 10 行的语句抛出 ArithmeticException，该异常由从第 12 行开始的 catch 块捕获。第 13 行的语句输出相应的消息。

在示例运行 3 中，第 8 行为变量 divisor 输入的值包含字母 f，这是一个非数字字符。由于该值无法转换为整数，第 8 行的语句抛出 InputMismatchException。请注意，InputMismatchException 是由类 Scanner 的方法 nextInt 抛出的。从第 14 行开始的 catch 块捕获此异常，第 15 行的语句输出相应的消息。

再次考虑示例运行 3。在此示例运行中，除数的输入为 2f1，这当然是无效的。当表达式：

```
console.nextInt()
```

在第 8 行执行时，它会抛出 InputMismatchException，因为输入 2f1 无法表示为整数。请注意，由于 2f1 无法表示为整数，它仍然作为输入流中的下一个标记。也就是说，如果输入标记无效，则方法 nextInt 不会从输入流中删除该输入标记。要捕获此无效输入并将其打印，您可以在 catch 块（第 14 行）中将其读取为字符串，然后输出该字符串。具体来说，如果您将从第 14 行开始的 catch 块替换为以下 catch 块：

```
catch (InputMismatchException imeRef)    //Line 14
{
    String str;                           //Line 15

    str = console.next();                 //Line 16
    System.out.println("Line 17: Exception " 
        + imeRef.toString()               
        + " " + str );                    //Line 17
}
```

并使用与示例运行 3 相同的输入重新运行程序，则此示例运行为：

### 示例运行 3（使用修改后的 catch 块）：

```
Line 4: Enter the dividend: 2753
Line 7: Enter the divisor: 2f1
Line 17: Exception java.util.InputMismatchException 2f1
```

修改后的程序名为 ExceptionExample3A.java，可在 www.cengagebrain.com 的附加学生文件中找到。

如所述，当程序中发生异常时，程序会抛出特定异常类的对象。示例 11-3 说明了如何处理算术异常和输入不匹配异常。我们还指出，类 Exception（直接或间接）成为异常类的超类。由于 Java 提供了许多用于处理异常的类，在给出更多异常处理示例之前，接下来的几个部分将更详细地描述 Java 异常类的层次结构以及一些异常类。

## Java 异常层次结构

在前面的部分中，您学习了在程序中处理异常的方法。第 8 章讨论了如何创建自己的类。您设计的每个类都可能导致异常。Java 通过提供多个异常类，为异常处理提供了广泛支持。Java 还允许用户创建和实现自己的异常类，以处理 Java 异常类未涵盖的异常。本节讨论 Java 提供的异常类。

类 Throwable 派生自类 Object，是类 Exception 的超类，如图 11-1 所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_770_0.png)

图 11-1 Java 异常层次结构

类 Throwable 包含各种构造方法和方法，其中一些在表 11-1 中描述。

### 表 11-1 类 Throwable 的构造方法和方法

| 方法签名 | 描述 |
|---|---|
| `public Throwable()` | //默认构造方法 //创建消息字符串为空的 Throwable 实例 |
| `public Throwable(String strMessage)` | //带参数的构造方法 //创建带有由参数 strMessage 指定的消息字符串的 Throwable 实例 |
| `public String getMessage()` | //返回对象中存储的详细消息 |
| `public void printStackTrace()` | //打印堆栈跟踪的方法，显示发生异常时的方法调用序列 |
| `public void printStackTrace(PrintWriter stream)` | //打印堆栈跟踪的方法，显示发生异常时的方法调用序列。输出发送到由参数 stream 指定的方法。 |
| `public String toString()` | //返回 Throwable 对象的字符串表示 |

方法 getMessage、printStackTrace 和 toString 是公有的，并由类 Throwable 的子类继承。

类 Exception 及其子类（其中一些在图 11-2 至 11-4 中显示）旨在捕获程序执行期间应捕获和处理的异常，从而使程序更加健壮。接下来的部分将讨论如何使用类 Exception 及其子类来处理各种类型的异常，以及如何创建自己的异常类。

![](img/385f0ac1812333f7bf8ea10e955cbe13_772_0.png)

图 11-2 来自包 java.lang 的类 Exception 及其一些子类

![](img/385f0ac1812333f7bf8ea10e955cbe13_772_1.png)

图 11-3 来自包 java.util 的类 Exception 及其一些子类。（注意，类 RuntimeException 在包 java.lang 中）

![](img/385f0ac1812333f7bf8ea10e955cbe13_773_0.png)

图 11-4 来自包 java.io 的类 IOException 及其一些子类

## Java 的异常类

类 Exception 是用于处理异常的类的超类。存在各种类型的异常，例如 I/O 异常、输入不匹配异常、数字格式异常、文件未找到异常和数组索引越界异常。Java 将这些异常分类为单独的类。这些预定义的异常类包含在各种包中。类 Exception 包含在包 java.lang 中。用于处理 I/O 异常（例如文件未找到异常）的类包含在包 java.io 中。同样，用于处理数字格式异常和算术异常（例如除以零）的类包含在包 java.lang 中。通常，异常类被放置在包含抛出这些异常的方法的包中。

类 Exception 非常简单。它只包含两个构造方法，如表 11-2 所示。

