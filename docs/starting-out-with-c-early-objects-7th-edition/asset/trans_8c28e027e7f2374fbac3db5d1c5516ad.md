

这些语句可能看起来很奇怪，因为它们正在将比较的值赋给变量。在第一条语句中，变量 `trueValue` 被赋予 `x < y` 的结果。因为 `x` 小于 `y`，表达式为真，变量 `trueValue` 被赋予非零值。在第二条语句中，表达式 `y == x` 为假，因此变量 `falseValue` 被设置为 0。

编写此类语句时，大多数程序员会像上面所示，将关系表达式用括号括起来，以便更清晰。

然而，括号并非实际必需，因为即使没有它们，关系运算也会在赋值运算执行之前进行。这是因为关系运算符的优先级高于算术运算符。同样，算术运算符的优先级高于关系运算符。

## 该语句

```
result = x < y - 8;
```

与以下语句等价

```
result = x < (y - 8);
```

在两种情况下，都会先求值 `y - 8`。然后将此值与 `x` 进行比较。不过，请注意第二条语句清晰得多。当表达式的结果将用于关系表达式时，最好始终在表达式周围加上括号。

## 表 4-3 包含关系表达式的语句（假设 x 为 10，y 为 7，z 为 int 或 bool。）

| 语句 | 结果 |
|---|---|
| `a == b` | `a 被赋值为 0，因为 a 不小于 b。` |
| `cout << (a > y)` | `显示 1，因为 a 大于 y。` |
| `x = (k > j)` | `x 被赋值为 1，因为 k 大于或等于 y。` |
| `cout << (a == y)` | `显示 0，因为 a 不小于或等于 y。` |
| `x = (y <= j)` | `x 被赋值为 1，因为 y 不等于 a。` |
| `cout << (a != (y > j))` | `显示 1，因为 a 等于 y > j。` |

关系运算符之间也有自身的优先级顺序。用于测试相等或不相等的两个运算符（== 和 !=）的优先级低于其他四个关系运算符（后者用于测试相对大小）。这四个关系运算符的优先级高于两个相等关系运算符。表 4-4 显示了关系运算符的优先级。

## 表 4-4 关系运算符的优先级（从高到低）

| 运算符 | 含义 |

以下是此规则的应用示例。如果 a = 9，b = 24，c = 0，则以下语句将打印 1：

```
cout << (a == b) << b;
```

由于该表达式中运算符的相对优先级，a == b 会先求值。因为 9 不大于 24，所以它将求值为 false，即 0。然后会求值 c == 0。因为 c 确实等于 0，所以这将求值为 true，即 1。因此，1 会被插入输出流并打印。

## 检查点

### 4.1 假设 x 为 5，y 为 6，z 为 8，请指出下列每个关系表达式是真还是假：

- A) x == 5
- B) e = (x + 2)
- C) e > 4
- D) (2 + x) != y
- E) e != 4
- F) x > 0
- G) x <= (y * 2)

### 4.2 请指出下列关于关系表达式的陈述是正确还是错误。

- A) x <= y 与 y > x 相同。
- B) x != y 与 y >= x 相同。
- C) x >= y 与 y <= x 相同。

### 4.3 用 yes 或 no 回答以下问题。

- A) 如果 x > y 为真，且 x < z 也为真，这是否意味着 x < y 为真？
- B) 如果 x >= y 为真，且 z >= x 也为真，这是否意味着 z >= y 为真？

C) 如果 x != y 为真，且 x != z 也为真，这是否意味着 x != y 为真？

### 4.4 以下程序段将显示什么？

```
int a = 2, b = 2, x = 4, y = 0;
if (a == b)
    if (x == y)
        printf("aa\n");
    else
        printf("bb\n");
else
    printf("cc\n");
printf("dd\n");
```

## 4.2 if/else 语句

概念：if/else 语句可以使其他语句仅在特定条件下执行。

你可以将过程式程序中的语句视为沿着道路行走时采取的单个步骤。要到达目的地，你必须从起点开始，一个接一个地采取每个步骤，直到到达目的地。迄今为止你编写的程序就像程序要遵循的一条“执行路径”。

![](img/c9f24889fd2f47832bbfd58a740f2229_306_0.png)

使用 if/else 语句
图 4-1

```
// A program to calculate the area of a rectangle
#include <iostream>
using namespace std;

int main()
{
   double length, width, area;

   cout << "Enter the length of the rectangle: ";
   cin >> length;
   cout << "Enter the width of the rectangle: ";
   cin >> width;
   area = length * width;
   cout << "The area is " << area << endl;
   return 0;
}
```

图 4-1 中的代码类型称为序列结构，因为语句按顺序一个接一个地执行，而不会分支到其他方向。然而，程序并不总是按顺序执行。许多算法要求程序仅在特定情况下执行某些语句。这可以通过决策结构来实现。

在决策结构的最简单形式中，只有在存在特定条件时才会采取特定动作或一组动作。如果条件不存在，则不执行这些动作。图 4-2 的流程图显示了决策结构的逻辑。菱形符号表示是/否问题或真/假条件。如果问题的答案是 yes（或条件为真），程序流将遵循一条路径，从而执行这些动作。如果问题的答案是 no（或条件为假），程序流将遵循另一条路径，从而跳过这些动作。

## 图 4-2

![](img/c9f24889fd2f47832bbfd58a740f2229_308_0.png)

在流程图中，“穿外套”、“戴帽子”和“戴手套”这些动作仅在室外寒冷时执行。如果室外不寒冷，则不会有条件地执行这些动作中的任何一个。因为这些动作仅在存在特定条件（室外寒冷）时才执行。

我们每天都会进行这样的心理测试。以下是其他一些示例：
如果汽油不足，请在加油站停车加油。
如果室外下雨，请进屋。
如果你饿了，就去吃点东西。

在 C++ 中，编码决策结构最常见的方法是使用 if 语句。图 4-3 显示了 if 语句的一般格式以及直观描述其工作原理的流程图。

## 图 4-3

```
if (condition)
{
    statement 1;
    statement 2;
    ...
    statement n;
}
```

```
if (condition) {
    statement 1;
    statement 2;
    ...
    statement n;
}
```

![](img/c9f24889fd2f47832bbfd58a740f2229_309_0.png)

请注意，if 构造体内部的语句包含在一组花括号中。左花括号必须位于 if 条件之后且位于主体中第一条语句之前。然而，不同程序员将左花括号放置在不同的位置。图 4-3 显示了两种最常见的位置。本书使用左侧所示的形式。你的教师会告诉你他或她希望你使用哪种形式。

程序 4-2 说明了 if 语句的用法。用户输入三个测试分数，程序计算它们的平均值。如果平均分等于 100，程序将祝贺用户获得满分。

## 程序 4-2

```
// This program correctly averages 3 test scores.
#include <iostream>
using namespace std;

int main()
{
    int score1, score2, score3;
    double average;

    // Get the three test scores.
    cout << "Enter 3 test scores and I will average them: ";
    cin >> score1 >> score2 >> score3;

    // Calculate and display the average score
    average = (score1 + score2 + score3) / 3.0;
    cout << "Your average is " << average << endl;

    // If the average is 100, congratulate the user
    if (average == 100)
    {
        cout << "Congratulations! ";
        cout << "That's a perfect score!\n";
    }
    return 0;
}
```

带有示例输入的程序输出（示例输入以粗体显示）
Enter 3 test scores and I will average them: 80 90 70[Enter]
Your average is 80.0

带有其他示例输入的程序输出（示例输入以粗体显示）
Enter 3 test scores and I will average them: 100 100 100[Enter]
Your average is 100.
Congratulations! That's a perfect score!

让我们更仔细地查看程序 4-2 中的第 21-24 行，这些行会导致打印祝贺消息。

```
if (average == 100)
    cout << "Congratulations! ";
    cout << "That's a perfect score\n";
```

有四点需要注意。首先，以语句开头的单词 if 是 C++ 关键字，必须小写。

