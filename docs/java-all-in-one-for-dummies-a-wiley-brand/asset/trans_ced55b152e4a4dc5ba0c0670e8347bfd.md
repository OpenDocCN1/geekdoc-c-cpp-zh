

catch (Exception e)
{
    // statements that process all other exception types
}

在此示例中，假设 try 块中的代码可能会抛出 InputMismatchException、IOException，以及可能的其他一些未预料的异常类型。这里的三个 catch 块分别处理这些可能性。

![](img/a7a3ea72276c112c1453bb006c12f3e8_233_0.png)

当在 try 语句中编写多个 catch 块时，始终先列出更具体的异常。如果包含用于捕获 Exception 的 catch 块，请将其列在最后。

## 显示异常消息

在大多数情况下，try 语句的 catch 块根本不会对传递给它的异常对象做任何处理。不过，您可能偶尔想显示一条错误消息；异常对象有一些偶尔很有用的有趣方法。这些方法在表 8-1 中列出。

| 方法 | 描述 |
| :--- | :--- |
| String getMessage() | 用文本消息描述错误。 |
| void printStackTrace() | 将堆栈跟踪打印到标准错误流。 |
| String toString() | 返回异常的描述。该描述包括异常类名，后跟冒号和 getMessage 消息。 |

以下示例展示了如何在 catch 块中打印异常的消息：

```
try
{
    int c = a / b;
}
catch (Exception e)
{
    System.out.println(e.getMessage());
}
```

如果 b 的值为 0，此代码会在控制台上显示文本 / by zero。您可以在 catch 子句中使用以下行来获得更有趣的输出：

```
e.printStackTrace(System.out);
```

## 使用 finally 块

finally 块是出现在语句中所有 catch 块之后的一个块。无论 try 块是否抛出异常或是否有任何 catch 块捕获异常，它都会执行。其目的是让您清理异常可能留下的任何混乱，例如打开的文件或数据库连接。

带有 finally 块的 try 语句的基本框架如下：

```
try
{
   statements that can throw exceptions
}
catch (exception-type identifier)
{
   statements executed when exception is thrown
}
finally
{
   statements that are executed whether or not
   exceptions occur
}
```

清单 8-3 展示了一个刻意但有用的示例，演示了如何使用 finally 子句。在此示例中，名为 divideTheseNumbers 的方法尝试除两次数字。如果第一次除法失败（由于除以零异常），它会再次尝试除法。完全不合理，我知道。但很执着，就像个青少年。

### 清单 8-3：使用 finally 子句的程序

```
public class CrazyWithZeros
{
   public static void main(String[] args)
   {
      try
      {
         int answer = divideTheseNumbers(5, 0);   -->7
      }
      catch (Exception e)                          -->9
      {
         System.out.println("Tried twice, "
                              + "still didn't work!");
      }
   }
}

public static int divideTheseNumbers(int a, int b)
    throws Exception
{
    int c;
    try
    {
        c = a / b;                                  -->22
        System.out.println("It worked!");           -->23
    }
    catch (Exception e)
    {
        System.out.println("Didn't work the first time."); -->27
        c = a / b;                                  -->28
        System.out.println("It worked the second time!"); -->29
    }
    finally
    {
        System.out.println("Better clean up my mess."); -->33
        System.out.println("It worked after all!");     -->35
        return c;                                     -->36
    }
}
```

该程序的控制台输出如下：

```
Didn't work the first time.
Better clean up my mess.
Tried twice, still didn't work!
```

以下段落将逐步解释正在发生的事情：

- 7 main 方法调用 divideTheseNumbers 方法，传递 5 和 0 作为参数。您已经知道这个方法不会起作用。
- 9 catch 子句捕获第 7 行抛出的任何异常。
- 16 divideTheseNumbers 方法声明它抛出 Exception。
- 22 这一行是第一次尝试除数字。
- 23 如果第一次尝试成功，则执行这一行，并打印消息 "It worked!"。遗憾的是，除法抛出异常，因此这一行永远不会被执行。
- 27 相反，catch 子句捕获异常，并显示消息 "Didn't work the first time."。这是控制台输出的第一行。
- 28 divideTheseNumbers 方法执意再次尝试除同两个数字。这次，没有 try 语句来捕获错误。
- 29 但是，由于第二次除法抛出另一个异常，这一行永远不会被执行。因此您在控制台上看不到消息 "It worked the second time!"。（如果你看到了，那你就在 _《阴阳魔界》_ 的一集里。）

- 33 finally 子句中的此语句始终会执行，无论发生什么。控制台输出的第二行来自此处。

finally 子句执行后，`ArithmeticException` 会被抛回到调用方法，由第 9 行捕获。控制台输出的最后一行就来自此处。

- 35 如果除法成功，则在 `try` 块结束后执行这一行，您将在控制台上看到消息 "It worked after all."。

- 36 然后 `return` 语句将返回除法的结果。

## 处理受检异常

受检异常是 Java 设计师认为您的程序无论如何都必须处理的异常。每当您编写可能抛出受检异常的语句时，您的程序必须做以下两件事之一：

- 通过将语句放在带有针对该异常的 `catch` 块的 `try` 语句中来捕获异常。
- 在包含该语句的方法上指定 `throws` 子句，以指示您的方法不想处理异常，因此将异常传递上去。

这被称为 _捕获或抛出_ 规则。简而言之，任何包含可能抛出受检异常的语句的方法都必须承认它知道可能会抛出该异常。方法通过直接处理它或将异常传递给其调用者来做到这一点。

![](img/a7a3ea72276c112c1453bb006c12f3e8_236_0.png)

为了说明受检异常的用法，我不得不使用一些带有抛出此类异常的方法的类。到目前为止，我一直避免介绍抛出受检异常的类，因此以下说明使用一些您尚不熟悉的类。不必担心这些类的作用或工作原理。重点是了解如何处理它们抛出的受检异常。

### 查看 catch-or-throw 编译器错误

以下是使用名为 `FileInputStream` 的类的程序。要从此类创建对象，必须向构造函数传递一个包含计算机上现有文件的路径和名称的字符串。如果找不到文件，`FileInputStream` 会抛出一个 `FileNotFoundException`，您必须捕获或抛出它。此类位于 `java.io` 包中，因此任何使用它的程序都必须包含 `import java.io` 语句。

考虑以下程序：

```java
import java.io.*;
public class FileException1
{
   public static void main(String[] args)
   {
      openFile("C:\\test.txt");
   }
   public static void openFile(String name)
   {
      FileInputStream f = new FileInputStream(name);
   }
}
```

此程序无法编译。编译器发出以下错误消息：

```
unreported exception java.io.FileNotFoundException; must be caught or declared to be thrown
```

此消息只是意味着您必须处理 FileNotFoundException。

### 捕获 FileNotFoundException

处理 FileNotFoundException 的一种方法是使用普通 try 语句来捕获它：

```java
import java.io.*;
public class FileException2
{
   public static void main(String[] args)
   {
      openFile("C:\\test.txt");
   }
   public static void openFile(String name)
   {
      try
      {
         FileInputStream f =
            new FileInputStream(name);
      }
      catch (FileNotFoundException e)
      {
         System.out.println("File not found.");
      }
   }
}
```

