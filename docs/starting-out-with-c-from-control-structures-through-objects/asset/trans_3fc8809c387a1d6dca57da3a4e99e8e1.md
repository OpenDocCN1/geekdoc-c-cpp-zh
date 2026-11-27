

在此语句中，x 和 y 的和会像 if 语句中的任何其他值一样进行测试：0 为假，所有其他值均为真。你也可以使用函数调用的返回值作为条件表达式。下面是一个使用 pow 函数的示例：

```
if (pow(a, b))
    cout << "It is True!";
```

这个 if 语句使用 pow 函数将 a 的 b 次方计算出来。如果结果不是 0，则执行 cout 语句。这是一种强大的编程技术，你将在第 6 章中了解更多相关内容。

## 不要混淆 == 与 =

前面你曾看到过警告，不要将相等运算符（==）与赋值运算符（=）混淆，如下面的语句所示：

```
if (x = 2)
    cout << "It is Here!";
```

上面的语句并不判断 x 是否等于 2，而是将 2 赋值给 x！此外，cout 语句将始终被执行，因为表达式 x = 2 始终为真。

之所以会这样，是因为赋值表达式的值是被赋给 = 运算符左侧变量的值。这意味着表达式 x = 2 的值是 2。由于 2 是非零值，if 语句会将其解释为真条件。程序 4-5 是程序 4-2 的一个版本，试图测试完美平均分 100。然而，if 语句中错误地使用了 = 运算符。

## 程序 4-5

```
// This program averages 3 test scores. The if statement
// uses the = operator, but the == operator was intended.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int score1, score2, score3; // To hold three test scores
   double average; // To hold the average score

   // Get the three test scores.
   cout << "Enter 3 test scores and I will average them ";
   cin >> score1 >> score2 >> score3;

   // Calculate and display the average score.
   average = (score1 + score2 + score3) / 3.0;
   cout << fixed << showpoint << setprecision(1);
   cout << "Your average is " << average << endl;
```

## 程序 4-5（续）

```
21 // Our intention is to congratulate the user
22 // for having a perfect score. But, this doesn't work.
23 if (average = 100) // WRONG! This is an assignment!
24 cout << "Congratulations! That's a perfect score!\n";
25 return 0;
26 }
```

### 程序输出（示例输入以粗体显示）

输入三个考试成绩，我来帮你计算平均分 80 90 70 [Enter]
你的平均分是 80.0
恭喜！这是一个完美的分数！

无论平均分是多少，该程序都会打印祝贺用户获得满分的消息。

## 检查点

- 4.5 编写一个 if 语句，实现以下逻辑：如果变量 x 等于 20，则将 0 赋值给变量 y。

- 4.6 编写一个 if 语句，实现以下逻辑：如果变量 price 大于 500，则将 0.2 赋值给变量 discountRate。

- 4.7 编写一个 if 语句，如果 hours 大于 40，则将 payRate 乘以 1.5。

- 4.8 判断正误：下面两个 if 语句执行相同的操作。
```
if (sales > 10000)
    commissionRate = 0.15;

if (sales > 10000) commissionRate = 0.15;
```

- 4.9 判断正误：下面两个 if 语句执行相同的操作。
```
if (calls == 20)
    rate = 0.5;

if (calls == 20)
    rate *= 0.5;
```

## 4.3 扩展 if 语句

> 概念：if 语句可以有条件地执行用大括号括起来的一组语句。

如果你希望 if 语句有条件地执行一组语句，而不仅仅是一行，该怎么办？例如，如果考试平均分程序在达到高分时需要使用多个 cout 语句，该怎么办？答案是将所有有条件执行的语句都放在一组大括号内。格式如下：

```
if (expression)
{
   statement;
   statement;
   // Place as many statements here as necessary.
}
```

程序 4-6 是考试平均分程序的另一个修改版本，演示了这种类型的 if 语句。

## 程序 4-6

```
1 // This program averages 3 test scores.
2 // It demonstrates an if statement executing
3 // a block of statements.
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10 const int HIGH_SCORE = 95; // A high score is 95 or greater
11 int score1, score2, score3; // To hold three test scores
12 double average; // To hold the average score
13
14 // Get the three test scores.
15 cout << "Enter 3 test scores and I will average them ";
16 cin >> score1 >> score2 >> score3;
17
18 // Calculate and display the average score.
19 average = (score1 + score2 + score3) / 3.0;
20 cout << fixed << showpoint << setprecision(1);
21 cout << "Your average is " << average << endl;
22
23 // If the average is high, congratulate the user.
24 if (average > HIGH_SCORE)
25 {
26 cout << "Congratulations!\n";
27 cout << "That's a high score.\n";
28 cout << "You deserve a pat on the back!\n";
29 }
30
31 return 0;
}
```

### 程序输出（示例输入以粗体显示）

输入 3 个考试成绩，我来帮你计算平均分 100 100 100 [Enter]
你的平均分是 100.0
恭喜！
这是一个高分。
你值得受到表扬！
(程序输出继续)

## 程序 4-6（续）

```
Program Output with Different Example Input Shown in Bold
Enter 3 test scores and I will average them 80 90 70 [Enter]
Your average is 80.0
```

当平均分大于 95 时，程序 4-6 会打印更详细的消息。if 语句被扩展为在 highScore 为真时执行三个 cout 语句。将一组语句括在一组大括号内会创建一个代码块。if 语句会按语句出现的顺序执行块中的所有语句，仅在 average 大于 95 时执行。否则，将跳过该块。

请注意，大括号内的所有语句都有缩进。与之前一样，这在视觉上将缩进的语句与未缩进的行分开，使它们更明显地属于 if 语句。

> 注意：只要程序中有代码块，大括号内的所有语句都应该缩进。

## 不要忘记大括号！

如果你打算使用 if 语句有条件地执行一组语句，请不要忘记大括号。请记住，没有大括号，if 语句只会执行紧随其后的那条语句。程序 4-7 展示了考试平均分程序，其中 if 语句块的大括号被不小心遗漏了。

## 程序 4-7

```
1 // This program averages 3 test scores. The braces
2 // were inadvertently left out of the if statement.
3
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10 const int HIGH_SCORE = 95; // A high score is 95 or greater
11 int score1, score2, score3; // To hold three test scores
12 double average; // To hold the average score
13
14 // Get the three test scores.
15 cout << "Enter 3 test scores and I will average them ";
16 cin >> score1 >> score2 >> score3;
17
18 // Calculate and display the average score.
19 average = (score1 + score2 + score3) / 3.0;
20 cout << fixed << showpoint << setprecision(1);
21 cout << "Your average is " << average << endl;
// ERROR! This if statement is missing its braces!
if (average > HIGH_SCORE)
    cout << "Congratulations!\n";
cout << "That's a high score.\n";
cout << "You deserve a pat on the back!\n";
return 0;
}
```

### 程序输出（示例输入以粗体显示）

输入 3 个考试成绩，我来帮你计算平均分 80 90 70 [Enter]
你的平均分是 80
这是一个高分。
你值得受到表扬！

第 25 行和第 26 行的 cout 语句将始终被执行，即使 average 不大于 95。因为大括号已被移除，if 语句只控制第 24 行的执行。图 4-5 对此进行了说明。

### 图 4-5

![](img/cb50af9c16179642c9b2f83307a76847_192_0.png)

## 检查点

www.myprogramminglab.com

- 4.10 编写一个 if 语句，实现以下逻辑：如果变量 sales 大于 50,000，则将 0.25 赋值给变量 commissionRate，并将 250 赋值给变量 bonus。

- 4.11 下面的代码片段在语法上是正确的，但似乎包含一个逻辑错误。你能找出这个错误吗？

```
if (interestRate > .07)
    cout << "That account earns a $10 bonus.\n";
    balance += 10.0;
```

