

需要一个循环来依次输入每次考试的结果。这里预先知道正好有10个考试结果，因此适合使用计数器控制的循环。在循环内部（即嵌套在循环中），if...else语句将确定每个考试结果是及格还是不及格，并递增相应的计数器。前面的伪代码语句的细化如下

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

我们使用空行来隔离if...else控制结构，以提高可读性。伪代码语句

> 显示考试结果摘要并决定是否应支付奖金

可以细化如下：

```
Display the number of passes
Display the number of failures
If more than eight students passed
    Display "Bonus to instructor!"
```

完整的第二次细化出现在图4.15中。空行用于突出While结构以提高可读性。此伪代码现在已足够细化，可转换为C++。

```
1 Initialize passes to zero
2 Initialize failures to zero
3 Initialize student counter to one
4
5 While student counter is less than or equal to 10
6     Prompt the user to enter the next exam result
7     Input the next exam result
8
9     If the student passed
10        Add one to passes
11    Else
12        Add one to failures
13
14    Add one to student counter
15
16 Display the number of passes
17 Display the number of failures
18
19 If more than eight students passed
20 Display "Bonus to instructor!"
```

图4.15 | 考试结果问题的伪代码。

## 转换为类分析

实现该伪代码算法的程序如图4.16所示。此示例不包含类——它只包含一个源代码文件，其中函数main执行应用程序的所有工作。在本章和第3章中，你已经看到由一个类组成的示例（包括该类的头文件和源代码文件），以及另一个用于测试该类的源代码文件。该源代码文件包含函数main，它创建了该类的一个对象并调用其成员函数。偶尔，当试图创建可重用类来演示概念没有意义时，我们将使用完全包含在单个源代码文件的main函数中的示例。

第9–11行和第18行声明并初始化用于处理考试结果的变量。循环程序有时需要在每次重复的开始时进行初始化；这种重新初始化将通过赋值语句执行，而不是在声明中执行，也不是通过将声明移动到循环体内部。

```cpp
// Fig. 4.16: fig04_16.cpp
// Examination-results problem: Nested control statements.
#include <iostream>
using namespace std;

int main()
{
   // initializing variables in declarations  
   unsigned int passes = 0; // number of passes  
   unsigned int failures = 0; // number of failures  
   unsigned int studentCounter = 1; // student counter

   // process 10 students using counter-controlled loop
   while ( studentCounter <= 10 )
   {
      // prompt user for input and obtain value from user
      cout << "Enter result (1 = pass, 2 = fail): ";
      int result = 0; // one exam result (1 = pass, 2 = fail)
      cin >> result; // input result

      // if...else nested in while 
      if ( result == 1 ) // if result is 1,
         passes = passes + 1; // increment passes;
      else // else result is not 1, so
         failures = failures + 1; // increment failures

      // increment studentCounter so loop eventually terminates
      studentCounter = studentCounter + 1;
   } // end while

   // termination phase; display number of passes and failures
   cout << "Passed " << passes << " \nFailed " << failures << endl;

   // determine whether more than eight students passed
   if ( passes > 8 )
      cout << "Bonus to instructor!" << endl;

} // end main
```

图4.16 | 考试结果问题：嵌套控制语句。

输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：2
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：2
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：2
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：2
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：2
及格 6
不及格 4

输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：2
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：1
输入结果（1 = 及格，2 = 不及格）：1
及格 1
不及格 1
奖金归教师！

while语句（第14–29行）循环10次。每次迭代输入并处理一个考试结果。用于处理每个结果的if...else语句（第22–25行）嵌套在while语句中。如果结果是1，if...else语句递增passes；否则，它假设结果是2并递增failures。第28行在再次测试第15行的循环条件之前递增studentCounter。输入10个值后，循环终止，第32行显示及格人数和不及格人数。第35–36行的if语句确定是否有超过八名学生通过考试，如果是，则输出消息"Bonus to instructor!"。
图4.16显示了程序两次样本执行的输入和输出。在第二次样本执行结束时，第35行的条件为真——超过八名学生通过考试，因此程序输出一条消息，表明教师应获得奖金。

## C++11列表初始化

C++11引入了一种新的变量初始化语法。列表初始化（也称为统一初始化）使你可以使用一种语法来初始化任何类型的变量。考虑图4.16的第11行

```
unsigned int studentCounter = 1;
```

在C++11中，你可以这样写

```
unsigned int studentCounter = { 1 };
```

或

```
unsigned int studentCounter{ 1 };
```

花括号（{ 和 }）表示列表初始化器。对于基本类型变量，你只在列表初始化器中放置一个值。对于对象，列表初始化器可以是逗号分隔的值列表，这些值将传递给对象的构造函数。例如，练习3.14要求你创建一个Employee类，它可以表示员工的名、姓和薪水。假设该类定义了一个构造函数，接收名和姓的字符串以及薪水的双精度浮点数，你可以按如下方式初始化Employee对象：

```
Employee employee1{ "Bob", "Blue", 1234.56 };
Employee employee2 = { "Sue", "Green", 2143.65 };
```

对于基本类型变量，列表初始化语法还可防止所谓的缩小转换，这可能导致数据丢失。例如，以前你可以写

```
int x = 12.7;
```

这试图将double值12.7赋给int变量x。double值通过截断浮点部分（.7）转换为int，这会导致信息丢失——即缩小转换。实际赋给x的值是12。许多编译器对此语句生成警告，但仍允许其编译。但是，使用列表初始化，如

```
int x = { 12.7 };
```

或

```
int x { 12.7 };
```

会产生编译错误，从而帮助你避免潜在的微妙逻辑错误。例如，Apple的Xcode LLVM编译器会给出错误

> 类型'double'不能在初始化器列表中缩小为'int'

我们将在后续章节中讨论其他列表初始化器特性。

## 4.11 赋值运算符

C++提供了几个赋值运算符用于缩写赋值表达式。例如，语句

```
c = c + 3;
```

可以使用加法赋值运算符+=缩写为

```
c += 3;
```

