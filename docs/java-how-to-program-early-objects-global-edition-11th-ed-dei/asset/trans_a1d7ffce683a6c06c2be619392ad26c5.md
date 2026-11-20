

## do...while 迭代语句的 UML 活动图

图 5.8 包含 do...while 语句的 UML 活动图。该图清楚地表明，循环继续条件在循环至少执行一次动作状态后才会被求值。请将此活动图与 while 语句的活动图（图 4.6）进行比较。

![](img/4280821619cd5e3c795c4b5e26f298e0_228_0.png)

图 5.8 | do...while 迭代语句 UML 活动图。

## 5.6 switch 多重选择语句

第 4 章讨论了 if 单选择语句和 if...else 双选择语句。switch 多重选择语句基于 byte、short、int 或 char 类型（但不包括 long）的常量整型表达式的可能值执行不同操作。该表达式也可以是 String，我们将在第 5.7 节中演示。

### 使用 switch 语句统计 A、B、C、D 和 F 等级

图 5.9 计算一组用户输入的数字成绩的班级平均分。程序的 switch 语句确定每个成绩是否等同于 A、B、C、D 或 F，并递增相应的成绩计数器。程序还显示每个成绩的学生人数摘要。

```
// Fig. 5.9: LetterGrades.java
// LetterGrades class uses the switch statement to count letter grades.

import java.util.Scanner;

public class LetterGrades {
```

图 5.9 | LetterGrades 类使用 switch 语句统计字母等级。（第 1 部分，共 3 部分。）

```
public static void main(String[] args) {
   int total = 0; // sum of grades
   int gradeCounter = 0; // number of grades entered
   int aCount = 0; // count of A grades
   int bCount = 0; // count of B grades
   int cCount = 0; // count of C grades
   int dCount = 0; // count of D grades
   int fCount = 0; // count of F grades

   Scanner input = new Scanner(System.in);

   System.out.printf("%s%n%s%n%s%n%s%n",
      "Enter the integer grades in the range 0-100.",
      "Type the end-of-file indicator to terminate input:",
      "On UNIX/Linux/macOS type <Ctrl> d then press Enter",
      "On Windows type <Ctrl> z then press Enter");

   // loop until user enters the end-of-file indicator
   while (input.hasNext()) {
      int grade = input.nextInt(); // read grade
      total += grade; // add grade to total
      ++gradeCounter; // increment number of grades

      // increment appropriate letter-grade counter
      switch (grade / 10) {
         case 9: // grade was between 90
         case 10: // and 100, inclusive
            ++aCount;
            break; // exits switch

         case 8: // grade was between 80 and 89
            ++bCount;
            break; // exits switch

         case 7: // grade was between 70 and 79
            ++cCount;
            break; // exits switch

         case 6: // grade was between 60 and 69
            ++dCount;
            break; // exits switch

         default: // grade was less than 60
            ++fCount;
            break; // optional; exits switch anyway
      }
   }

   // display grade report
   System.out.printf("%nGrade Report:%n");

   // if user entered at least one grade...
   if (gradeCounter != 0) {
      // calculate average of all grades entered
      double average = (double) total / gradeCounter;
   }
}
```

图 5.9 | LetterGrades 类使用 switch 语句统计字母等级。（第 2 部分，共 3 部分。）

```
// output summary of results
System.out.printf("Total of the %d grades entered is %d%n",
gradeCounter, total);
System.out.printf("Class average is %.2f%n", average);
System.out.printf("%n%s%n%s%n%s%n%s%n%s%n%s%n%s%n%s%n",
"Number of students who received each grade:",
"A: ", aCount, // display number of A grades
"B: ", bCount, // display number of B grades
"C: ", cCount, // display number of C grades
"D: ", dCount, // display number of D grades
"F: ", fCount); // display number of F grades
} // end if
else { // no grades were entered, so output appropriate message
System.out.println("No grades were entered");
} // end else
} // end method
} // end class LetterGrades
```

```
Enter the integer grades in the range 0-100.
Type the end-of-file indicator to terminate input:
On UNIX/Linux/macOS type <Ctrl> d then press Enter
On Windows type <Ctrl> z then press Enter
99
92
45
57
63
71
76
85
90
100
Grade Report:
Total of the 10 grades entered is 778
Class average is 77.80
Number of students who received each grade:
A: 4
B: 1
C: 2
D: 1
F: 2
```

图 5.9 | LetterGrades 类使用 switch 语句统计字母等级。（第 3 部分，共 3 部分。）

与早期版本的班级平均分程序一样，类 LetterGrades（图 5.9）的 main 方法声明局部变量 total（第 7 行）和 gradeCounter（第 8 行），分别用于跟踪用户输入的成绩总和和输入的成绩数量。第 9–13 行声明每个成绩类别的计数器变量。请注意，第 7–13 行中的变量均显式初始化为 0。

main 方法包含两个关键部分。第 24–48 行使用哨兵控制的迭代从用户处读取任意数量的整数成绩，更新实例变量 total 和 gradeCounter，并为每个输入的成绩递增相应的字母等级计数器。第 51–72 行输出一份报告，包含所有输入成绩的总和、成绩平均分以及获得每个字母等级的学生人数。让我们更详细地检查这些部分。

### 从用户处读取成绩

第 17–21 行提示用户输入整数成绩，并输入文件结束指示符以终止输入。文件结束指示符是一种系统相关的按键组合，用户输入它以表示没有更多数据可输入。在第 15 章“文件、输入/输出流、NIO 和 XML 序列化”中，您将看到当程序从文件读取输入时如何使用文件结束指示符。

在 UNIX/Linux/macOS 系统上，通过在单独一行上输入序列

```
<Ctrl> d
```

来输入文件结束符。此表示法意味着同时按下 Ctrl 键和 d 键。在 Windows 系统上，可以通过输入

```
<Ctrl> z
```

来输入文件结束符。

> [注意：在某些系统上，输入文件结束按键序列后必须按 Enter。此外，当输入文件结束指示符时，Windows 通常会在屏幕上显示字符 ^Z，如图 5.9 的输出所示。]

![](img/4280821619cd5e3c795c4b5e26f298e0_231_0.png)

while 语句（第 24–48 行）获取用户输入。第 24 行的条件调用 Scanner 方法 hasNext 以确定是否有更多数据可输入。如果有更多数据，该方法返回布尔值 true；否则返回 false。返回的值随后用作 while 语句中条件的值。一旦用户输入文件结束指示符，方法 hasNext 即返回 false。

第 25 行从用户处输入一个成绩值。第 26 行将 grade 加到 total。第 27 行递增 gradeCounter。这些变量用于计算成绩的平均值。第 30–47 行使用 switch 语句根据输入的数字成绩递增相应的字母等级计数器。

### 处理成绩

switch 语句（第 30–47 行）确定要递增哪个计数器。我们假设用户输入 0–100 范围内的有效成绩。90–100 范围内的成绩表示 A，80–89 表示 B，70–79 表示 C，60–69 表示 D，0–59 表示 F。switch 语句由一个包含一系列 case 标签和一个可选 default 情况的块组成。这些在本示例中用于根据成绩确定要递增哪个计数器。

当控制流到达 switch 时，程序求值关键字 switch 后面括号中的表达式（grade / 10）。这是 switch 的控制表达式。程序将此表达式的值（必须求值为 byte、char、short 或 int 类型的整型值，或为 String）与每个 case 标签进行比较。第 30 行的控制表达式执行整数除法，该除法会截断小数部分

