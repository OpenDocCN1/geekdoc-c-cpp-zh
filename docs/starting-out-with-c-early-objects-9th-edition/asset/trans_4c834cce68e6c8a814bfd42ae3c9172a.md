

## 程序 4-4（续）

```
21 else
22 {
23     cout << "Division by zero is not possible.\n";
24     cout << "Please run the program again and enter "
25     << "a number other than zero.\n";
26 }
27 return 0;
28 }
```

### 程序输出（示例输入以粗体显示）

Enter two numbers: 10 0[Enter]
Division by zero is not possible.
Please run the program again and enter a number other than zero.

请注意程序 4-4 的第 15 行如何测试 num2 的值。如果用户输入的不是零，则执行由 if 控制的行，从而允许执行除法并显示结果。但是，如果用户为 num2 输入零，则改为执行由 else 控制的行，从而显示一条错误消息。还请注意第 22 行和第 26 行的花括号。与 if 构造的 if 部分一样，如果希望在 else 部分执行多条语句，则这些语句必须放在一组花括号内。否则，else 只控制这一条语句。

## 比较浮点数

测试浮点数是否相等有时会产生错误的结果。由于精度不足或舍入误差，一个在数学上应该等于另一个数的数可能并不相等。在程序 4-5 中，数字 6 乘以 0.666667（即 2/3 的十进制版本）。当然，6 乘以 2/3 等于 4。然而，程序却不这么认为。

## 程序 4-5

```
1 // This program demonstrates how a lack of precision in
2 // floating-point numbers can make equality comparisons unreliable.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8     double result = .666667 * 6.0;

9
10 // 2/3 of 6 should be 4 and, if you print result, 4 is displayed.
11 cout << "result = " << result << endl;

12
13 // However, internally result is NOT precisely equal to 4.
14 if (result == 4.0)
15     cout << "result DOES equal 4!" << endl;
16 else
17     cout << "result DOES NOT equal 4!" << endl;

18
19     return 0;
20 }
```

### 程序输出

```
result = 4
result DOES NOT equal 4!
```

通常，result 中的值将是一个略小于 4 的数，例如 3.999996。为了防止出现此类错误，在使用浮点数时，最好坚持使用大于和小于比较。例如，不要测试结果是否等于 4.0，而是可以测试它是否非常接近 4.0。程序 4-6 演示了这种技术。

## 程序 4-6

```
1 // This program demonstrates how to safely test a floating-point number
2 // to see if it is, for all practical purposes, equal to some value.
3 #include <iostream>
4 #include <cmath>
5 using namespace std;
6
7 int main()
8 {
9    double result = .666667 * 6.0;

10
11   // 2/3 of 6 should be 4 and, if you print result, 4 is displayed.
12   cout << "result = " << result << endl;

13
14   // However, internally result is NOT precisely equal to 4.
15   // So test to see if it is "close" to 4.
16   if (abs(result - 4.0) < .0001)
17      cout << "result DOES equal 4!" << endl;
18   else
19      cout << "result DOES NOT equal 4!" << endl;

20
21   return 0;
22 }
```

### 程序输出

```
result = 4
result DOES equal 4!
```

程序的第 16 行使用了在第 3 章中介绍的 abs 函数。请回顾，它返回参数的绝对值。通过使用它，我们确保如果 result 与 4.0 之间的差小于 .0001，则测试条件为真，无论 result 比 4.0 小一点点还是大一点点。

## 检查点

- 4.12 编写一个 if/else 语句，将 0.10 赋值给 commission，除非 sales 大于或等于 50,000.00，在这种情况下，它将 0.20 赋值给 commission。
- 4.13 编写一个 if/else 语句，如果 y 等于 100，则将 1 赋值给 x。否则，它应将 0 赋值给 x。
- 4.14 编写一个 if/else 语句，如果布尔标志变量 prepaid 为 true，则将 .10 赋值给变量 discount，如果 prepaid 为 false，则将 0.0 赋值给 discount。
- 4.15 判断正误：以下 if/else 语句会产生相同的输出。
  - A) if (x > y)
      cout << "x is greater than y.\n";
      else
      cout << "x is not greater than y.\n";
  - B) if (x <= y)
      cout << "x is not greater than y.\n";
      else
      cout << "x is greater than y\n";
- 4.16 下面右侧所示的 if/else 语句是否与左侧所示的两个独立 if 语句的功能完全相同？

```
if (x < y)
    cout << 1;
if (x > y)
    cout << 2;

if (x < y)
    cout << 1;
else
    cout << 2;
```

## 4.4 if/else if 语句

概念：if/else if 语句是一串 if 语句。它们一个接一个地执行测试，直到其中一个被发现为真。

我们通过使用一组不同但相关的规则来做出某些心理决策。例如，我们可以通过查阅以下规则来决定穿什么类型的外套或夹克：

- 如果天气非常冷，穿厚外套，
- 否则，如果天气凉爽，穿轻便夹克，
- 否则，如果有风，穿防风外套，
- 否则，如果天气炎热，不穿夹克。

这些规则的目的是确定穿哪种类型的外衣。如果天气冷，第一条规则规定必须穿厚外套。然后忽略所有其他规则。但是，如果第一条规则不适用（如果天气不冷），则查阅第二条规则。如果该规则不适用，则查阅第三条规则，以此类推。这些规则的连接方式非常重要。如果单独查阅这些规则，我们可能会穿错夹克出门，或者可能穿多于一件夹克。例如，如果有风，第三条规则说要穿防风外套。如果既有风又非常冷怎么办？我们会穿防风外套吗？厚外套吗？还是两件都穿？由于查阅规则的顺序，第一条规则将确定需要穿厚外套。不会查阅第三条规则，我们会穿着最合适的衣服出门。

### 视频笔记

使用 if/else if 语句

这种决策方式在编程中也非常常见。在 C++ 中，可以通过 if/else if 语句来实现。图 4-5 显示了其格式以及直观描述其工作原理的流程图。

### 图 4-5

![](img/b0fd593dc94af7459b788a558d2ae110_210_0.png)

这种结构就像一串 if/else 语句。一个语句的 else 部分与另一个语句的 if 部分相连。以这种方式组合在一起时，if/else 链就变成了一条长语句。程序 4-7 显示了一个示例。程序要求用户输入一个数字测试分数，并显示获得的字母等级。

## 程序 4-7

```
1 // This program uses an if/else if statement to assign a
2 // letter grade of A, B, C, D, or F to a numeric test score.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8    // Create named constants to hold minimum
9    // scores required for each letter grade.
const int MIN_A_SCORE = 90,
    MIN_B_SCORE = 80,
    MIN_C_SCORE = 70,
    MIN_D_SCORE = 60;

int testScore; // Holds a numeric test score
char grade; // Holds a letter grade

// Get the numeric score
cout << "Enter your numeric test score and I will\n";
cout << "tell you the letter grade you earned: ";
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
else if (testScore >= 0)
    grade = 'F';

// Display the letter grade
cout << "Your grade is " << grade << ".\n";

return 0;
}
```

### 程序输出（示例输入以粗体显示）

Enter your numeric test score and I will
tell you the letter grade you earned: 88[Enter]
Your grade is B.

与其他形式的 if 语句一样，在 if/else if 中，当条件执行块包含多条语句时，需要使用花括号。否则，花括号是可选的。因为程序 4-7 中每个条件执行的代码块只包含一条语句，所以未使用花括号。

if/else if 语句有许多值得注意的特征。让我们分析它在程序 4-7 中的工作原理。首先，在第 24 行测试关系表达式 testScore >= MIN_A_SCORE。

```
if (testScore >= MIN_A_SCORE)
    grade = 'A';
```

