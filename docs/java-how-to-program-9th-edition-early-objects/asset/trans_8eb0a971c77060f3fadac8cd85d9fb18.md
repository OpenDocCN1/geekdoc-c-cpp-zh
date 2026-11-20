

要编译程序，请键入

```
javac Welcome1.java
```

如果程序不包含语法错误，此命令将创建一个名为 Welcome1.class 的新文件（即 Welcome1 的类文件），其中包含表示我们应用程序的与平台无关的 Java 字节码。当我们在给定平台上使用 java 命令执行应用程序时，JVM 会将这些字节码转换为底层操作系统和硬件可理解的指令。

**错误预防提示 2.4**
尝试编译程序时，如果收到诸如“bad command or filename”、“javac: command not found”或“‘javac’ is not recognized as an internal or external command, operable program or batch file”之类的消息，则表示 Java 软件安装未正确完成。如果您使用的是 JDK，这表明系统的 PATH 环境变量未正确设置。请仔细查阅本书“开始之前”部分中的安装说明。在某些系统上，更正 PATH 后，您可能需要重新启动计算机或打开一个新的命令窗口，以使这些设置生效。

**错误预防提示 2.5**
每条语法错误消息都包含发生错误的文件名和行号。例如，Welcome1.java:6 表示 Welcome1.java 第 6 行发生了错误。消息的其余部分提供有关语法错误的信息。

**错误预防提示 2.6**
编译器错误消息“class Welcome1 is public, should be declared in a file named Welcome1.java”表示文件名与文件中的公共类名不匹配，或者在编译类时键入了错误的类名。

图 2.2 显示了图 2.1 中的程序在 Microsoft® Windows® 7 命令提示符窗口中执行的情况。要执行程序，请键入 java Welcome1。此命令启动 JVM，JVM 加载类 Welcome1 的 .class 文件。该命令省略了 .class 文件名扩展名；否则，JVM 不会执行程序。JVM 调用 main 方法。接下来，main 第 9 行的语句显示“Welcome to Java Programming！”[注：许多环境显示带有黑色背景和白色文本的命令提示符。我们在我们的环境中调整了这些设置，以使屏幕截图更易读。]

![](img/7bdfb16b216e105fe58410de9f72b932_80_0.png)

程序向屏幕输出
Welcome to Java Programming!

图 2.2 | 从命令提示符执行 Welcome1。

> **错误预防提示 2.7**
> 
> 尝试运行 Java 程序时，如果收到诸如 "Exception in thread "main" java.lang.NoClassDefFoundError: Welcome1" 之类的消息，则表示 CLASSPATH 环境变量未正确设置。请仔细查阅本书“开始之前”部分中的安装说明。在某些系统上，配置 CLASSPATH 后，您可能需要重新启动计算机或打开一个新的命令窗口。

## 2.3 修改我们的第一个 Java 程序

在本节中，我们修改图 2.1 中的示例，以使用多条语句在一行上打印文本，并使用单条语句在多行上打印文本。

### 使用多条语句显示单行文本

“Welcome to Java Programming!”可以以多种方式显示。图 2.3 所示的类 Welcome2 使用两条语句（第 9–10 行）来生成图 2.1 中显示的输出。*(注：从这一点开始，我们在每个代码清单中突出显示新的和关键的功能，就像我们对第 9–10 行所做的那样。)*

```
1 // Fig. 2.3: Welcome2.java
2 // Printing a line of text with multiple statements.
3
4 public class Welcome2
5 {
6    // main method begins execution of Java application
7    public static void main( String[] args )
8    {
9       System.out.print( "Welcome to " );
10      System.out.println( "Java Programming!" );
11   } // end method main
12 } // end class Welcome2
```

```
Welcome to Java Programming!
```

**图 2.3** | 使用多条语句打印一行文本。

该程序与图 2.1 类似，因此我们在此仅讨论更改内容。第 2 行

```
// Printing a line of text with multiple statements.
```

是一行尾注释，说明了程序的目的。第 4 行开始 Welcome2 类声明。main 方法的第 9–10 行

```
System.out.print( "Welcome to " );
System.out.println( "Java Programming!" );
```

显示一行文本。第一条语句使用 System.out 的 print 方法来显示字符串。每条 print 或 println 语句都会从上一条 print 或 println 语句停止显示字符的位置继续显示字符。与 println 不同，在打印其参数后，print 不会将输出光标定位到命令窗口中下一行的开头——程序显示的下一个字符将紧跟在 print 显示的最后一个字符之后。因此，第 10 行将第一个字符（字母“J”）紧跟在第 9 行显示的最后一个字符（字符串结束双引号字符前的空格字符）之后。

### 使用单条语句显示多行文本

单条语句可以通过使用换行符来显示多行，换行符指示 System.out 的 print 和 println 方法何时将输出光标定位到命令窗口中下一行的开头。与空行、空格字符和制表符一样，换行符是空白字符。图 2.4 中的程序输出四行文本，使用换行符来确定何时开始每一行新行。该程序的大部分内容与图 2.1 和图 2.3 中的程序相同。

```
// Fig. 2.4: Welcome3.java
// Printing multiple lines of text with a single statement.
public class Welcome3
{
   // main method begins execution of Java application
   public static void main( String[] args )
   {
      System.out.println( "Welcome\nto\nJava\nProgramming!" );
   } // end method main
} // end class Welcome3
```

![](img/7bdfb16b216e105fe58410de9f72b932_82_0.png)

图 2.4 | 使用单条语句打印多行文本。

第 2 行

```
// Printing multiple lines of text with a single statement.
```

是一条说明程序目的的注释。第 4 行开始 Welcome3 类声明。

第 9 行

```
System.out.println( "Welcome\nto\nJava\nProgramming!" );
```

在命令窗口中显示四行独立的文本。通常，字符串中的字符会按其在双引号中出现的方式显示。但是，请注意，语句中重复三次的配对字符 \ 和 n 不会出现在屏幕上。反斜杠（ \ ）是转义字符，对 System.out 的 print 和 println 方法具有特殊含义。当字符串中出现反斜杠时，Java 会将其与下一个字符组合以形成转义序列。转义序列 \n 表示换行符。当在使用 System.out 输出的字符串中出现换行符时，换行符会导致屏幕的输出光标移动到命令窗口中下一行的开头。

图 2.5 列出了几种常见的转义序列，并描述了它们如何影响命令窗口中字符的显示。有关转义序列的完整列表，请访问 java.sun.com/docs/books/jls/third_edition/html/lexical.html#3.10.6。

| 转义序列 | 描述 |
|---|---|
| `\n` | 换行。将屏幕光标定位到下一行的开头。 |
| `\t` | 水平制表符。将屏幕光标移动到下一个制表符停止位。 |
| `\r` | 回车。将屏幕光标定位到当前行的开头——不移动到下一行。回车后输出的任何字符都会覆盖该行上先前输出的字符。 |
| `\\` | 反斜杠。用于打印反斜杠字符。 |
| `\"` | 双引号。用于打印双引号字符。例如，`System.out.print("\"in quotes\"");` 显示 `"in quotes"`。 |

图 2.5 | 一些常见的转义序列。

## 2.4 使用 printf 显示文本

**System.out.printf** 方法（f 表示“格式化”）显示格式化数据。图 2.6 使用此方法输出字符串“Welcome to”和“Java Programming!”。第 9–10 行

```
System.out.printf("%s\n%s\n",
   "Welcome to,", "Java Programming!" );
```

调用方法 System.out.printf 来显示程序的输出。该方法调用指定三个参数。当方法需要多个参数时，它们以逗号分隔的列表形式放置。

**良好编程实践 2.6**
_在参数列表中的每个逗号 (,) 后放置一个空格，以使程序更易读。_

```
1 // Fig. 2.6: Welcome4.java
2 // Displaying multiple lines with method System.out.printf.
3
4 public class Welcome4
5 {
6    // main method begins execution of Java application
7    public static void main( String[] args )
8    {
9       System.out.printf( "%s\n%s\n",
10          "Welcome to,", "Java Programming!" );
11    } // end method main
12 } // end class Welcome4
```

```
Welcome to
Java Programming!
```

图 2.6 | 使用方法 System.out.printf 显示多行。

