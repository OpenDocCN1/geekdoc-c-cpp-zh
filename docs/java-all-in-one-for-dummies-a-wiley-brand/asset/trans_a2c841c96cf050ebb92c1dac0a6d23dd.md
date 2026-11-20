

紧跟在单词 println 之后。在这种情况下，文本是用一组引号括起来的字符串字面量 Hello, World!。因此，此语句在控制台上显示文本 Hello, World!。

请注意，在 Java 中，大多数（但并非所有）语句都必须以分号结尾。由于此语句是程序中唯一的语句，因此这一行是唯一需要分号的行。

- 第 6 行包含右花括号，标志着由第 4 行的左花括号开始的 main 方法体的结束。
- 第 7 行包含右花括号，标志着由第 2 行的左花括号开始的 HelloApp 类体的结束。由于此程序只包含一个类，因此这一行也标志着程序的结束。

要运行此程序，您必须先使用诸如 Notepad 或 TextPad 之类的文本编辑器将其输入 — 与清单 1-1 中显示的完全一样 — 到名为 HelloApp.java 的文本文件中。然后，您可以在命令提示符下运行以下命令来编译它：

```
javac HelloApp.java
```

此命令创建一个名为 HelloApp.class 的类文件，其中包含为 HelloApp 类编译的 Java 字节码。

您可以通过输入以下命令来运行程序：

```
java HelloApp
```

现在您已经了解 Java 程序的实际外观，因此更有能力准确理解此命令的作用。首先，它将 Java 虚拟机 (JVM) 加载到内存中。然后，它定位 HelloApp 类，该类必须包含在名为 HelloApp.class 的文件中。最后，它运行 HelloApp 类的 main 方法。main 方法反过来在控制台上显示消息 "Hello, World!"。

本章余下部分将更详细地介绍 Java 编程语言的一些基本元素。

## 处理关键字

关键字是 Java 编程语言定义的具有特殊含义的单词。前面在清单 1-1 中显示的程序使用了四个关键字：public、class、static 和 void。总共有 53 个 Java 关键字。它们按字母顺序列在表 1-1 中。

| abstract | default | goto | package | synchronized |
|----------|---------|------|---------|--------------|
| assert | do | if | private | this |
| boolean | double | implements | protected | throw |
| break | else | import | public | throws |
| byte | enum | instanceof | return | transient |
| case | extends | int | short | true |
| catch | false | interface | static | try |
| char | final | long | strictfp | void |
| class | finally | native | super | volatile |
| const | float | new | switch | while |
| continue | for | null | | |

![](img/a7a3ea72276c112c1453bb006c12f3e8_70_0.png)

奇怪的是，表 1-1 中列出的三个关键字 — true、false 和 null — 从技术上讲不被视为关键字。相反，它们被称为字面量。尽管如此，它们的保留方式与关键字非常相似，因此我将它们归类为关键字。

更奇怪的是，两个关键字 — const 和 goto — 被 Java 保留但不起任何作用。两者都是从 C++ 编程语言保留下来的。const 关键字定义常量，在 Java 中由 final 关键字处理。至于 goto，它是 C++ 语句，被面向对象编程纯粹主义者视为大忌，因此在 Java 中不使用。Java 将其作为关键字保留，唯一目的是在您尝试使用它时责备您。

![](img/a7a3ea72276c112c1453bb006c12f3e8_70_1.png)

与 Java 中的其他一切一样，关键字区分大小写。因此，如果您输入 If 而不是 if 或 For 而不是 for，编译器会报告您的错误。由于 Java 基本关键字以大写字母开头，如果您曾使用 Visual Basic 编程，您会频繁犯此错误。

考虑到 Java 社区并不鄙视 Visual Basic，当您大写关键字时生成的错误消息并不更具侮辱性，这令人惊讶。以 Visual Basic 风格意外大写关键字确实会让 Java 编译器感到困惑。请考虑此程序，其中包含大写单词 For 这一个错误：

```
public class CaseAvoid
{
   public static void main(String[] args)
   {
      For (int i = 0; i<5; i++)
         System.out.println("Hi");
   }
}
```

当您尝试编译此程序时，编译器会为这一个错误生成总共四条错误消息：

```
C:\Java AIO\CaseApp.java:5: 'class' expected
 For (int i = 0; i<5; ++) ^
C:\Java AIO\CaseApp.java:5: illegal start of type
 For (int i = 0; i<5; ++) ^
C:\Java AIO\CaseApp.java:5: not a statement
 For (int i = 0; i<5; ++) ^
C:\Java AIO\CaseApp.java:5: ';' expected
 For (int i = 0; i<5; ++) ^
4 errors For (int i = 0; i<5; ++)
```

尽管这一个错误生成了四条错误消息，但没有一条消息实际指向问题。源行下方的小箭头指示行中哪部分出错，而这些错误消息中没有一条的箭头指向靠近单词 For 的任何位置！编译器不够智能，无法意识到您本意是 for 而不是 For。因此，它将 For 视为合法标识符，然后对行中其余部分的所有内容抱怨。如果编译器生成如下错误消息，将更有帮助：

```
C:\Java AIO\CaseApp.java:5: 'For' is not a keyword
 For (int i = 0; i<5; ++)
```

更妙的是，对于那些还记得电视剧 Get Smart 的我们来说：

```
C:\Java AIO\CaseApp.java:5: Thees ees Java! Vee do not capitalize keywords here!
 For (int i = 0; i<5; ++)
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_71_0.png)

这个故事的寓意是，关键字区分大小写，如果您的程序无法编译且错误消息说不通，请检查是否错误地大写了关键字。

## 使用语句

与大多数编程语言一样，Java 使用语句来构建程序。与大多数编程语言不同，Java 不将语句作为其基本代码单元。相反，它将这一荣誉授予类。但是，每个类都必须有一个主体，类的主体由一个或多个语句组成。换句话说，没有至少一个语句，就无法编写有意义的 Java 程序。以下各节将介绍使用 Java 语句的方方面面。

### 语句类型

Java 有多种类型的语句。有些语句只是创建您可以用来存储数据的变量。这类语句通常称为声明语句，往往如下所示：

```
int i;
String s = "This is a string";
Customer c = new Customer();
```

另一种常见的语句类型是表达式语句，用于执行计算。以下是一些表达式语句示例：

```
i = a + b;
salesTax = invoiceTotal * taxRate;
System.out.println("Hello, World!");
```

请注意，此组中的最后一条语句与清单 1-1 中的第 5 行相同。因此，HelloApp 程序中的单条语句是表达式语句。

除了这两种之外，还有许多种语句。例如，if-then 语句仅在满足特定条件时才执行其他语句，而 for、while 和 do 等语句会执行整组语句一次或多次。

人们常说每个 Java 语句都必须以分号结尾。但实际上，这并不完全正确。某些类型的 Java 语句必须以分号结尾 — 但其他语句则不必。基本规则是，声明语句和表达式语句必须以分号结尾，但大多数其他语句类型则不必。然而，这条规则变得棘手的地方在于，大多数其他类型的语句包含一个或多个使用分号的声明或表达式语句。以下是一个典型的 if 语句：

```
if (total > 100)
    discountPercent = 10;
```

在这里，如果 total 变量的值大于 100，则名为 discountPercent 的变量将被赋值为 10。表达式语句以分号结尾，但 if 语句本身不以分号结尾。（如果您不应该使用分号而使用了，Java 编译器会提醒您。）

### 空白符

在 Java 中，空白符一词指一个或多个连续的空格字符、制表符或换行符。所有空白符都被视为相同。

