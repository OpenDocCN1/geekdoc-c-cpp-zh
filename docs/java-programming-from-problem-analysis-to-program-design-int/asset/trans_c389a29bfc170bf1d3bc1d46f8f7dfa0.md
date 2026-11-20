

方法 main 捕获抛出的对象。第 7 行的语句输出相应的消息。请注意，第 16 行语句的输出（示例运行的第二行）不输出字符串 getNumber，而第 7 行语句的输出（示例运行的第三行）会输出字符串 getNumber。这是因为第 17 行语句创建并抛出一个与第 12 行语句抛出的 InputMismatchException 对象不同的对象。第 12 行语句抛出的对象的消息字符串为 null；第 17 行语句抛出的对象包含消息字符串 "getNumber"。

示例 11-7 和 11-8 中的程序说明了方法如何重新抛出同一个异常对象，或者创建一个异常对象并抛出它，以供调用方法处理。此机制非常有用；它允许程序在一个位置处理所有异常，而不是将异常处理代码分散到整个程序中。

## 方法 printStackTrace

假设方法 A 调用方法 B，方法 B 调用方法 C，并且在方法 C 中发生异常。Java 会跟踪此方法调用序列。回顾一下，类 Exception 是类 Throwable 的子类。如表 11-1 所示，类 Throwable 包含公共方法 printStackTrace。由于方法 printStackTrace 是公共的，类 Throwable 的每个子类都继承此方法。当在方法中发生异常时，可以使用方法 printStackTrace 来确定方法调用的顺序以及异常在哪里被处理。

## 示例 11-9

此示例展示了如何使用方法 printStackTrace 来显示方法调用的顺序以及异常的处理情况。

```
import java.io.*;

public class PrintStackTraceExample1
{
   public static void main(String[] args)
   {
      try
      {
         methodA();
      }
      catch (Exception e)
      {
         System.out.println(e.toString() + " caught in main");
         e.printStackTrace();
      }
   }
}
```

```
public static void methodA() throws Exception
{
 methodB();
}

public static void methodB() throws Exception
{
 methodC();
}

public static void methodC() throws Exception
{
 throw new Exception("Exception generated in method C");
}
}
```

## 示例运行：

java.lang.Exception: Exception generated in method C caught in main
java.lang.Exception: Exception generated in method C
 at PrintStackTraceExample1.methodC(PrintStackTraceExample1.java:30)
 at PrintStackTraceExample1.methodB(PrintStackTraceExample1.java:25)
 at PrintStackTraceExample1.methodA(PrintStackTraceExample1.java:20)
 at PrintStackTraceExample1.main(PrintStackTraceExample1.java:9)

前面的程序包含方法 methodA、methodB、methodC 和 main。方法 methodC 创建并抛出类 Exception 的一个对象。方法 methodA 调用 methodB，methodB 调用 methodC，main 调用 methodA。因为方法 methodA 和 methodB 不处理由 methodC 抛出的异常，所以它们的标题中包含 throws Exception 子句。方法 main 处理由 methodC 抛出的异常，该异常首先由 methodB 传播，然后由 methodA 传播。方法 main 中的 catch 块首先输出异常对象中包含的消息和字符串 " caught in main"，然后调用方法 printStackTrace 来跟踪方法调用（请参阅输出中的最后四行）。

示例 11-10 中的程序与示例 11-9 中的程序类似。主要区别在于，由 methodC 抛出的异常在 methodA 中被捕获和处理。请注意，methodA 的标题中不包含任何 throws 子句。

## 示例 11-10

```
import java.io.*;

public class PrintStackTraceExample2
{
 public static void main(String[] args)
 {
 methodA();
 }
}
```

```
public static void methodA()
{
    try
    {
        methodB();
    }
    catch (Exception e)
    {
        System.out.println(e.toString() + " caught in methodA");
        e.printStackTrace();
    }
}

public static void methodB() throws Exception
{
    methodC();
}

public static void methodC() throws Exception
{
    throw new Exception("Exception generated in method C");
}
```

## 示例运行：

```
java.lang.Exception: Exception generated in method C caught in methodA
java.lang.Exception: Exception generated in method C
        at PrintStackTraceExample2.methodC(PrintStackTraceExample2.java:30)
        at PrintStackTraceExample2.methodB(PrintStackTraceExample2.java:25)
        at PrintStackTraceExample2.methodA(PrintStackTraceExample2.java:14)
        at PrintStackTraceExample2.main(PrintStackTraceExample2.java:7)
```

## 异常处理技术

当程序中发生异常时，程序员通常有三种选择——终止程序、修复错误并继续，或记录错误并继续。以下各节将讨论每种情况。

## 终止程序

在某些情况下，发生异常时最好让程序终止。假设你编写了一个从文件输入数据的程序。如果程序执行时输入文件不存在，那么继续运行程序也没有意义。在这种情况下，程序可以输出适当的错误消息并终止。

## 修复错误并继续

在其他情况下，你会希望处理异常并让程序继续运行。假设你有一个程序，它以整数作为输入。如果用户输入一个字符代替数字，程序将抛出一个 InputMismatchException。这是一种情况，你可以在其中包含必要的代码，不断提示用户输入数字，直到输入有效为止。示例 11-11 说明了这一概念。

## 示例 11-11

以下程序会不断提示用户，直到用户输入一个有效的整数。

```
import java.util.*;

public class FixErrorAndContinue
{
 static Scanner console = new Scanner(System.in);

 public static void main(String[] args)
 {
 int number;
 boolean done;
 String str;

 done = false;

 do
 {
 try
 {
 System.out.print("Line 7: Enter an "
 + "integer: ");
 number = console.nextInt();
 System.out.println();
 done = true;

 System.out.println("Line 11: number = "
 + number);
 }
 catch (InputMismatchException imeRef)
 {
 str = console.next();

 System.out.println("Line 14: Exception "
 + imeRef.toString()
 + " " + str);
 }
 } while (!done);
 }
}
```

## 示例运行：

```
Line 7: Enter an integer: 34t5
Line 14: Exception java.util.InputMismatchException 34t5
Line 14: Enter an integer: 3988e2
Line 14: Exception java.util.InputMismatchException 3988e2
Line 14: Enter an integer: r45
Line 14: Exception java.util.InputMismatchException r45
Line 7: Enter an integer: 56
Line 11: number = 56
```

在前面的程序中，第 7 行的语句提示用户输入一个整数。第 8 行的语句将用户输入的整数读入变量 number。如果用户输入一个有效的整数，则该整数存储在 number 中。然后，第 10 行的语句将布尔变量 done 设置为 true。第 11 行的语句执行后，接下来执行的语句是第 15 行中的表达式 !done。如果 done 为 true，则 !done 为 false，因此 while 循环终止。

假设用户没有输入有效的整数。因为下一个输入（标记）无法表示为整数，第 8 行的语句抛出一个 InputMismatchException，控制权转移到从第 12 行开始的 catch 块。请注意，用户输入的无效数字仍然是输入流中的下一个输入（标记）。因此，第 13 行的语句读取该无效数字，并将该输入（标记）赋值给 str。第 14 行的语句输出异常以及无效输入。请注意，我们可以输出无效输入，因为程序在第 13 行捕获了无效输入。do...while 循环会继续提示用户，直到用户输入一个有效的整数。

请注意，在示例运行中，第一、二、三个输入是 34t5、3988e2 和 r45，它们包含非数字字符。第四个输入是 56，是一个有效的整数。

## 记录错误并继续

发生异常时终止的程序通常假设终止是相当安全的。另一方面，如果你的程序设计用于运行核反应堆或持续监控卫星，那么发生异常时它不能终止。这些程序应该报告异常，但程序必须继续运行。

例如，考虑一个分析航空机票交易的程序。因为每天都有大量的机票交易发生，所以每天都会运行一个程序来验证当天的交易。这种类型的程序处理交易需要花费大量时间。因此，当发生异常时，程序应将异常写入文件，并继续分析交易。

