

## 程序 5-1（续）

```
int number = 1;

while (number <= 5)
{
    cout << "Hello ";
    number = number + 1;
}

cout << "\nThat's all!\n";
return 0;
}
```

## 程序输出

```
Hello Hello Hello Hello Hello
That's all!
```

让我们仔细看看这个程序。在第 7 行，定义了一个整型变量 number 并将其初始化为值 1。在第 9 行，while 循环以以下语句开始：

```
while (number <= 5)
```

此语句测试变量 number，以确定其值是否小于或等于 5。由于条件成立，循环体中的语句（第 11 行和第 12 行）被执行：

```
cout << "Hello ";
number = number + 1;
```

第 11 行的语句打印单词“Hello”。第 12 行的语句给 number 加 1，使其值变为 2。这是循环体中的最后一条语句，因此执行完它后，循环重新开始。它再次测试表达式 number <= 5，由于条件仍然为真，循环体中的语句再次被执行。这个循环重复进行，直到 number 的值等于 6，使得表达式 number <= 5 为假。然后退出循环。如图 5-2 所示。

## 图 5-2

![](img/9245f44394d422ccff065269d9e9978e_271_0.png)

每次循环执行称为一次迭代。在表达式 number <= 5 被测试并发现为假之前，该循环将执行五次迭代，导致循环终止。然后程序在循环后紧随其后的语句处恢复执行。控制循环迭代次数的变量称为循环控制变量。在刚才看到的示例中，number 是循环控制变量。

## while 是预测试循环

while 循环是一个预测试循环。这意味着它在每次迭代之前测试其条件。如果测试表达式一开始就是假的，循环将永远不会迭代。因此，如果你想确保 while 循环至少执行一次，就必须以一种方式初始化相关数据，使测试表达式一开始为真。例如，请注意程序 5-1 第 7 行中 number 变量的定义：

```
int number = 1;
```

number 变量被初始化为值 1。如果 number 被初始化为大于 5 的值，如下面的程序段所示，循环将永远不会执行：

```
int number = 6;
while (number <= 5)
{
    cout << "Hello ";
    number = number + 1;
}
```

## 无限循环

在绝大多数情况下（除极少数情况外），循环必须包含一种终止方式。这意味着循环内部的某些东西最终必须使测试表达式为假。程序 5-1 中的循环在表达式 number <= 5 变为假时停止。

如果循环没有停止的方式，则称为无限循环。无限循环会不断重复，直到程序被中断。以下是一个示例：

```
int number = 1;
while (number < 5)
{
    cout << "Hello ";
}
```

这是一个无限循环，因为它不包含更改 number 变量值的语句。每次测试表达式 number < 5 时，number 的值仍然是 1。

## 注意分号

还可以通过在 while 循环第一行后意外放置分号来创建无限循环。以下是一个示例：

```
int number = 1;
while (number <= 5); // This semicolon is an ERROR!
{
    cout << "Hello ";
    number = number + 1;
}
```

第一行末尾的分号被解释为空语句，并使 while 语句与其后的块断开连接。对编译器而言，这个循环如下所示：

```
while (number <= 5);
```

这个 while 循环将永远继续执行空语句，空语句不做任何事情。程序看起来会“进入太空”，因为没有任何内容可以显示屏幕输出或显示任何活动。

## 不要忘记花括号

如果你编写一个有条件地执行语句块的循环，请不要忘记将所有语句括在一组花括号中。如果意外遗漏了花括号，while 语句将有条件地仅执行紧随其后的那条语句。例如，请看下面的代码。

```
int number = 1;
// This loop is missing its braces!
while (number <= 5)
    cout << "Hello ";
number = number + 1;
```

在这段代码中，while 循环体以 cout 语句结束。增加 number 值的语句不在循环体内，因此 number 的值保持为 1，循环测试条件永远为真。循环将一遍又一遍地打印“Hello”，直到用户停止程序。

## 不要混淆 = 与 ==

循环中另一个常见的陷阱是，当你打算使用 == 运算符时，却意外使用了 = 运算符。下面是一个无限循环，因为测试表达式在每次求值时都将 1 赋给 remainder，而不是测试 remainder 是否等于 1：

```
while (remainder = 1) // Error: Notice the assignment.
{
    cout << "Enter a number: ";
    cin >> num;
    remainder = num % 2;
}
```

请记住，任何非零值都被求值为真。

## 编程风格与 while 循环

有可能创建如下形式的循环：

```
while (number <= 5) { cout << "Hello "; number = number + 1; }
```

但是，请避免这种编程风格。你应该与 while 循环一起使用的编程布局风格与 if 语句类似：

- 如果循环只重复一条语句，它应该出现在 while 语句后面的下一行，并缩进一级。
- 如果循环重复一个语句块，该块应该从 while 语句后面的下一行开始，花括号内的每一行都应缩进。

一般来说，你会发现本章介绍的其他类型的循环也使用类似的布局风格。

既然你了解了 while 循环，让我们看看它如何在有用的情况下使用。程序 5-2 修订了上一章中的程序 4-9，以计算多个学生的等级成绩。

## 程序 5-2

```
// This program uses a loop to compute letter grades for multiple students.
#include <iostream>
using namespace std;

int main()
{
   // Create named constants to hold minimum scores for each letter grade
   const int MIN_A_SCORE = 90,
              MIN_B_SCORE = 80,
              MIN_C_SCORE = 70,
              MIN_D_SCORE = 60,
              MIN_POSSIBLE_SCORE = 0;

   int numStudents,      // The total number of students
       student,          // The current student being processed
       testScore;        // Current student's numeric test score
   char grade;           // Current student's letter grade
   bool goodScore = true;

   // Get the number of students
   cout << "How many students do you have grades for? ";
   cin >> numStudents;

   // Initialize the loop control variable
   student = 1;

   // Loop once for each student
   while (student <= numStudents)
   {
      // Get this student's numeric score
      cout << "\nEnter the numeric test score for student #"
           << student << ": ";
      cin >> testScore;

      // Determine the letter grade
      if (testScore >= MIN_A_SCORE)
         grade = 'A';
      else if (testScore >= MIN_B_SCORE)
         grade = 'B';
      else if (testScore >= MIN_C_SCORE)
         grade = 'C';
      else if (testScore >= MIN_D_SCORE)
         grade = 'D';
      else if (testScore >= MIN_POSSIBLE_SCORE)
         grade = 'F';
      else
         goodScore = false; // The score was below 0
}
```

## 程序 5-2（续）

```
// Display the letter grade
if (goodScore)
    cout << "The letter grade is " << grade << "\n";
else
    cout << "The score cannot be below zero. \n";
// Set student to the next student
student = student + 1;
}
return 0;
}
```

## 程序输出（示例输入以粗体显示）

你有多少名学生的成绩？3[Enter]
请输入学生 #1 的数值测试分数：88[Enter]
等级成绩是 B。
请输入学生 #2 的数值测试分数：70[Enter]
等级成绩是 C。
请输入学生 #3 的数值测试分数：93[Enter]
等级成绩是 A。

让我们来看看程序 5-2 的一些关键特性。while 循环的循环头在第 28 行。循环体（包含每次循环迭代时要执行的语句）位于第 29 行和第 57 行之间的花括号内。循环控制变量是 student，它在循环之前的第 25 行初始化为 1。请注意，该变量在第 56 行（在循环内部）被更改。这一点非常重要。因为它每次循环都会加 1，最终将变大于 numStudents，从而退出循环。虽然循环控制变量的主要目的是控制循环迭代次数，但它也可以用于其他目的。请注意，程序 5-2 如何在第 31 行和第 32 行将其当前值作为用户提示的一部分显示出来。

## 检查点

### 5.1 下面每个 while 循环会显示多少行？

```
int count = 1;
while (count < 5)
{
    cout << "My favorite day is Sunday \n";
    count = count + 1;
}
```

