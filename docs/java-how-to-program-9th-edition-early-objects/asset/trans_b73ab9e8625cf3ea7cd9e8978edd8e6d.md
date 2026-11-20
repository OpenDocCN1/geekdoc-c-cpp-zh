

gram在循环底部（第14行）计算循环继续测试。如果条件为真，循环从第一个主体语句（第12行）继续。如果条件为假，循环终止，程序继续执行循环后的下一条语句。

图 5.8 包含 do...while 语句的 UML 活动图。该图清楚地表明，循环继续条件在循环至少执行一次动作状态后才会被求值。将此活动图与 while 语句的活动图（图 4.4）进行比较。

![](img/7bdfb16b216e105fe58410de9f72b932_200_0.png)

图 5.8 | do...while 重复语句 UML 活动图。

如果主体中只有一条语句，则在 do...while 重复语句中不需要使用花括号。但是，许多程序员会包含花括号，以避免 while 和 do...while 语句之间的混淆。例如，

```
while ( condition )
```

通常是 while 语句的第一行。主体为单条语句且不带花括号的 do...while 语句如下所示：

```
do
    statement
while ( condition );
```

这可能会令人困惑。读者可能会将最后一行—while ( condition ); —误解为包含空语句（仅分号）的 while 语句。因此，只有一个主体语句的 do...while 语句通常写作如下：

```
do
{
    statement
} while ( condition );
```

**良好编程实践 5.2** 始终在 do...while 语句中包含花括号。这有助于消除 while 语句与仅包含一条语句的 do...while 语句之间的歧义。

## 5.6 switch 多重选择语句

第 4 章讨论了 if 单选择语句和 if...else 双选择语句。switch 多重选择语句基于 byte、short、int 或 char 类型的常量整型表达式的可能值执行不同的操作。

### 使用 switch 语句统计 A、B、C、D 和 F 等级的 GradeBook 类

图 5.9 增强了第 3–4 章中的类 GradeBook。我们现在展示的新版本不仅计算用户输入的一组数字等级的平均值，还使用 switch 语句确定每个等级是否相当于 A、B、C、D 或 F，并递增相应的等级计数器。该类还显示获得每个等级的学生人数摘要。有关使用类 GradeBook 处理一组等级的 GradeBookTest 应用程序的示例输入和输出，请参阅图 5.10。

```
1 // Fig. 5.9: GradeBook.java
2 // GradeBook class uses switch statement to count letter grades.
3
4 import java.util.Scanner; // program uses class Scanner
5
6 public class GradeBook
7 {
8    // private String courseName; // name of course this GradeBook represents
9    // private int instance variables are initialized to 0 by default
10   private int total; // sum of grades
11   private int gradeCounter; // number of grades entered
12   private int aCount; // count of A grades
13   private int bCount; // count of B grades
14   private int cCount; // count of C grades
15   private int dCount; // count of D grades
16   private int fCount; // count of F grades
17
18   // constructor initializes courseName;
19   public GradeBook( String name )
20   {
21      courseName = name; // initializes courseName
22   } // end constructor
23
24   // method to set the course name
25   public void setCourseName( String name )
26   {
27      courseName = name; // store the course name
28   } // end method setCourseName
29
30   // method to retrieve the course name
31   public String getCourseName()
32 return courseName;
33 } // end method getCourseName
34
35 // display a welcome message to the GradeBook user
36 public void displayMessage()
37 {
38 // getCourseName gets the name of the course
39 System.out.printf( "Welcome to the grade book for\n%s\n!\n",
40 getCourseName() );
41 } // end method displayMessage
42
43 // input arbitrary number of grades from user
44 public void inputGrades()
45 {
46 Scanner input = new Scanner( System.in );
47
48 int grade; // grade entered by user
49
50 System.out.printf( "%s\n%s\n %s\n %s\n",
51 "Enter the integer grades in the range 0-100.",
52 "Type the end-of-file indicator to terminate input:",
53 "On UNIX/Linux/Mac OS X type <Ctrl> d then press Enter",
54 "On Windows type <Ctrl> z then press Enter" );
55
56 // loop until user enters the end-of-file indicator
57 while ( input.hasNext() )
58 {
59 grade = input.nextInt(); // read grade
60 total += grade; // add grade to total
61
62 // call method to increment appropriate counter
63 incrementLetterGradeCounter( grade );
64 } // end while
65
66 } // end method inputGrades
67
68 // add 1 to appropriate counter for specified grade
69 public void incrementLetterGradeCounter( int grade )
70 {
71 // determine which grade was entered
72 switch ( grade / 10 )
73 {
74 case 9: // grade was between 90
75 and 100, inclusive
76 ++aCount; // increment aCount
77 break; // necessary to exit switch
78
79 case 8: // grade was between 80 and 89
80 ++bCount; // increment bCount
81 break; // exit switch
83 case 7: // grade was between 70 and 79
84 ++cCount; // increment cCount
85 break; // exit switch
86
87 case 6: // grade was between 60 and 69
88 ++dCount; // increment dCount
89 break; // exit switch
90
91 default: // grade was less than 60
92 ++fCount; // increment fCount
93 break; // optional; will exit switch anyway
94 } // end switch
95 } // end method incrementLetterGradeCounter
96
97 // display a report based on the grades entered by the user
98 public void displayGradeReport()
99 {
100 System.out.printf( "%s\n", "Grade Report:" );
101
102 // if user entered at least one grade...
103 if ( gradeCounter != 0 )
104 {
105 // calculate average of all grades entered
106 double average = ( double ) total / gradeCounter;
107
108 // output summary of results
109 System.out.printf( "Total of the %d grades entered is %d\n",
110 gradeCounter, total );
111 System.out.printf( "Class average is %.2f\n", average );
112 System.out.printf( "%s\n%s\n%s\n%s\n%s\n%s\n%s\n%s\n",
113     "Number of students who received each grade:",
114     "A: ", aCount, // display number of A grades
115     "B: ", bCount, // display number of B grades
116     "C: ", cCount, // display number of C grades
117     "D: ", dCount, // display number of D grades
118     "F: ", fCount ); // display number of F grades
119 } // end if
120 else // no grades were entered, so output appropriate message
121 System.out.println( "No grades were entered" );
122 } // end method displayGradeReport
123 } // end class GradeBook
```

图 5.9 | 类 GradeBook 使用 switch 语句统计字母等级。（第 3 部分，共 3 部分。）

与该类的早期版本一样，类 GradeBook（图 5.9）声明实例变量 courseName（第 7 行），并包含方法 setCourseName（第 24–27 行）、getCourseName（第 30–33 行）和 displayMessage（第 36–41 行），分别用于设置课程名称、存储课程名称以及向用户显示欢迎消息。该类还包含一个构造函数（第 18–21 行），用于初始化课程名称。

类 GradeBook 还声明实例变量 total（第 9 行）和 gradeCounter（第 10 行），分别跟踪用户输入的等级总和和输入的等级数量。第 11–15 行为每个等级类别声明计数器变量。类 GradeBook 将 total、gradeCounter 和五个字母等级计数器作为实例变量维护，以便它们可以在类的任何方法中使用或修改。该类的构造函数（第 18–21 行）仅设置课程名称，因为其余七个实例变量是 int 类型，默认初始化为 0。

类 GradeBook（图 5.9）包含三个额外方法——inputGrades、incrementLetterGradeCounter 和 displayGradeReport。方法 inputGrades（第 44–66 行）使用哨兵控制的重复从用户读取任意数量的整数等级，并更新实例变量 total 和 gradeCounter。此方法调用方法 incrementLetterGradeCounter（第 69–95 行）以更新每个输入等级的相应字母等级计数器。方法 displayGradeReport（第 98–122 行）输出一份报告，包含所有输入等级的总和、等级平均值以及获得每个字母等级的学生人数。让我们更详细地检查这些方法。

### 方法 inputGrades

方法 inputGrades 中的第 48 行声明变量 grade，用于存储用户的输入。第 50–54 行提示用户输入整数等级，并键入文件结束指示符以终止输入。文件结束指示符是一种取决于系统的按键组合，用户输入它以指示没有更多数据可输入。在第 17 章“文件、流和对象序列化”中，我们将看到当程序从文件读取输入时如何使用文件结束指示符。

```
On UNIX/Linux/Mac OS X systems, end-of-file is entered by typing the sequence <Ctrl> d
```

在单独一行上输入。此表示法意味着同时按下 Ctrl 键和 d 键。在 Windows 系统上，可以通过键入文件结束指示符来输入

```
<Ctrl> z
```

[注意：在某些系统上，键入文件结束按键序列后必须按 Enter。此外，当键入文件结束指示符时，Windows 通常会在屏幕上显示字符 ^Z，如图 5.10 的输出所示]

**可移植性提示 5.1** 输入文件结束的按键组合取决于系统。

while 语句（第 57–65 行）获取用户输入。第 57 行的条件调用 Scanner 方法 hasNext 以确定是否有更多数据可输入。如果有更多数据，此方法返回布尔值 true；否则，返回 false。然后将返回值用作 while 语句中条件的值。一旦用户键入文件结束指示符，方法 hasNext 即返回 false。

第 59 行从用户输入一个等级值。第 60 行将 grade 加到 total。第 61 行递增 gradeCounter。该类的 displayGradeReport 方法使用这些值来计算等级的平均值。第 64 行调用该类的 incrementLetterGradeCounter 方法（在第 69–95 行声明），以根据输入的数字等级递增相应的字母等级计数器。

### 方法 incrementLetterGradeCounter

方法 incrementLetterGradeCounter 包含一个 switch 语句（第 72–94 行），用于确定递增哪个计数器。我们假设用户输入了有效的等级

