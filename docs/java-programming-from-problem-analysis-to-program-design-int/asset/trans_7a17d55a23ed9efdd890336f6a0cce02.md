

| 周日 | 周一 | 周二 | 周三 | 周四 | 周五 | 周六 |
| --- | --- | --- | --- | --- | --- | --- |
| | 1 | 2 | 3 | 4 | 5 | 6 |
| 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 | 26 | 27 |
| 28 | 29 | 30 | | | | |

- 11. 在成绩报告编程示例中，类 Student 包含两个数组实例变量 coursesEnrolled 和 courseGrades，分别用于存储学生正在修读的课程以及这些课程的成绩。通过定义类 CourseAndGrade 来重做成绩报告编程示例，该类包含两个实例变量——courseEnrolled（类型为 Course）和 courseGrade（类型为 char）。在此类中添加适当的构造函数和方法来操作实例变量。在类 Student 中，使用类型为 CourseAndGrade 的数组实例变量 coursesEnrolled 来存储学生正在修读的课程以及每门课程的成绩。

- 12. 在成绩报告编程示例中，我们创建了类 Course 和 Student，并在主程序中创建了一个数组来保存学生数据。通过定义类 StudentList 来重做此编程示例，该类包含一个用于保存学生数据的实例变量、一个用于存储学生人数的实例变量，以及一个用于存储学费费率的实例变量。此类包含将学生数据加载到数组中的方法，以及输出成绩报告和适当构造函数的方法。单独类中的方法 main 使用类 StudentList 来创建成绩报告。另外，编写一个程序来测试你的类。

- 13. 在本练习中，你将设计各种类并编写一个程序来计算机化医院的账单系统。
  - a. 设计类 Doctor，继承自第 8 章中定义的类 Person，并添加一个额外的数据成员来存储医生的专长。添加适当的构造函数和方法来初始化、访问和操作数据成员。
  - b. 设计类 Bill，包含用于存储患者 ID 和患者医院费用（例如药品药房费用、医生费用和房间费用）的数据成员。添加适当的构造函数和方法来初始化、访问和操作数据成员。
  - c. 设计类 Patient，继承自第 8 章中定义的类 Person，并添加额外的数据成员来存储患者的 ID、年龄、出生日期、主治医生姓名、患者入院日期和出院日期。（使用类 Date 来存储出生日期、入院日期和出院日期，并使用类 Doctor 来存储主治医生姓名。）添加适当的构造函数和方法来初始化、访问和操作数据成员。

- 14. 通过编写八个类的定义来完成示例 10-7。另外编写一个程序来测试你的类。

## 处理异常和事件

在本章中，你将学习：

- 了解什么是异常
- 了解如何使用 try/catch 块来处理异常
- 初步了解异常类的层次结构
- 了解已检查异常和未检查异常
- 了解如何在程序中处理异常
- 了解如何抛出和重新抛出异常
- 了解如何在程序中处理事件

第 3 章的文件输入/输出部分将异常定义为在程序执行期间可以检测到的不良情况的发生。例如，除以零和输入无效数据都是异常。同样，尝试打开不存在的输入文件是异常，数组索引超出数组范围也是异常。

到目前为止，我们的程序中没有包含任何处理异常的代码。如果程序执行期间发生异常，程序会随附适当的错误消息而终止。但是，存在这样的情况：当异常发生时，你不希望程序简单地忽略异常并终止。例如，监控股票表现的程序不应在股票价值超过某个阈值时自动出售。它应通知股东并请求采取适当行动。

本章将更详细地介绍异常，并描述在 Java 中如何处理异常。你将了解不同种类的异常以及程序员可用于处理它们的选项。你还将扩展在第 6 章和第 10 章中关于事件处理所学的内容。

### 在程序中处理异常

第 2 章指出，如果你尝试将不兼容的数据输入到变量中，程序将随附指示已发生异常的错误消息而终止。例如，将字母或包含非数字字符的数字输入到 int 变量中会导致异常发生。在讨论如何处理异常之前，让我们先举一些例子，展示如果不处理异常会发生什么。

示例 11-1 中的程序显示了当尝试除以零或发生无效输入且问题未得到解决时会发生什么。

### 示例 11-1

```
import java.util.*;
public class ExceptionExample1
{
   static Scanner console = new Scanner(System.in);
   public static void main(String[] args)
   {
      int dividend, divisor, quotient;   //Line 1
      System.out.print("Line 2: Enter the "   //Line 2
         + "dividend: ");   //Line 3
      dividend = console.nextInt();   //Line 4
      System.out.println();
      System.out.print("Line 5: Enter the " + "divisor: "); //Line 5
      divisor = console.nextInt(); //Line 6
      System.out.println(); //Line 7
      quotient = dividend / divisor; //Line 8
      System.out.println("Line 9: Quotient = " + quotient); //Line 9
   }
}
```

### 示例运行 1：

```
Line 2: Enter the dividend: 12
Line 5: Enter the divisor: 5
Line 9: Quotient = 2
```

### 示例运行 2：

```
Line 2: Enter the dividend: 24
Line 5: Enter the divisor: 0
Exception in thread "main" java.lang.ArithmeticException: / by zero
at ExceptionExample1.main(ExceptionExample1.java:22)
```

### 示例运行 3：

```
Line 2: Enter the dividend: 2e
Exception in thread "main" java.util.InputMismatchException
at java.util.Scanner.throwFor(Unknown Source)
at java.util.Scanner.next(Unknown Source)
at java.util.Scanner.nextInt(Unknown Source)
at java.util.Scanner.nextInt(Unknown Source)
at ExceptionExample1.main(ExceptionExample1.java:14)
```

在示例运行 1 中，divisor 的值非零，因此未发生异常。程序计算并打印了商，然后正常终止。

在示例运行 2 中，divisor 输入的值为 0。第 8 行的语句将 dividend 除以 divisor。但是，程序在尝试将 dividend 除以 divisor 之前并未检查 divisor 是否为 0。因此，程序随附如所示的消息终止。

在示例运行 3 中，输入的值为 2e。该输入无法表示为 int 值；因此，第 3 行的方法 nextInt 抛出 InputMismatchException，程序随附如所示的错误消息终止。

在某些系统上，示例运行 3 可能会得到以下输出：

```
Line 2: Enter the dividend: 2e
Exception in thread "main" java.util.InputMismatchException
 at java.util.Scanner.throwFor(Scanner.java:819)
 at java.util.Scanner.next(Scanner.java:1431)
 at java.util.Scanner.nextInt(Scanner.java:2040)
 at java.util.Scanner.nextInt(Scanner.java:2000)
 at ExceptionExample1.main(ExceptionExample1.java:14)
```

接下来，考虑示例 11-2。这与示例 11-1 中的程序相同，只不过在第 8 行，使用 if 语句（一种常见的编程实践），程序检查 divisor 是否为零。（本章稍后将解释如何使用 Java 的机制来处理 InputMismatchException。）

### 示例 11-2

```
import java.util.*;

public class ExceptionExample2
{
   static Scanner console = new Scanner(System.in);

   public static void main(String[] args)
   {
      int dividend, divisor, quotient;          //Line 1

      System.out.print("Line 2: Enter the "
         + "dividend: ");                       //Line 2
      dividend = console.nextInt();             //Line 3
      System.out.println();                     //Line 4

      System.out.print("Line 5: Enter the "
         + "divisor: ");                        //Line 5
      divisor = console.nextInt();              //Line 6
      System.out.println();                     //Line 7

      if (divisor != 0)                         //Line 8
      {
         quotient = dividend / divisor;         //Line 9
         System.out.print("Line 10: "
            + "quotient = "
            + quotient);                        //Line 10
      }
      else
         System.out.print("Line 11: Cannot "
            + "divide by zero.");               //Line 11
   }
}
```

