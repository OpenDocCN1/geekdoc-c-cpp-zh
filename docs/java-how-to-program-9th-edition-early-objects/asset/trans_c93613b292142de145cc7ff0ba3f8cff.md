

if ( x > 5 )
{
   if ( y > 5 )
      System.out.println( "x and y are > 5" );
}
else
   System.out.println( "x is <= 5" );

大括号表明第二个 if 位于第一个 if 的主体中，并且 else 与第一个 if 相关联。练习 4.27–4.28 进一步探讨了悬空 else 问题。

## 块

if 语句通常只期望其主体中有一条语句。要在 if（或 if...else 语句中 else 的主体）的主体中包含多条语句，请将语句用大括号括起来。一对大括号内包含的语句构成一个块。块可以放置在程序中任何可以放置单条语句的位置。

以下示例在 if...else 语句的 else 部分中包含一个块：

```
if ( grade >= 60 )
   System.out.println( "Passed" );
else
{
   System.out.println( "Failed" );
   System.out.println( "You must take this course again." );
}
```

在此情况下，如果 grade 小于 60，程序将执行 else 主体中的两条语句并打印

```
Failed
You must take this course again.
```

请注意 else 子句中两条语句周围的大括号。这些大括号很重要。如果没有大括号，语句

```
System.out.println( "You must take this course again." );
```

将位于 if...else 语句 else 部分主体之外，并且无论 grade 是否小于 60 都会执行。

编译器会捕获语法错误（例如，块中缺少一个大括号）。逻辑错误（例如，块中缺少两个大括号）在执行时显现其影响。致命逻辑错误会导致程序失败并提前终止。非致命逻辑错误允许程序继续执行，但会导致其产生错误结果。

正如块可以放置在任何可以放置单条语句的位置一样，也可以有空语句。回顾第 2.8 节，空语句通过在通常应放置语句的位置放置分号 (;) 来表示。

![](img/7bdfb16b216e105fe58410de9f72b932_148_0.png)

## 4.7 while 重复语句

重复（或循环）语句允许您指定程序在某个条件保持为真时重复执行一个操作。伪代码语句

```
While there are more items on my shopping list
Purchase next item and cross it off my list
```

描述了购物过程中发生的重复。条件“我的购物清单上还有更多项目”可能为真或假。如果为真，则执行操作“购买下一项并从我的清单上划掉它”。只要条件保持为真，此操作就会重复执行。While 重复语句中包含的语句构成其主体，可以是单条语句或一个块。最终，条件将变为假（当购物清单上的最后一项已被购买并划掉时）。此时，重复终止，重复语句后的第一条语句执行。

作为 Java while 重复语句的示例，请考虑一个查找大于 100 的第一个 3 的幂的程序段。假设 int 变量 product 初始化为 3。while 语句执行后，product 包含结果：

```
while ( product <= 100 )
   product = 3 * product;
```

当此 while 语句开始执行时，变量 product 的值为 3。while 语句的每次迭代都将 product 乘以 3，因此 product 依次取值 9、27、81 和 243。当变量 product 变为 243 时，while 语句条件 product <= 100 变为假。这终止了重复，因此 product 的最终值为 243。此时，程序执行继续执行 while 语句后的下一条语句。

![](img/7bdfb16b216e105fe58410de9f72b932_149_0.png)

图 4.4 中的 UML 活动图说明了前面 while 语句中的控制流。再次说明，图中的符号（除了初始状态、转换箭头、一个最终状态和三个注释之外）表示动作状态和决策。该图引入了 UML 的合并符号。UML 将合并符号和决策符号都表示为菱形。合并符号将两个活动流合并为一个。在此图中，合并符号将来自初始状态和来自动作状态的转换合并，因此它们都流入确定循环是否应开始（或继续）执行的决策。决策符号和合并符号可以通过指向菱形的“入站”转换箭头和从菱形指出的“出站”转换箭头的数量来区分。决策符号有一个指向菱形的转换箭头和两个或更多从其指出的箭头，以指示从该点可能的转换。此外，每个指向决策符号之外的转换箭头旁都有一个守护条件。合并符号有两个或更多指向菱形的转换箭头，并且只有一个从菱形指出，以指示多个活动流合并以继续活动。与合并符号关联的任何转换箭头都没有守护条件。

![](img/7bdfb16b216e105fe58410de9f72b932_150_0.png)

图 4.4 | while 重复语句 UML 活动图。

图 4.4 清晰地显示了本节前面讨论的 while 语句的重复。从动作状态指出的转换箭头指回合并，程序流程从合并转换回在循环每次迭代开始时测试的决策。循环继续执行，直到守护条件 product > 100 变为真。然后 while 语句退出（达到其最终状态），控制权传递给程序中按顺序的下一条语句。

## 4.8 制定算法：计数器控制的重复

为了说明如何开发算法，我们修改了第 3 章的 GradeBook 类，以解决平均学生成绩问题的两种变体。请考虑以下问题陈述：

> 十名学生参加了一次测验。此测验的成绩（0 到 100 之间的整数）可供您使用。确定此次测验的班级平均分。

班级平均分等于成绩总和除以学生人数。在计算机上解决此问题的算法必须输入每个成绩，跟踪所有输入成绩的总和，执行平均计算并打印结果。

## 带有计数器控制重复的伪代码算法

让我们使用伪代码列出要执行的操作并指定它们应执行的顺序。我们使用计数器控制的重复来一次输入一个成绩。这种技术使用一个称为计数器（或控制变量）的变量来控制一组语句执行的次数。计数器控制的重复通常称为确定性重复，因为在循环开始执行之前已知重复次数。在此示例中，当计数器超过 10 时，重复终止。本节介绍了一个完整开发的伪代码算法（图 4.5）和一个在 Java 方法中实现该算法的 GradeBook 类版本（图 4.6）。然后，我们介绍了一个应用程序（图 4.7），演示算法的实际运行情况。在第 4.9 节中，我们演示如何使用伪代码从头开始开发此类算法。

### 软件工程观察 4.1

经验表明，在计算机上解决问题最困难的部分是开发解决方案的算法。一旦指定了正确的算法，从算法生成可工作的 Java 程序通常是简单明了的。

请注意图 4.5 算法中对总和和计数器的引用。总和是用于累积多个值之和的变量。计数器是用于计数的变量——在此示例中，成绩计数器指示用户即将输入 10 个成绩中的哪一个。用于存储总和的变量通常在程序中使用前初始化为零。

```
1 Set total to zero
2 Set grade counter to one
3
4 While grade counter is less than or equal to ten
5 Prompt the user to enter the next grade
6 Input the next grade
7 Add the grade into the total
8 Add one to the grade counter
9
10 Set the class average to the total divided by ten
11 Print the class average
```

**图 4.5** | 使用计数器控制重复来解决班级平均分问题的伪代码算法。

## 在 GradeBook 类中实现计数器控制的重复

类 GradeBook（图 4.6）包含一个构造函数（第 11–14 行），用于向类的实例变量 courseName（在第 8 行声明）赋值。第 17–20 行、第 23–26 行和第 29–34 行分别声明方法 setCourseName、getCourseName 和 displayMessage。第 37–66 行是方法 determineClassAverage，它实现了图 4.5 中伪代码描述的班级平均算法。

第 40 行声明并初始化 Scanner 变量 input，用于读取用户输入的值。第 42–45 行声明局部变量 total、gradeCounter、grade 和 average，类型均为 int。变量 grade 存储用户输入。

```
// Fig. 4.6: GradeBook.java
// GradeBook class that solves class-average problem using
// counter-controlled repetition.
import java.util.Scanner; // program uses class Scanner
public class GradeBook
{
private String courseName; // name of course this GradeBook represents
```

**图 4.6** | 使用计数器控制重复解决班级平均分问题的 GradeBook 类。（第 1 部分，共 3 部分）。

