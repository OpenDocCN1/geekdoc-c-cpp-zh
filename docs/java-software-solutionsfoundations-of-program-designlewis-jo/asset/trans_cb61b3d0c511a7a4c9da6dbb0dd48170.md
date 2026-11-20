

The System.out 对象还提供了我们可以使用的另一项服务：print 方法。print 和 println 之间的区别虽小但很重要。print 方法打印发送给它的信息，然后移到下一行的开头。print 方法与 println 类似，但完成时不会换行。

**关键概念**
print 和 println 方法代表 System.out 对象提供的两项服务。

清单 2.1 中所示的程序称为 Countdown，它同时调用了 print 和 println 方法。

仔细比较程序清单底部所示的 Countdown 程序输出与程序代码。请注意，单词 Liftoff 与前几个单词打印在同一行上，尽管它是使用 println 方法打印的。请记住，println 方法在打印传递给它的信息后会移到下一行的开头。

## LISTING 2.1

```java
// ********************************************************
//  Countdown.java      Author: Lewis/Loftus
//
//  Demonstrates the difference between print and println.
// ********************************************************

public class Countdown
{
   //-----------------------------------------------------------------
   //  Prints two lines of output representing a rocket countdown.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      System.out.print ("Three... ");
      System.out.print ("Two... ");
      System.out.print ("One... ");
      System.out.print ("Zero... ");
      System.out.println ("Liftoff!");   // appears on first output line
      System.out.println ("Houston, we have a problem.");
   }
}
```

## OUTPUT

Three... Two... One... Zero... Liftoff!
Houston, we have a problem.

## String Concatenation

字符串字面量在程序中不能跨多行。以下程序语句语法不正确，在尝试编译时会产生错误：

```
// The following statement will not compile
System.out.println ("The only stupid question is
the one that is not asked.");
```

当我们想要打印一个太长而无法在程序一行中容纳的字符串时，可以依靠 _字符串连接_ 将一个字符串追加到另一个字符串的末尾。字符串连接运算符是加号（+）。以下表达式将一个字符串连接到另一个字符串，生成一个长字符串：

```
"The only stupid question is " + "the one that is not asked."
```

清单 2.2 中所示的名为 Facts 的程序包含多个 `println` 语句。第一个语句打印一个相当长的句子，无法在程序的一行中容纳。由于字符字面量在程序中不能跨两行，我们将字符串分成两部分，并使用字符串连接将它们追加在一起。因此，第一个 `println` 语句中的字符串连接操作会生成一个大字符串，该字符串被传递给方法进行打印。

请注意，我们不必向 `println` 方法传递任何信息，如 Facts 程序的第二行所示。此调用不会打印任何可见字符，但会移到下一行输出。因此，在这种情况下，不带参数调用 `println` 的效果是打印一个空行。

Facts 程序中最后三个 `println` 调用展示了关于字符串连接的另一个有趣之处：字符串可以与数字连接。请注意，这些行中的数字没有用双引号括起来，因此不是字符串。在这些情况下，数字会自动转换为字符串，然后将两个字符串连接起来。

由于我们要打印特定值，我们本可以直接将数值作为字符串字面量的一部分，例如：

```
"Speed of ketchup: 40 km per year"
```

数字是字符，可以根据需要包含在字符串中。我们在 Facts 程序中将它们分开，以演示连接字符串和数字的能力。此技术在即将出现的示例中将很有用。

正如你所想象的，+ 运算符也用于算术加法。因此，+ 运算符的作用取决于其作用的数据类型。如果 + 运算符的一个或两个操作数是字符串，则执行字符串连接。

清单 2.3 中所示的 Addition 程序演示了字符串连接与算术加法之间的区别。Addition 程序使用了四次 + 运算符。在第一次调用 println 时，两个 + 操作都执行字符串连接，因为运算符从左到右执行。第一个运算符将字符串与第一个数字（24）连接，创建一个更大的字符串。然后该字符串与第二个数字（45）连接，创建一个更大的字符串，该字符串被打印出来。

在第二次调用 println 时，我们使用括号将 + 操作与两个数值操作数分组。这迫使该操作首先发生。因为两个操作数都是数字，所以数字以算术意义相加，产生结果 69。然后该数字与字符串连接，生成一个更大的字符串，该字符串被打印出来。

我们将在本章后面重新讨论这种情况，届时将正式定义确定运算符求值顺序的优先级规则。

## LISTING 2.3

```java
//********************************************************
// Addition.java Author: Lewis/Loftus
// Demonstrates the difference between the addition and string
// concatenation operators.
//********************************************************

public class Addition
{
   //------------------------------------------------------
   // Concatenates and adds two numbers and prints the results.
   //------------------------------------------------------
   public static void main (String[] args)
   {
      System.out.println ("24 and 45 concatenated: " + 24 + 45);
      System.out.println ("24 and 45 added: " + (24 + 45));
   }
}
```

## OUTPUT

```
24 and 45 concatenated: 2445
24 and 45 added: 69
```

## Escape Sequences

因为双引号字符 (") 在 Java 语言中用于指示字符串的开始和结束，我们必须使用一种特殊技术来打印引号字符。如果我们只是将其放在字符串中 (""")，编译器会感到困惑，因为它认为第二个引号字符是字符串的结束，不知道如何处理第三个引号。这会导致编译时错误。

![](img/1efaab5d34a978460f04ec9facb45c1a_87_0.png)

> **关键概念**
> 转义序列可用于表示否则会导致编译问题的字符。

为解决此问题，Java 定义了几个 _转义序列_ 来表示特殊字符。转义序列以反斜杠字符 (\) 开头，指示随后的字符或字符应以特殊方式解释。图 2.1 列出了 Java 转义序列。

清单 2.4 中名为 Roses 的程序打印一些类似诗歌的文本。尽管诗歌有几行长，但它只使用一个 println 语句来完成。请注意字符串中使用的转义序列。\n 转义序列强制输出换行，\t 转义序列表示制表符。\" 转义序列确保引号字符被视为字符串的一部分，而不是其终止符，从而使其能够作为输出的一部分打印。

| 转义序列 | 含义 |
|---|---|
| \b | 退格 |
| \t | 制表符 |
| \n | 换行 |
| \r | 回车 |
| \" | 双引号 |
| \' | 单引号 |
| \\ | 反斜杠 |

图 2.1 Java 转义序列

