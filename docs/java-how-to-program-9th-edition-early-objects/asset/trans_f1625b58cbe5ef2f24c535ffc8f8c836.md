
顶层实际上是对程序的*完整*表示。不幸的是，顶层很少传达足够的细节来编写 Java 程序。因此，我们现在开始细化过程。我们将顶层分解为一系列较小的任务，并按执行顺序列出这些任务。这得出了以下**第一次细化**：

- 初始化变量
- 输入、求和并计算测验成绩
- 计算并打印班级平均分

此细化仅使用序列结构——列出的步骤应按顺序逐一执行。

> **软件工程观察 4.2**
> 每次细化以及顶层本身都是算法的完整规范——只有细节层次不同。

> **软件工程观察 4.3**
> 许多程序在逻辑上可以分为三个阶段：初始化阶段（初始化变量）；处理阶段（输入数据值并相应调整程序变量）；终止阶段（计算并输出最终结果）。

## 进行第二次细化

前面的软件工程观察通常足以完成自顶向下过程中的第一次细化。要进行下一层次的细化——即**第二次细化**——我们需要确定具体变量。在本示例中，我们需要一个数字的运行总数、已处理数字的计数、一个用于接收用户输入的每个成绩值的变量，以及一个用于保存计算出的平均值的变量。伪代码语句

- 初始化变量

可细化如下：

- 将 total 初始化为零
- 将 counter 初始化为零

只有变量 *total* 和 *counter* 在使用前需要初始化。变量 *average* 和 *grade*（分别用于计算出的平均值和用户输入）无需初始化，因为它们的值会在重新计算或输入时被替换。

伪代码语句

- 输入、求和并计算测验成绩

需要一个重复结构（即循环）来依次输入每个成绩。我们事先不知道要处理多少个成绩，因此将使用哨兵控制的重复。用户一次输入一个成绩。输入最后一个成绩后，用户输入哨兵值。程序在每次输入成绩后测试哨兵值，并在用户输入哨兵值时终止循环。因此，前面伪代码语句的第二次细化如下

```
Prompt the user to enter the first grade
Input the first grade (possibly the sentinel)
While the user has not yet entered the sentinel
Add this grade into the running total
Add one to the grade counter
Prompt the user to enter the next grade
Input the next grade (possibly the sentinel)
```

在伪代码中，我们不在构成 While 结构主体的语句周围使用花括号。我们只需在 While 下方缩进语句，以表明它们属于 While。同样，伪代码只是一种非正式的程序开发辅助工具。

## 伪代码语句

```
Calculate and print the class average
can be refined as follows:
If the counter is not equal to zero
Set the average to the total divided by the counter
Print the average
else
Print "No grades were entered"
```

此处我们仔细测试除以零的可能性——这是一种逻辑错误，如果未被检测到，会导致程序失败或产生无效输出。班级平均分问题的伪代码完整第二次细化如图 4.8 所示。

> 错误预防提示 4.2
> 当对可能为零的表达式进行除法运算时，应测试此情况并对其进行处理（例如，打印错误消息），而不是允许错误发生。

```
1 Initialize total to zero
2 Initialize counter to zero
3
4 Prompt the user to enter the first grade
5 Input the first grade (possibly the sentinel)
6
7 While the user has not yet entered the sentinel
8 Add this grade into the running total
9 Add one to the grade counter
10 Prompt the user to enter the next grade
11 Input the next grade (possibly the sentinel)
12
13 If the counter is not equal to zero
14 Set the average to the total divided by the counter
15 Print the average
16 else
17 Print "No grades were entered"
```

图 4.8 | 带哨兵控制重复的班级平均分问题伪代码算法。

在图 4.5 和图 4.8 中，我们在伪代码中加入了空行和缩进，以使其更易读。空行将算法分为各个阶段并突出控制语句；缩进强调控制语句的主体。

图 4.8 中的伪代码算法解决了更通用的班级平均分问题。该算法在经过两次细化后开发而成。有时还需要更多细化。

> **软件工程观察 4.4**
> 当你将伪代码算法指定得足够详细以便将其转换为 Java 时，即可终止自顶向下、逐步细化的过程。通常，实现 Java 程序然后就很简单了。

> **软件工程观察 4.5**
> 有些程序员不使用伪代码等程序开发工具。他们认为最终目标是在计算机上解决问题，编写伪代码只是推迟最终产出的产生。虽然这对于简单且熟悉的问题可能有效，但在大型复杂项目中可能导致严重错误和延误。

## *在类 GradeBook 中实现哨兵控制的重复*

图 4.9 显示了 Java 类 GradeBook，其中包含方法 determineClassAverage，用于实现图 4.8 的伪代码算法。虽然每个成绩都是整数，但平均值计算可能会产生带小数点的数字——换句话说，是实数（即浮点数）。类型 int 无法表示这样的数字，因此此类使用类型 double 来表示。

```
// Fig. 4.9: GradeBook.java
// GradeBook class that solves the class-average problem using
// sentinel-controlled repetition.

import java.util.Scanner; // program uses class Scanner

public class GradeBook
{
   private String courseName; // name of course this GradeBook represents

   // constructor initializes courseName
   public GradeBook( String name )
   {
      courseName = name; // initializes courseName
   } // end constructor

   // method to set the course name
   public void setCourseName( String name )
   {
      courseName = name; // store the course name
   } // end method setCourseName

   // method to retrieve the course name
   public String getCourseName()
   {

```

**图 4.9** | 使用哨兵控制重复解决班级平均分问题的 GradeBook 类。（第 1 部分，共 3 部分。）

```
25 return courseName;
26 } // end method getCourseName
27
28 // display a welcome message to the GradeBook user
29 public void displayMessage()
30 {
31 // getCourseName gets the name of the course
32 System.out.printf( "Welcome to the grade book for\n%s!\n\n",
33 getCourseName() );
34 } // end method displayMessage
35
36 // determine the average of an arbitrary number of grades
37 public void determineClassAverage()
38 {
39 // create Scanner to obtain input from command window
40 Scanner input = new Scanner( System.in );
41
42 int total; // sum of grades
43 int gradeCounter; // number of grades entered
44 int grade; // grade value
45 double average; // number with decimal point for average
46
47 // initialization phase
48 total = 0; // initialize total
49 gradeCounter = 0; // initialize loop counter
50
51 // processing phase
52 // prompt for input and read grade from user
53 System.out.print( "Enter grade or -1 to quit: " );
54 grade = input.nextInt();
55
56 // loop until sentinel value read from user
57 while ( grade != -1 )
58 {
59 total = total + grade; // add grade to total
60 gradeCounter = gradeCounter + 1; // increment counter
61
62 // prompt for input and read next grade from user
63 System.out.print( "Enter grade or -1 to quit: " );
64 grade = input.nextInt();
65 } // end while
66
67 // termination phase
68 // if user entered at least one grade...
69 if ( gradeCounter != 0 )
70 {
71 // calculate average of all grades entered
72 average = ( double ) total / gradeCounter;
73
74 // display total and average (with two digits of precision)
75 System.out.printf( "\nTotal of the %d grades entered is %d\n",
76 gradeCounter, total );
```
