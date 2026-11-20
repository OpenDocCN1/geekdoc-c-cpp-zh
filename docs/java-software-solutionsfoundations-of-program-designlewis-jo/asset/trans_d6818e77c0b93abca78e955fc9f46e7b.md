

## 11.6 I/O 异常

处理输入和输出是一项经常产生不可预见情况的任务，从而导致抛出异常。让我们探讨一些 I/O 问题以及可能出现的问题。

流是有序的字节序列。流一词来源于这样的类比：当我们读写信息时，数据从源流向目标（或接收器），就像水沿着溪流流动一样。信息源就像填满溪流的泉水，而目标就像溪流流入的洞穴。

> **关键概念**
> 流是有序的字节序列；它可以用作输入的源或输出的目标。

在程序中，我们将流视为输入流（我们从中读取信息）或输出流（我们向其中写入信息）。也就是说，程序既可以是填满溪流的泉水，也可以是接收溪流的洞穴。程序一次可以处理多个输入和输出流。特定的数据存储（如文件）可以作为程序的输入流或输出流，但通常不能同时是两者。

有三个流被称为标准 I/O 流。它们在图 11.2 中列出。System 类包含三个对象引用变量（in、out 和 err），表示三个标准 I/O 流。这些引用被声明为 public 和 static，这允许它们直接通过 System 类访问。

> **关键概念**
> System 类中的三个 public 引用变量表示标准 I/O 流。

在本书的示例中，我们一直在使用标准输出流，例如调用 System.out.println。当我们想要处理从用户交互式读取的输入时，我们也使用了标准输入流来创建 Scanner 对象。Scanner 类以多种方式管理从标准输入流读取的输入，使我们的编程任务更加容易。它还在内部处理各种 I/O 异常，在需要时创建 InputMismatchException。

默认情况下，标准 I/O 流代表特定的 I/O 设备。System.in 通常表示键盘输入，而 System.out 和 System.err 通常表示显示器屏幕上的特定窗口。

| 标准 I/O 流 | 描述 |
|---|---|
| System.in | 标准输入流。 |
| System.out | 标准输出流。 |
| System.err | 标准错误流（错误消息输出） |

System.out 和 System.err 流默认将输出写入同一窗口（通常是程序执行所在的窗口），尽管可以设置为写入不同位置。System.err 流通常是发送错误消息的地方。

除了标准输入流之外，Java 标准类库的 java.io 包提供了许多类，让我们定义具有特定特性的流。有些类处理文件，有些处理内存，有些处理字符串。有些类假设它们处理的数据由字符组成，而另一些则假设数据由原始二进制信息字节组成。有些类提供以某种方式操作流中数据的手段，例如缓冲信息或对其编号。通过以适当方式组合类，我们可以创建表示具有特定情况所需精确特性的信息流的对象。

> **关键概念**
> Java 类库包含许多用于定义具有各种特性的 I/O 流的类。

Java I/O 这一广泛主题，加上 java.io 包中大量的类，使得我们无法在本书中详细介绍它。我们目前的重点是 I/O 异常。

I/O 类执行的许多操作都可能抛出 IOException。IOException 类是几个异常类的父类，这些异常类表示尝试执行 I/O 时出现的问题。

IOException 是一个受检异常。如前本章所述，这意味着要么必须捕获该异常，要么所有传播它的方法都必须在方法头的 throws 子句中列出它。

由于 I/O 通常涉及外部资源，尝试执行 I/O 操作的程序中可能出现许多问题。例如，我们想要读取的文件可能不存在；当我们尝试打开文件时，会抛出异常，因为找不到该文件。一般来说，在处理潜在问题时，我们应尽量设计尽可能健壮的程序。

在之前的示例中，我们已经看到如何使用 Scanner 类读取和处理从文本文件读取的输入。现在让我们探讨一个将数据写入文本输出文件的示例。将输出写入文本文件只需使用适当的类创建输出流，然后调用适当的方法写入数据即可。

假设我们想要测试正在编写的程序，但没有可用的真实数据。我们可以编写一个生成包含随机值的测试数据文件的程序。清单 11.7 中所示的程序生成一个包含特定范围内随机整数值的文件。它还写入一行标准输出，确认数据文件已写入。

### 清单 11.7

```java
//***********************************************************************
// TestData.java       Author: Lewis/Loftus
//
// Demonstrates I/O exceptions and the use of a character file
// output stream.
//***********************************************************************

import java.util.Random;
import java.io.*;

public class TestData
{
   //--------------------------------------------------------------
   //  Creates a file of test data that consists of ten lines each
   //  containing ten integer values in the range 10 to 99.
   //--------------------------------------------------------------
   public static void main (String[] args) throws IOException
   {
      final int MAX = 10;

      int value;
      String file = "test.dat";

      Random rand = new Random();

      FileWriter fw = new FileWriter (file);
      BufferedWriter bw = new BufferedWriter (fw);
      PrintWriter outFile = new PrintWriter (bw);

      for (int line=1; line <= MAX; line++)
      {
         for (int num=1; num <= MAX; num++)
         {
            value = rand.nextInt (90) + 10;
            outFile.print (value + " ");
         }
         outFile.println ();
      }
      outFile.close();
      System.out.println("Output file has been created: " + file);
   }
}
```

### 输出

Output file has been created: test.dat

```
85 90 93 15 82 79 52 71 70 98
74 57 41 66 22 16 67 65 24 84
86 61 91 79 18 81 64 41 68 81
98 47 28 40 69 10 85 82 64 41
23 61 27 10 59 89 88 26 24 76
33 89 73 36 54 91 42 73 95 58
19 41 18 14 63 80 96 30 17 28
24 37 40 64 94 23 98 10 78 50
89 28 64 54 59 23 61 15 80 88
51 28 44 48 73 21 41 52 35 38
```

FileWriter 类表示文本输出文件，但对操作数据的方法支持很少。PrintWriter 类提供 print 和 println 方法，类似于标准 I/O PrintStream 类。

运行 TestData 程序后，文件 test.dat 中包含的数据可能如下所示：

虽然为了使程序工作我们不需要这样做，但在文件流配置中添加了一个层以包含 BufferedWriter。此添加只是给输出流提供缓冲功能，使处理更高效。虽然在此情况下缓冲并不关键，但在写入文本文件时通常是个好主意。

请注意，在 TestData 程序中，我们省略了显式异常处理。也就是说，如果出错，我们只是允许程序终止，而不是专门捕获和处理问题。由于所有 IOException 都是受检异常，我们必须在方法头中包含 throws 子句以指示它们可能被抛出。对于每个程序，我们都必须仔细考虑如何最好地处理可能抛出的异常。在处理 I/O 时，这一要求尤其重要，因为 I/O 充满了潜在问题，这些问题并不总是可以预见的。

