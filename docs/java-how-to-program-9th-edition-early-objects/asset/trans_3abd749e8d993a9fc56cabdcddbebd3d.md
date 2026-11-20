

控制语句可以一个接一个地堆叠（按顺序）。在这个案例研究中，我们将探讨控制语句连接的唯一其他结构化方式——即，通过**嵌套**一个控制语句在另一个之中：

考虑以下问题陈述：

一所大学提供一门课程，帮助学生准备房地产经纪人州执照考试。去年，完成这门课程的十名学生参加了考试。大学想知道其学生在考试中的表现如何。你被要求编写一个程序来汇总结果。你得到了这10名学生的名单。每个名字旁边写着一个1，如果学生通过了考试，或者一个2，如果学生不及格。

你的程序应按以下方式分析考试结果：

- 1. 输入每个测试结果（即，1或2）。每次程序请求另一个测试结果时，在屏幕上显示消息 "Enter result"。
- 2. 统计每种类型的测试结果数量。
- 3. 显示测试结果摘要，指示通过考试的学生人数和不及格的人数。
- 4. 如果超过八名学生通过了考试，打印消息 "Bonus to instructor!"。

仔细阅读问题陈述后，我们做出以下观察：

- 1. 程序必须处理10名学生的测试结果。可以使用计数器控制循环，因为测试结果的数量事先已知。
- 2. 每个测试结果都有一个数值——要么是1，要么是2。每次读取测试结果时，程序必须确定它是1还是2。我们在算法中测试1。如果数字不是1，我们假设它是2。（练习4.24考虑此假设的后果。）
- 3. 使用两个计数器来跟踪考试结果——一个用于统计通过考试的学生人数，一个用于统计不及格的人数。
- 4. 程序处理完所有结果后，必须决定是否超过八名学生通过了考试。

让我们继续进行自顶向下、逐步细化。我们从顶层的伪代码表示开始：

```
Analyze exam results and decide whether a bonus should be paid
```

再次强调，顶层是程序的完整表示，但在伪代码能够自然演变为Java程序之前，可能需要进行多次细化。

我们的第一次细化是

```
Initialize variables
Input the 10 exam results, and count passes and failures
Print a summary of the exam results and decide whether a bonus should be paid
```

同样，尽管我们有整个程序的完整表示，但仍需进一步细化。我们现在确定具体变量。需要计数器来记录通过和不及格的数量，一个计数器将用于控制循环过程，并且需要一个变量来存储用户输入。存储用户输入的变量在算法开始时*不*初始化，因为其值在循环的每次迭代中从用户处读取。

### 伪代码语句

### 初始化变量

可以细化为以下内容：

```
Initialize passes to zero
Initialize failures to zero
Initialize student counter to one
```

请注意，只有计数器在算法开始时被初始化。

### 伪代码语句

### 输入10个考试结果，并统计通过和不及格的数量

需要一个循环来依次输入每次考试的结果。我们事先知道正好有10个考试结果，因此计数器控制循环是合适的。在循环内部（即，*嵌套*在循环中），双选择结构将确定每个考试结果是通过还是不及格，并递增相应的计数器。前面的伪代码语句的细化如下：

```
While student counter is less than or equal to 10
    Prompt the user to enter the next exam result
    Input the next exam result
    If the student passed
        Add one to passes
    Else
        Add one to failures
    Add one to student counter
```

我们使用空行来隔离If...Else控制结构，这提高了可读性。

### 伪代码语句

### 打印考试结果摘要并决定是否应支付奖金

可以细化为以下内容：

```
Print the number of passes
Print the number of failures
If more than eight students passed
    Print "Bonus to instructor!"
```

## 伪代码的完整第二次细化及转换为类分析

完整的第二次细化出现在图4.11中。请注意，空行也用于设置While结构以提高程序可读性。此伪代码现在已足够细化，可转换为Java。

实现伪代码算法的Java类和两个示例执行如图4.12所示。main的第13–16行声明了类Analysis的方法processExamResults用于处理考试结果的变量。其中几个声明使用了Java将变量初始化合并到声明中的能力（passes被赋值为0，failures为0，studentCounter为1）。循环程序可能需要在每次重复开始时进行初始化——通常通过赋值语句而不是在声明中执行。

> 错误预防提示4.3 在声明局部变量时对其进行初始化有助于避免因尝试使用未初始化变量而可能出现的任何编译错误。虽然Java不要求将局部变量初始化合并到声明中，但它要求在局部变量的值用于表达式之前对其进行初始化。

while语句（第19–33行）循环10次。在每次迭代期间，循环输入并处理一个考试结果。请注意，if...else语句（第26–29行，用于处理每个结果）嵌套在while语句中。如果结果是1，if...else语句递增passes；否则，它假设结果是2并递增failures。第32行在循环条件在第19行再次测试之前递增studentCounter。输入10个值后，循环终止，第36行显示通过和不及格的数量。第39–40行的if语句确定是否超过八名学生通过了考试，如果是，则输出消息 "Bonus to instructor!"。

```
// Fig. 4.12: Analysis.java
// Analysis of examination results using nested control statements.
import java.util.Scanner; // class uses class Scanner
```

图4.12 | 使用嵌套控制语句分析考试结果。（第1部分，共3部分。）

```
public class Analysis
{
   public static void main( String[] args )
   {
      // create Scanner to obtain input from command window
      Scanner input = new Scanner( System.in );

      // initializing variables in declarations
      int passes = 0; // number of passes
      int failures = 0; // number of failures
      int studentCounter = 1; // student counter
      int result; // one exam result (obtains value from user)

      // process 10 students using counter-controlled loop
      while ( studentCounter <= 10 )
      {
         // prompt user for input and obtain value from user
         System.out.print( "Enter result (1 = pass, 2 = fail): " );
         result = input.nextInt();

         // if...else is nested in the while statement
         if ( result == 1 ) // if result 1,
            passes = passes + 1; // increment passes;
         else // else result is not 1, so
            failures = failures + 1; // increment failures

         // increment studentCounter so loop eventually terminates
         studentCounter = studentCounter + 1;
      } // end while

      // termination phase; prepare and display results
      System.out.printf( "Passed: %d\nFailed: %d\n", passes, failures );

      // determine whether more than 8 students passed
      if ( passes > 8 )
         System.out.println( "Bonus to instructor!" );
   } // end main
} // end class Analysis
```

```
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 2
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 2
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Passed: 9
Failed: 1
Bonus to instructor!
```

