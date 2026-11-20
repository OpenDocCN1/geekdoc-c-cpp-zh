

| 语句 | 语句执行 | 效果 |
|---|---|---|
| 2 | `cin >> calBurnedInOneDay;` | `calBurnedInOneDay = 375` |
| 3 | `calBurnedInAWeek = calBurnedInAWeek + calBurnedInOneDay;` | `calBurnedInAWeek = 0 + 375 = 375` |
| 2 | `cin >> calBurnedInOneDay;` | `calBurnedInOneDay = 425` |
| 3 | `calBurnedInAWeek = calBurnedInAWeek + calBurnedInOneDay;` | `calBurnedInAWeek = 375 + 425 = 800` |
| 2 | `cin >> calBurnedInOneDay;` | `calBurnedInOneDay = 270` |
| 3 | `calBurnedInAWeek = calBurnedInAWeek + calBurnedInOneDay;` | `calBurnedInAWeek = 800 + 270 = 1070` |

从本表可以清楚地看出，执行语句 2 和 3 三次后，`calBurnedInAWeek` 包含前三天燃烧的卡路里总和。如果执行这两个语句七次，则 `calBurnedInAWeek` 包含一周内燃烧的卡路里总和。

如果你想计算 30 天内燃烧的卡路里，可以重复执行语句 2 和 3 三十次；如果想计算 100 天内燃烧的卡路里，可以重复执行语句 2 和 3 一百次。无论哪种情况，你都不需要像之前的 C++ 程序那样声明任何额外变量。然而，按目前的写法，对于每个想要添加到 `calBurnedInAWeek` 的 `calBurnedInOneDay` 值，我们都得重写语句 2 和 3。我们需要一种结构，它能告诉计算机重复执行这两条相同的语句 7 次、30 次、100 次，或者我们想要的任何次数。这样，我们就可以使用这段 C++ 代码来添加任意数量的值，而之前的代码只能添加特定数量的值，且要更改数量需要大幅修改代码。

还有许多其他情况需要重复执行一组语句。例如，对于班上的每个学生，确定课程成绩的公式都是相同的。C++ 有三种重复（或循环）结构，允许你反复执行语句，直到满足某些条件。本章介绍所有三种循环（重复）结构。下一节将讨论第一种重复结构，即 while 循环。

## while 循环（重复）结构

在上一节中，你了解到有时需要多次重复执行一组语句。C++ 有三种重复（或循环）结构，允许你重复执行一组语句，直到满足某些条件。本节讨论第一种循环结构，即 **while 循环**。

while 语句的一般形式为：

```
while (expression)
statement
```

在 C++ 中，`while` 是保留字。当然，该语句可以是简单语句，也可以是复合语句。表达式充当 **决策者**，通常是逻辑表达式。该语句称为循环体。请注意，表达式周围的括号是语法的一部分。图 5-1 显示了 while 循环的执行流程。

![](img/aa84ba351d82a9d82a66bc1df372151c_317_0.png)

图 5-1 while 循环

表达式为循环提供入口条件。如果它最初求值为 true，则执行该语句。然后重新求值循环条件——即该表达式。如果它再次求值为 true，则该语句再次执行。该语句（循环体）将继续执行，直到表达式不再为 true。无休止地执行的循环称为 **无限循环**。为避免无限循环，请确保循环体包含能保证入口条件——即 while 语句中的表达式——最终变为 false 的语句。

既然我们知道如何使用 while 循环来重复执行语句，接下来，我们重写程序以计算一周内每天燃烧的平均卡路里数。

```
#include <iostream>
using namespace std;
int main()
{
   int calBurnedInADay;
   int calBurnedInAWeek;
   int day;

   day = 1;
   calBurnedInAWeek = 0;

   while (day <= 7)
   {
      cout << "Enter calories burned each day " << day << ": ";
      cin >> calBurnedInADay;
      cout << endl;

      calBurnedInAWeek = calBurnedInAWeek + calBurnedInADay;
      day = day + 1;
   }

   cout << "Average number of calories burned each day: "
        << calBurnedInAWeek / 7 << endl;

   return 0;
}
```

示例运行：在此示例运行中，用户输入部分有阴影。

```
Enter calories burned day 1: 375
Enter calories burned day 2: 425
Enter calories burned day 3: 270
Enter calories burned day 4: 190
Enter calories burned day 5: 350
Enter calories burned day 6: 200
Enter calories burned day 7: 365
Average number of calories burned each day: 310
```

在考虑更多 while 循环示例之前，在下一个示例中，我们将说明 while 语句中表达式的几点注意事项。

## 示例 5-1

考虑以下 C++ 程序段：

```
int i = 0;              //Line 1
while (i <= 20)         //Line 2
{                       //Line 3
    cout << i << " ";   //Line 4
    i = i + 5;          //Line 5
}                       //Line 6
cout << endl;           //Line 7
```

在此程序段中，第 1 行的语句将 `i` 声明为 `int` 变量并将其初始化为 0。第 2 行到第 6 行的语句构成 while 循环。while 语句中的表达式 `i <= 20` 在第 2 行，while 循环的循环体从第 3 行到第 6 行。只要表达式 `i <= 20` 求值为 true，while 循环的循环体就会继续执行。下表显示了 while 循环的迭代情况。

| 迭代 | i 的值 | 第 2 行中的表达式 | 第 4 行和第 5 行中的语句 |
|---|---|---|---|
| 1 | i = 0 | i <= 20 为 true | 输出：0<br>i = i + 5 = 0 + 5 = 5 |
| 2 | i = 5 | i <= 20 为 true | 输出：5<br>i = i + 5 = 5 + 5 = 10 |
| 3 | i = 10 | i <= 20 为 true | 输出：10<br>i = i + 5 = 10 + 5 = 15 |
| 4 | i = 15 | i <= 20 为 true | 输出：15<br>i = i + 5 = 15 + 5 = 20 |
| 5 | i = 20 | i <= 20 为 true | 输出：20<br>i = i + 5 = 20 + 5 = 25 |
| 6 | i = 25 | i <= 20 为 false | 循环终止 |

前面的 while 循环生成以下输出：

```
0 5 10 15 20
```

表达式中的变量 `i`（在第 2 行）称为循环控制变量。此外，请注意以下几点：

- a. 在第六次迭代中，`i` 变为 25 但不会被打印，因为入口条件为 false。
- b. 如果从循环体中省略以下语句：

  `i = i + 5;`

  则会出现无限循环，不断打印一行行的零。
- c. 在执行循环之前，必须初始化循环控制变量 `i`。如果省略以下语句：

  `i = 0;`

  （在第 1 行），则循环可能根本不会执行。（请记住，C++ 中的变量不会自动初始化。）
- d. 如果循环体中的两条语句（第 4 行和第 5 行）互换位置，可能会极大地改变结果。例如，请考虑以下语句：

  `i = 0;`

  `while (i <= 20)`
  `{
   i = i + 5;
   cout << i << " ";
  }`

  `cout << endl;`

  此时，输出为：

  `5 10 15 20 25`

- e. 如果在 while 循环末尾（逻辑表达式之后）加上分号，则 while 循环的操作语句为空或为 null。例如，以下 while 循环的操作语句为空。

  `i = 0;`

  `while (i <= 20);`
  `{
   i = i + 5;
   cout << i << " ";
  }`

  `cout << endl;`

  大括号内的语句不构成 while 循环的循环体。

## 设计 while 循环

与示例 5-1 类似，while 循环体仅在 while 语句中的表达式求值为 true 时才执行。通常，表达式检查一个称为循环控制变量（LCV）的变量是否满足某些条件。例如，在示例 5-1 中，while 语句中的表达式检查 `i` 是否小于或等于 20。在遇到 while 循环之前，必须正确初始化 LCV，并且它最终应使表达式求值为 false。我们通过在 while 循环体中更新或为 LCV 赋予新值来实现这一点。因此，while 循环通常采用以下形式：

```
//initialize the loop control variable(s)
while (expression) //expression tests the LCV
{
    .
    .
    .
    //update the LCV
    .
    .
}
```

例如，在示例 5-1 中，第 1 行的语句将 LCV `i` 初始化为 0。第 2 行中的表达式 `i <= 20` 检查 `i` 是否小于或等于 20。第 5 行的语句更新 `i` 的值，最终使 `i` 大于 20，表达式 `i <= 20` 求值为 false。

while 语句中的表达式可能包含多个用于控制循环的变量。在这种情况下，循环有多个 LCV，所有 LCV 都必须正确初始化和更新。

## 示例 5-2

考虑以下 C++ 程序段：

```
i = 20; //Line 1
while (i < 20) //Line 2
{ //Line 3
    cout << i << " "; //Line 4
    i = i + 5; //Line 5
} //Line 6
cout << endl; //Line 7
```

很容易忽略本示例与示例 5-1 之间的区别。在本示例中，第 1 行将 `i` 初始化为 20，这使得 while 语句（第 2 行）中的表达式 `i < 20` 求值为 false。由于最初循环入口条件 `i < 20` 为 false，while 循环的循环体永远不会执行。因此，不会输出任何值，且 `i` 的值保持为 20。本示例演示了 LCV 初始化值的重要性。

