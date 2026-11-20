

## 输出

> 此书最常在独立语句中与变量一起使用自增和自减运算符。也就是说，使用自增或自减运算符的变量不会成为任何表达式的一部分。

在前面的章节中，你已经了解了如何将数据放入计算机内存以及如何操作这些数据。我们还使用了某些输出语句来显示结果。本节将详细解释如何进一步使用输出语句来生成所需的结果。

> 标准输出设备通常是显示器。

在 Java 中，对标准输出设备的输出是通过使用**标准输出对象** `System.out` 来完成的。对象 `System.out` 可以访问两个方法，`print` 和 `println`，用于在标准输出设备上输出字符串。

> 从 Java 5.0 开始，你也可以使用方法 `printf` 来生成程序的输出。第 3 章将详细讨论此方法。

使用对象 `System.out` 和方法 `print` 和 `println` 的语法是：

```
System.out.print(expression);
System.out.println(expression);
System.out.println();
```

这些是**输出语句**。**表达式**会被求值，其值将在输出设备的当前插入点处打印。在输出**表达式**的值后，方法 `print` 会将插入点留在**表达式**值的最后一个字符之后，而方法 `println` 会将插入点定位到下一行的开头。此外，语句：

```
System.out.println();
```

仅将插入点定位到下一行的开头。在此语句中，请注意 `println` 后面的空括号。即使它们之间没有表达式，仍然需要这些括号。

**注意** 在屏幕上，插入点就是光标所在的位置。

在输出语句中，如果 `expression` 仅由一个字符串或单个常量值组成，则 `expression` 求值为其自身。如果 `expression` 仅由一个变量组成，则 `expression` 求值为该变量的值。还要注意，如本章所述，运算符 `+` 如何与字符串和数值一起工作。示例 2-20 说明了输出语句的工作原理，并给出了表达式的示例。

当输出语句输出 `char` 值时，它会输出字符，不带单引号（除非单引号是输出语句的一部分）。例如，假设 `ch` 是一个 `char` 变量且 `ch = 'A'`。语句：

```
System.out.println(ch);
```

或：

```
System.out.println('A');
```

输出：

A

同样，当输出语句输出字符串的值时，它会输出字符串，不带双引号（除非你使用转义序列将双引号作为字符串的一部分包含在内）。

## 示例 2-20

考虑以下语句。每个语句的输出显示在其右侧。

| 语句 | 输出 |
| :--- | :--- |
| `System.out.println(29 / 4);` | 7 |
| `System.out.println("Hello there.");` | Hello there. |
| `System.out.println(12);` | 12 |
| `System.out.println("4 + 7");` | 4 + 7 |
| `System.out.println(4 + 7);` | 11 |
| `System.out.println('A');` | A |
| `System.out.println("4 + 7 = " + (4 + 7));` | 4 + 7 = 11 |
| `System.out.println(2 + 3 * 5);` | 17 |
| `System.out.println("Hello \\nthere.");` | Hello there. |

查看第 9 条语句的输出。回顾在 Java 中，换行符是 `'\n'`；它会在打印之前使插入点移动到下一行的开头。因此，当 \n 出现在输出语句的字符串中时，它会将插入点移动到输出设备下一行的开头。这解释了为什么 Hello 和 there. 会分别打印在不同的行上。

**注意** 在 Java 中，\ 被称为**转义字符**，\n 被称为**换行转义序列**。

让我们更仔细地看一下换行符 `\n`。考虑以下 Java 语句：

```java
System.out.print("Hello there. ");
System.out.print("My name is James.");
```

如果按顺序执行这些语句，输出为：

```
Hello there. My name is James.
```

考虑以下 Java 语句：

```java
System.out.print("Hello there.\n");
System.out.print("My name is James.");
```

这些 Java 语句的输出为：

```
Hello there.
My name is James.
```

当在字符串中遇到 \n 时，插入点将定位到下一行的开头。还要注意，\n 可以出现在字符串中的任何位置。例如，语句的输出为：

```java
System.out.print("Hello \nthere. \nMy name is James.");
```

为：

```
Hello
there.
My name is James.
```

另外，请注意语句的输出：

```java
System.out.print("\n");
```

与语句的输出相同：

```
System.out.println();
```

因此，语句序列的输出：

```java
System.out.print("Hello there.\n");
System.out.print("My name is James.");
```

等效于语句序列的输出：

```java
System.out.println("Hello there.");
System.out.print("My name is James.");
```

## 示例 2-21

考虑以下 Java 语句：

```
System.out.print("Hello there.\nMy name is James.");
```

或：

```
System.out.print("Hello there.");
System.out.print("\nMy name is James.");
```

或：

```
System.out.println("Hello there.");
System.out.print("My name is James.");
```

在每种情况下，语句的输出均为：

Hello there.
My name is James.

## 示例 2-22

假设你想将以下句子作为消息的一部分在一行中输出：

今天天气晴朗，温暖，且不刮风。我们可以去打高尔夫球。

显然，你将使用 print 和/或 println 方法来生成此输出。但是，在编程代码中，此语句作为输出语句的一部分可能无法放在一行中。当然，你可以使用多个输出语句，如下所示：

```
System.out.print("It is sunny, warm, and not a windy day. ");
System.out.println("We can go golfing.");
```

使用两个输出语句将句子输出在一行中。你也可以使用以下语句来输出此句子：

```
System.out.println("It is sunny, warm, and not a windy day. " +
"We can go golfing.");
```

在此语句中，请注意，因为第一行末尾没有分号，所以此输出语句在第二行继续。还要注意，第一行后面跟着运算符 +，且第二行开头有一个双引号。字符串被拆分为两个字符串，但两个字符串都是同一输出语句的一部分。

如果输出语句中出现的字符串很长，并且你希望将字符串输出在一行中，可以使用这两种方法中的任意一种来拆分字符串。但是，使用 Enter（或回车）键的以下语句是不正确的：

```
System.out.println("It is sunny, warm, and not a windy day.
We can go golfing.")
```

你键盘上的 Enter（或回车）键不能作为字符串的一部分——在编程代码中，不能使用 Enter（回车）键将字符串拆分为多行。

回顾，换行符是 \n，它将插入点移动到下一行的开头。在 Java 中，还有许多其他转义序列可让你控制输出。表 2-5 列出了一些常用的转义序列。

## 表 2-5 常用转义序列

| 转义序列 | 名称 | 描述 |
|---|---|---|
| `\n` | 换行 | 光标移动到下一行的开头 |
| `\t` | 制表符 | 光标移动到下一个制表符停止位 |
| `\b` | 退格 | 光标向左移动一个空格 |
| `\r` | 回车 | 光标移动到当前行的开头（而不是下一行） |
| `\\` | 反斜杠 | 打印反斜杠 |
| `\'` | 单引号 | 打印单引号 |
| `\"` | 双引号 | 打印双引号 |

示例 2-23 显示了这些转义序列中的一些效果。

## 示例 2-23

语句的输出为：

```
System.out.println("The newline escape sequence is \\n");
```

为：

换行转义序列是 \n

语句的输出为：

```
System.out.println("The tab character is represented as '\\t'");
```

为：

制表符表示为 '\t'

