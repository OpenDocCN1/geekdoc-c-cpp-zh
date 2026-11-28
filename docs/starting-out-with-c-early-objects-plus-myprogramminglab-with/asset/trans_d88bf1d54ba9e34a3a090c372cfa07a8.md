
为了更充分地说明这一点，请参阅程序 4-1。

## 程序 4-1

```
1 // This program displays the values C++ uses to represent true and false.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7    bool trueValue, falseValue;
8    int x = 5, y = 10;
9
10    trueValue = (x < y);
11    falseValue = (y == x);
12
13    cout << "True is " << trueValue << endl;
14    cout << "False is " << falseValue << endl;
15
16    return 0;
17 }
```

## 程序输出

```
True is 1
False is 0
```

让我们更仔细地检查包含关系表达式的语句：

```
trueValue = (x < y);
falseValue = (y == x);
```

这些语句可能看起来很奇怪，因为它们将比较的值赋给变量。在第一条语句中，变量 trueValue 被赋予 x < y 的结果。因为 x 小于 y，该表达式为真，变量 trueValue 被赋予一个非零值。在第二条语句中，表达式 y == x 为假，因此变量 falseValue 被设置为 0。

编写此类语句时，大多数程序员会将关系表达式用括号括起来，如上所示，以使其更清晰。

然而，实际上并不需要括号，因为即使没有它们，关系运算也会在赋值运算执行之前进行。这是因为关系运算符的优先级高于赋值运算符。同样，算术运算符的优先级也高于关系运算符。

语句

```
result = x < y - 8;
```

等效于语句

```
result = x < (y - 8);
```

在两种情况下，y - 8 都会首先被求值。然后将此值与 x 进行比较。不过，请注意第二条语句清晰得多。当算术表达式的结果将用于关系表达式时，最好始终在算术表达式周围加上括号。

表 4-3 显示了包含关系表达式的其他语句示例。

| 语句 | 结果 |
| :--- | :--- |
| z = x < y | z 被赋值为 0，因为 x 不小于 y。 |
| cout << (x > y); | 显示 1，因为 x 大于 y。 |
| z = (x >= y); | z 被赋值为 1，因为 x 大于或等于 y。 |
| cout << (x <= y); | 显示 0，因为 x 不小于或等于 y。 |
| z = (y != x); | z 被赋值为 1，因为 y 不等于 x。 |
| cout << (x == (y + 3)); | 显示 1，因为 x 等于 y + 3。 |

关系运算符之间也有优先级顺序。用于测试相等或不相等的两个运算符（== 和 !=）彼此具有相同的优先级。其他四个用于测试相对大小的关系运算符彼此也具有相同的优先级。这四个相对关系运算符的优先级高于两个相等关系运算符。表 4-4 显示了关系运算符的优先级。

| > >= < <= |
| :--- |
| == != |

这是此规则的应用示例。如果 a = 9，b = 24，c = 0，则以下语句显示 1。

```
cout << (c == a > b);
```

由于该表达式中运算符的相对优先级，a > b 会首先被求值。因为 9 不大于 24，所以它求值为 false，即 0。然后求值 c == 0。因为 c 确实等于 0，所以它求值为 true，即 1。因此，1 被插入输出流并打印。

在本章的其余部分中，您将看到如何通过在根据比较结果采取行动的语句中使用关系表达式，从关系表达式中获得最大收益。

![](img/9245f44394d422ccff065269d9e9978e_185_0.png)

## 检查点

4.1 假设 x 为 5，y 为 6，z 为 8，请指示下列每个关系表达式是真还是假：

- A) x == 5
- B) 7 <= (x + 2)
- C) z > 4
- D) (2 + x) != y
- E) z != 4
- F) x >= 0
- G) x <= (y * 2)

4.2 请指示下列关于关系表达式的每个陈述是正确还是错误。
- A) x <= y 与 y > x 相同。
- B) x != y 与 y >= x 相同。
- C) x >= y 与 y <= x 相同。

4.3 用 yes 或 no 回答以下问题。
- A) 如果 x > y 为真，且 x < z 也为真，这是否意味着 y < z 为真？
- B) 如果 x >= y 为真，且 z == x 也为真，这是否意味着 z == y 为真？
- C) 如果 x != y 为真，且 x != z 也为真，这是否意味着 z != y 为真？

4.4 以下程序段将显示什么？
int a = 0, b = 2, x = 4, y = 0;
cout << (a == b) << " " << (a != y) << " " << (b <= x) << " " << (y > a) << endl;

## 4.2 if 语句

> 概念：if 语句可以在特定条件下才使其他语句执行。

您可以将过程式程序中的语句视为沿着道路行走时采取的单个步骤。要到达目的地，您必须从头开始，一步一步地执行每个步骤，直到到达目的地。您迄今编写的程序就像程序要遵循的一条“执行路径”。

## 图 4-1

![](img/9245f44394d422ccff065269d9e9978e_186_0.png)

// A program to calculate the area of a rectangle
#include <iostream>
using namespace std;
int main()
{
   int length, width, area;
   cout << "Enter the length of the rectangle: ";
   cin >> length;
   cout << "Enter the width of the rectangle: ";
   cin >> width;
   area = length * width;
   cout << "The area is: " << area << endl;
   return 0;
}

图 4-1 中的代码类型称为*序列结构*，因为语句按顺序一个接一个地执行，而不会分支到另一个方向。然而，程序通常需要不止一条执行路径。许多算法要求程序仅在特定情况下执行某些语句。这可以通过*决策结构*来实现。

在决策结构的最简单形式中，只有在存在特定条件时才会执行一个动作或一组动作。如果条件不存在，则不执行这些动作。图 4-2 中的流程图显示了决策结构的逻辑。菱形符号表示是/否问题或真/假条件。如果问题的答案是 yes（或条件为真），程序流程遵循一条路径，导致执行这些动作。如果问题的答案是 no（或条件为假），程序流程遵循另一条路径，跳过这些动作。

## 图 4-2

![](img/9245f44394d422ccff065269d9e9978e_187_0.png)

在流程图中，“穿外套”、“戴帽子”和“戴手套”这些动作仅在室外寒冷时执行。如果室外不寒冷，则跳过这些动作。这些动作是*有条件执行*的，因为它们仅在存在某个条件（室外寒冷）时才执行。

我们每天都会进行这样的心理测试。以下是一些其他示例：

- 如果汽油不足，请在加油站停车加油。
- 如果室外下雨，请进屋。
- 如果你饿了，就找点吃的。

在 C++ 中，编码决策结构最常用的方法是使用 *if* 语句。图 4-3 显示了 *if* 语句的一般格式以及直观描述其工作原理的流程图。

## 图 4-3

![](img/9245f44394d422ccff065269d9e9978e_188_0.png)

请注意，if 构造体内的语句包含在一组花括号中。这创建了 C++ 所称的块，并让编译器知道哪些语句与 if 相关联。左花括号必须位于 if 条件之后且位于主体中第一条语句之前。然而，在遵循此要求的同时，不同的程序员会选择不同的位置来放置它。图 4-3 显示了两种最常见的位置。本书使用左侧所示的形式。您的教师会告诉您他或她希望您使用哪种形式。

程序 4-2 说明了 if 语句的用法。用户输入三个考试分数，程序计算它们的平均值。如果平均值等于 100，程序会祝贺用户获得满分。

## 程序 4-2

```
// This program correctly averages 3 test scores.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int score1, score2, score3;
   double average;

   // Get the three test scores
   cout << "Enter 3 test scores and I will average them: ";
   cin >> score1 >> score2 >> score3;

   // Calculate and display the average score
   average = (score1 + score2 + score3) / 3.0;
   cout << fixed << showpoint << setprecision(1);
   cout << "Your average is " << average << endl;

   // If the average equals 100, congratulate the user
   if (average == 100)
   {
      cout << "Congratulations! ";
      cout << "That's a perfect score!\n";
   }

   return 0;
}
