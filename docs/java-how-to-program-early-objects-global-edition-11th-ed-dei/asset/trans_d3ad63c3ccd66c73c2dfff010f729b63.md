
让我们从顶部的表示开始，进行自顶向下、逐步细化：

```
Analyze exam results and decide whether a bonus should be paid
```

再次强调，顶部是程序的完整表示，但在伪代码能自然演变为 Java 程序之前，可能需要进行多次细化。

我们的第一次细化是

```
Initialize variables
Input the 10 exam results, and count passes and failures
Print a summary of the exam results and decide whether a bonus should be paid
```

同样，尽管我们已有程序的完整表示，但仍需进一步细化。我们现在确定具体变量。需要计数器来记录及格和不及格的人数，需要一个计数器来控制循环过程，还需要一个变量来存储用户输入。存储用户输入的变量在算法开始时不进行初始化，因为其值在循环的每次迭代中输入。

伪代码语句

```
Initialize variables
```

可以细化如下：

```
Initialize passes to zero
Initialize failures to zero
Initialize student counter to one
```

请注意，算法开始时只初始化计数器。

伪代码语句

```
Input the 10 exam results, and count passes and failures
```

需要一个循环来依次输入每次考试的结果。我们预先知道正好有 10 个考试结果，因此计数器控制的循环很合适。在循环内部（即嵌套在循环中），双选择结构将确定每个考试结果是及格还是不及格，并递增相应的计数器。前述伪代码语句的细化如下：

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

我们使用空行来隔离 if...else 控制结构，以提高可读性。

伪代码语句

```
Print a summary of the exam results and decide whether a bonus should be paid
```

可以细化如下：

```
Print the number of passes
Print the number of failures
If more than eight students passed
Print "Bonus to instructor!"
```

## 伪代码的完整第二次细化及转换为类分析

完整的第二次细化如图 4.11 所示。空行也用于隔离 While 结构，以提高程序可读性。此伪代码现在已足够细化，可转换为 Java。

```
1 Initialize passes to zero
2 Initialize failures to zero
3 Initialize student counter to one
4
5 While student counter is less than or equal to 10
6 Prompt the user to enter the next exam result
7 Input the next exam result
8
9 If the student passed
10 Add one to passes
11 Else
12 Add one to failures
13
14 Add one to student counter
15
16 Print the number of passes
17 Print the number of failures
18
19 If more than eight students passed
20 Print "Bonus to instructor!"
```

图 4.11 | 考试结果问题的伪代码。

实现伪代码算法的 Java 类及两个示例执行如图 4.12 所示。main 中的第 11–13 行和第 19 行声明了用于处理考试结果的变量。

> **错误预防提示 4.5**
> 
> 在声明局部变量时对其进行初始化，有助于避免因尝试使用未初始化的变量而可能产生的任何编译错误。虽然 Java 不要求将局部变量初始化合并到声明中，但它要求在局部变量的值用于表达式之前必须对其进行初始化。

while 语句（第 16–31 行）循环 10 次。在每次迭代期间，循环输入并处理一个考试结果。请注意，用于处理每个结果的 if...else 语句（第 22–27 行）嵌套在 while 语句中。如果结果为 1，if...else 语句递增 passes；否则，它假设结果为 2 并递增 failures。第 30 行在循环条件在第 16 行再次测试之前递增 studentCounter。输入 10 个值后，循环终止，第 34 行显示及格和不及格的人数。第 37–39 行的 if 语句确定是否有超过八名学生通过考试，如果是，则输出消息“Bonus to instructor!”。图 4.12 显示了程序两次示例执行的输入和输出。在第一次执行中，main 方法第 37 行的条件为真——超过八名学生通过考试，因此程序输出一条消息来奖励教师。

```
// Fig. 4.12: Analysis.java
// Analysis of examination results using nested control statements.
import java.util.Scanner; // class uses class Scanner

public class Analysis {
   public static void main(String[] args) {
      // create Scanner to obtain input from command window
      Scanner input = new Scanner(System.in);

      // initializing variables in declarations
      int passes = 0;
      int failures = 0;
      int studentCounter = 1;

      // process 10 students using counter-controlled loop
      while (studentCounter <= 10) {
         // prompt user for input and obtain value from user
         System.out.print("Enter result (1 = pass, 2 = fail): ");
         int result = input.nextInt();

         // if...else is nested in the while statement
         if (result == 1) { // if...else
            passes = passes + 1;
         } // end if
         else { // nested else
            failures = failures + 1;
         } // end else

         // increment studentCounter so loop eventually terminates
         studentCounter = studentCounter + 1;
      } // end while

      // termination phase; prepare and display results
      System.out.printf("Passed: %d\nFailed: %d\n", passes, failures);

      // determine whether more than 8 students passed
      if (passes > 8) {
         System.out.println("Bonus to instructor!");
      } // end if
   } // end main
} // end class Analysis
```

```
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 2
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Passed: 9
Failed: 1
Bonus to instructor!
```

```
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 2
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 2
Enter result (1 = pass, 2 = fail): 2
Enter result (1 = pass, 2 = fail): 2
Enter result (1 = pass, 2 = fail): 2
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Enter result (1 = pass, 2 = fail): 1
Passed: 6
Failed: 4
```

图 4.12 | 使用嵌套控制语句分析考试结果。（第 2 部分，共 2 部分。）

## 4.12 复合赋值运算符

复合赋值运算符使您能够缩写赋值表达式。例如，您可以缩写语句

```
c = c + 3; // adds 3 to c
```

使用加法赋值运算符 +=，如下所示

```
c += 3; // adds 3 to c more concisely
```

+= 运算符将其右侧表达式的值加到其左侧变量的值，并将结果存储在左侧变量中。因此，赋值表达式 c += 3 将 3 加到 c。一般来说，诸如

```
variable = variable operator expression;
```

其中 variable 是二元运算符 +、-、*、/ 或 %（或我们在文中稍后讨论的其他运算符）之一，相同的变量名可以写成形式

```
variable operator= expression;
```

图 4.13 显示了算术复合赋值运算符、使用运算符的示例表达式以及运算符功能的说明。请务必完成自测练习 4.1(h)，以了解复合赋值运算符的一个微妙特性。
