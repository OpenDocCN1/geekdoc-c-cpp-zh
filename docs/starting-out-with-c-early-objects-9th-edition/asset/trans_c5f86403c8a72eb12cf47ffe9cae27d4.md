

注意，计数器变量 count 用于控制循环迭代的次数。它初始值为 1，并在每次循环迭代后递增。只要表达式 count <= 5 保持为真，循环就会再次迭代。但是，在第五次迭代之后，count 将变为 6。这会导致测试表达式变为假，因此循环将终止。还要注意，在此示例中，count 变量仅在循环标题中使用，以控制循环迭代次数。它不用于任何其他目的。但是，也可以在循环体中使用计数器变量。例如，请看以下代码：

```
for (number = 1; number <= 5; number++)
cout << number << " ";
```

此循环中的计数器变量是 number。除了控制迭代次数外，它还在循环体中使用。此循环将产生以下输出：

```
1 2 3 4 5
```

如您所见，循环在每次迭代期间显示 number 变量的内容。

程序 5-12 是程序 5-6 的新版本，它使用 for 循环而不是 while 循环来显示数字 1–5 及其平方。

## Program 5-12

```
// This program uses a for loop to display the numbers 1-5
// and their squares.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int num;

   cout << "Number Square\n";
   cout << "--------------\n";

   for (num = 1; num <= 5; num++)
      cout << setw(4) << num << setw(7) << (num * num) << endl;

   return 0;
}
```

## Program Output

| 数字 | 平方 |
| :--- | :--- |
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |
| 5 | 25 |

## for 循环是预测试循环

因为 for 循环在执行迭代之前先测试其测试表达式，所以可以编写一个永远不会迭代的 for 循环。以下是一个示例：

```cpp
for (count = 11; count <= 10; count++)
    cout << "Hello" << endl;
```

因为变量 count 被初始化为一个使测试表达式从一开始就为假的值，所以循环体永远不会被执行。此循环一开始就会终止。

## 避免在 for 循环体中修改计数器变量

虽然在循环体内使用计数器变量是可以的（如我们在程序 5-12 中所做的那样），但要小心不要在那里放置修改它的语句。对计数器变量的修改只应在更新表达式中进行，该表达式会在每次迭代结束时自动执行。如果循环体中的语句也修改了计数器变量，循环可能不会在您预期的时候终止。例如，以下循环在每次迭代中会将 x 递增两次：

```cpp
for (x = 1; x <= 10; x++)
{
    cout << x << endl;
    x++; // Wrong!
}
```

## 更新表达式的其他形式

您不仅可以在更新表达式中将循环控制变量递增 1。以下循环通过向其计数器添加 2 来显示 2 到 100 之间的所有偶数：

```cpp
for (num = 2; num <= 100; num += 2)
    cout << num << endl;
```

以下是一个从 10 递减到 0 的循环：

```cpp
for (num = 10; num >= 0; num--)
    cout << num << endl;
```

## 在 for 循环的初始化表达式中定义变量

不仅可以在初始化表达式中初始化计数器变量，还可以在那里定义它。以下代码显示了一个示例。这是程序 5-12 中循环的修改版本。

```cpp
for (int num = 1; num <= 5; num++)
    cout << setw(4) << num << setw(7) << (num * num) << endl;
```

在此循环中，num 变量在初始化表达式中既被定义又被初始化。

如果计数器变量仅在循环中使用，则在循环标题中定义它被视为良好的编程实践。这使得变量的用途更清晰。但是，当变量在 for 循环的初始化表达式中定义时，该变量的作用域仅限于循环。这意味着您无法在循环外部的语句中访问该变量。例如，以下程序段无法编译，因为最后的 cout 语句无法访问变量 count。

```cpp
for (int count = 1; count <= 10; count++)
    cout << count << endl;
cout << "count is now " << count << endl; // ERROR!
```

## 创建用户控制的 for 循环

在程序 5-7 中，我们允许用户控制 while 循环应迭代多少次。也可以使用 for 循环来实现这一点，方法是让用户输入计数器变量的最终值，如以下程序段所示。

```cpp
// Get the final counter value
cout << "How many times should the loop execute? ";
cin >> finalValue;
for (int num = 1; num <= finalValue; num++)
{
    // Statements in the loop body go here.
}
```

## 在初始化和更新表达式中使用多个语句

可以在初始化表达式和更新表达式中执行多个语句。在任一表达式中使用多个语句时，只需用逗号分隔语句即可。例如，请看以下代码中的循环，其初始化表达式中有两个语句。

```cpp
for (int x = 1, y = 1; x <= 5; x++)
{
    cout << x << " plus " << y << " equals " << (x + y) << endl;
}
```

循环的初始化表达式是

```cpp
int x = 1, y = 1
```

这定义并初始化了两个 int 变量 x 和 y。此循环产生的输出是：

```
1 plus 1 equals 2
2 plus 1 equals 3
3 plus 1 equals 4
4 plus 1 equals 5
5 plus 1 equals 6
```

我们可以进一步修改循环，在更新表达式中执行两个语句。以下是一个示例：

```cpp
for (int x = 1, y = 1; x <= 5; x++, y++)
{
   cout << x << " plus " << y << " equals " << (x + y) << endl;
}
```

循环的更新表达式会递增 x 和 y 变量。此循环产生的输出是：

```
1 plus 1 equals 2
2 plus 2 equals 4
3 plus 3 equals 6
4 plus 4 equals 8
5 plus 5 equals 10
```

在初始化和更新表达式中允许用逗号连接多个语句，但在测试表达式中不允许。如果您希望在测试表达式中组合多个表达式，必须使用 && 或 || 运算符。

以下是一个这样做的 for 循环标题示例：

```cpp
for (int count = 1; count <= 10 && moreData; count++)
```

此循环仅在 count <= 10 且布尔变量 moreData 为真时才会执行。一旦其中任何条件变为假，循环就会退出。

## 省略 for 循环的表达式或循环体

虽然这样做通常被认为是不良的编程风格，但 for 循环的一个或多个表达式，甚至其循环体，都可以省略。

如果初始化已经执行或不需要初始化，可以从 for 循环的括号内省略初始化表达式。以下是一个在循环之前执行初始化的循环示例：

```cpp
int num = 1;
for ( ; num <= maxValue; num++)
   cout << num << " " << (num * num) << endl;
```

如果更新表达式在循环的其他地方执行或不需要，可以省略更新表达式。虽然不推荐这种代码，但以下 for 循环的工作方式与 while 循环完全相同：

```cpp
int num = 1;
for ( ; num <= maxValue; )
{
   cout << num << " " << (num * num) << endl;
   num++;
}
```

虽然不推荐，但也可以编写一个没有正式循环体的 for 循环。在这种情况下，循环的所有工作都由循环标题中的语句完成。以下是一个显示 1 到 10 数字的示例。更新表达式中的组合递增操作和 cout 语句执行每次迭代的工作。

```cpp
for (number = 1; number <= 10; cout << number++);
```

## 检查点

- 5.10 for 循环标题的括号内出现哪三个表达式？

- 5.11 您想编写一个 for 循环，显示“I love to program”50 次。假设您将使用名为 count 的计数器变量。
  - A) 您将使用什么初始化表达式？
  - B) 您将使用什么测试表达式？
  - C) 您将使用什么更新表达式？
  - D) 编写该循环。

- 5.12 以下每个程序段将显示什么？
  - A) for (int count = 0; count < 6; count++)
     cout << (count + count) << " ";
  - B) for (int value = -5; value < 5; value++)
     cout << value << " ";
  - C) int x
     for (x = 3; x <= 10; x += 3)
     cout << x << " ";

- 5.13 编写一个 for 循环，显示您的姓名 10 次。

- 5.14 编写一个 for 循环，显示 1 到 49 之间的所有奇数。

- 5.15 编写一个 for 循环，显示 0 到 100 之间的每第五个数字。

- 5.16 编写一个 for 循环，计算 1 到 10 之间整数的平方和。

- 5.17 编写一个 for 循环，计算 1 到 9 之间奇数整数的平方和。

- 5.18 编写一个 for 循环，重复七次，每次要求用户输入一个数字并求和输入的数字。

- 5.19 编写一个 for 循环，计算以下数字系列的总和：
  1/30 + 2/29 + 3/28 + 4/27 + ... + 30/1

- 5.20 编写一个 for 循环，计算以下数字系列的总和：
  1/2 + 1/4 + 1/8 + 1/16 + ... + 30/1024

## 5.9 软件工程聚焦：决定使用哪种循环

概念：虽然大多数重复算法都可以用三种循环中的任何一种来编写，但每种循环在不同情况下效果最好。

