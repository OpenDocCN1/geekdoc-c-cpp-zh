

```
<< "The average of the " << i
<< " values you entered is " << sum/i << "."
<< endl;
return 0;
}
```

## 工作原理

对于相同的输入，此版本的程序产生与之前相同的输出。一条语句已更新，另一条语句已添加——它们在代码中被高亮显示。`for` 循环语句已被 `while` 语句替换，`if` 中对 `indicator` 的测试已被删除，因为此功能由 `while` 条件执行。你必须用 'y' 初始化 `indicator`，以替代之前出现的 'n' —— 否则 while 循环会立即终止。只要 `while` 中的条件返回 true，循环就继续。

你可以使用任何结果为 `true` 或 `false` 的表达式作为 while 循环条件。如果循环条件扩展为允许输入 'Y' 来继续循环，同时也允许 'y'，示例会更好。你可以按如下方式修改 `while` 以实现此目的：

```
while(('y' == indicator) || ('Y' == indicator))
```

你还可以创建一个可能无限期执行的 `while` 循环，方法是使用一个始终为 true 的条件。可以这样写：

```
while(true)
{
  ...
}
```

你也可以将循环控制表达式写为整数值 1，它将被转换为 `bool` 值 `true`。自然，这里的要求与无限期 `for` 循环的情况相同：即，你必须在循环块中提供某种退出循环的方式。你将在第 4 章中看到使用 `while` 循环的其他用途。

## do-while 循环

`do-while` 循环与 `while` 循环类似，只要指定的循环条件保持为 true，循环就会继续。主要区别在于条件在循环结束时检查——这与 `while` 循环和 `for` 循环形成对比，后两者在循环开始时检查条件。因此，`do-while` 循环语句至少执行一次。`do-while` 循环的一般形式为：

```
do
{
  loop_statements;
}while(condition);
```

这种循环形式的逻辑如图 3-6 所示。

![](img/a15a882028969bf2beb78a417e3d0eec_162_0.png)

图 3-6

你可以用 do-while 循环替换上一版程序中用于计算平均值的 while 循环：

```
do
{
    cout << endl
    cout << "Enter a value: "; // Read a value
    ++i; // Increment count
    sum += value; // Add current input to total
    cout << "Do you want to enter another value (enter y or n)?";
    cin >> indicator; // Read indicator
} while(('y' == indicator) || ('Y' == indicator));
```

两个版本的循环几乎没有区别，只不过此版本不依赖于 indicator 中设置的初始值即可正确运行。只要你想要至少输入一个值——对于所讨论的计算来说，这是合理的——此版本更可取。

## 基于范围的 for 循环

我在此处介绍此循环，以便你可用的所有循环集中在一起。基于范围的 for 循环使你能够以非常简单的方式遍历集合中的每个项目。到目前为止，你尚未遇到任何可以应用此循环的集合，但你将在下一章中遇到数组，届时可以使用此循环。我将在那时更详细地讨论基于范围的 for 循环的工作原理，你还将在第 10 章中了解可以应用基于范围的 for 循环的其他类型的集合。

## 嵌套循环

你可以将一个循环嵌套在另一个循环内部。此做法的常见应用将在第 4 章中变得明显——它通常用于在不同分类层级上重复执行操作。一个示例可能是计算班级中每个学生的总分，然后对学校中的每个班级重复此过程。

### 尝试一下：嵌套循环

你可以通过计算一个简单公式的值来查看将一个循环嵌套在另一个循环内部的效果。整数的阶乘是从 1 到该整数的所有整数的乘积；例如，3 的阶乘是 1 乘以 2 乘以 3，即 6。以下程序计算你输入的整数的阶乘（直到你不想再继续为止）：

```
// Ex3_13.cpp
// Demonstrating nested loops to compute factorials
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   char indicator {'n'};
   long value {}, factorial {};

   do
   {
      cout << endl << "Enter an integer value: ";
      cin >> value;

      factorial = 1L;
      for(long i {2L}; i <= value; i++)
         factorial *= i;

      cout << "Factorial " << value << " is " << factorial;
      cout << endl << "Do you want to enter another value (y or n)? ";
      cin >> indicator;
   } while(( 'y' == indicator) || ('Y' == indicator));

   return 0;
}
```

如果你编译并执行此示例，典型输出如下：

```
Enter an integer value: 5
Factorial 5 is 120
Do you want to enter another value (y or n)? y
Enter an integer value: 10
Factorial 10 is 3628800
Do you want to enter another value (y or n)? y
Enter an integer value: 13
Factorial 13 is 1932053504
Do you want to enter another value (y or n)? y
Enter an integer value: 22
Factorial 22 is -5227251316
Do you want to enter another value (y or n)? n
```

### 工作原理

阶乘值增长非常快。事实上，12 是此示例能产生正确结果的最大输入值。13 的阶乘实际上是 6,227,020,800，而不是程序告诉你的 1,932,053,504。如果你使用更大的输入值运行它，存储在变量 `factorial` 中的结果会丢失高位数字，你很可能会得到负的阶乘值，就像要求计算 22 的阶乘时那样。

这种情况不会导致任何错误消息，因此确保程序中处理的值可以包含在所使用变量类型的允许范围内至关重要。你还需要考虑错误输入值的影响。这种静默发生的错误可能非常难以发现。

两个嵌套循环中的外层循环是 do-while 循环，它控制程序何时结束。只要你在提示符处继续输入 y 或 Y，程序就会继续计算阶乘值。输入的整数的阶乘在内层 for 循环中计算。该循环执行 value-1 次，以将变量 `factorial`（初始值为 1）与从 2 到 value 的连续整数相乘。

### 尝试一下：另一个嵌套循环

嵌套循环可能有点令人困惑，因此让我们尝试另一个示例。此程序生成给定大小的乘法表：

```
// Ex3_14.cpp
// Using nested loops to generate a multiplication table
#include <iostream>
#include <iomanip>
using std::cout;
using std::endl;
using std::setw;
int main()
{
    const int size(12); // Size of table
    int i { }, j { }; // Loop counters
    cout << size << " by " << size << " Multiplication Table" << endl << endl;
    cout << endl << " |";
    for(i = 1; i <= size; i++)
        cout << setw(3) << i << " "; // Loop to output column headings
    cout << endl; // Newline for underlines
    for(i = 0; i <= size; i++)
        cout << "_____"; // Underline each heading
    for(i = 1; i <= size; i++)
    {
        cout << endl
        << setw(3) << i << " | "; // Output row label
        for(j = 1; j <= size; j++)
            cout << setw(3) << i*j << " "; // Inner loop for the rest of the row
    } // End of inner loop
    cout << endl; // End of outer loop
    return 0;
}
```

此示例的输出为：

## 12 乘以 12 的乘法表

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| 2 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 |
| 3 | 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 27 | 30 | 33 | 36 |
| 4 | 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 |
| 5 | 5 | 10 | 15 | 20 | 25 | 30 | 35 | 40 | 45 | 50 | 55 | 60 |
| 6 | 6 | 12 | 18 | 24 | 30 | 36 | 42 | 48 | 54 | 60 | 66 | 72 |
| 7 | 7 | 14 | 21 | 28 | 35 | 42 | 49 | 56 | 63 | 70 | 77 | 84 |
| 8 | 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 | 72 | 80 | 88 | 96 |
| 9 | 9 | 18 | 27 | 36 | 45 | 54 | 63 | 72 | 81 | 90 | 99 | 108 |
| 10 | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 | 110 | 120 |
| 11 | 11 | 22 | 33 | 44 | 55 | 66 | 77 | 88 | 99 | 110 | 121 | 132 |
| 12 | 12 | 24 | 36 | 48 | 60 | 72 | 84 | 96 | 108 | 120 | 132 | 144 |

### 工作原理

表格标题由第一个输出语句生成。下一个输出语句，结合其后的循环，生成列标题。每个列宽五个字符，因此标题值以三个字段宽度显示，由 `setw(3)` 操纵符指定，后跟两个空格。循环前的输出语句在第一列上方输出四个空格和一个垂直条，该列包含行标题。随后在列标题下方显示一系列下划线字符。

嵌套循环生成表格的主要内容。外层循环对每一行重复一次，因此 `i` 是行号。输出语句

