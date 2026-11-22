

图 8 说明了此 for 循环执行的事件序列，图 9 以流程图形式显示了循环的逻辑。

### 图 8

- 步骤 1：执行初始化表达式。
- 步骤 2：求值测试表达式。如果为真，转到步骤 3。否则，终止循环。
- 步骤 3：执行循环体。

```cpp
for (num = MIN_NUMBER; num <= MAX_NUMBER; num++)
    cout << num << "\t" << (num * num) << endl;
```

- 步骤 4：执行更新表达式，然后返回步骤 2。

### 图 9

![](img/ea048bc65e8ee21d98a0fbb890f80641_255_0.png)

## 使用 for 循环代替 while 或 do-while 循环

应在任何明确需要初始化、使用假条件停止循环，并且要求在每次循环迭代结束时进行更新的情况下，使用 for 循环代替 while 或 do-while 循环。程序 9 是一个完美的示例。它要求将 num 变量初始化为 1，当 num 大于 10 时停止循环，并在每次循环迭代结束时递增 num。

回想一下，当我们首次介绍计数器变量的概念时，我们研究了程序 6，它使用 while 循环来显示数字及其平方的表格。由于该程序中的循环需要初始化、使用假测试表达式来停止，并在每次迭代结束时执行递增，因此它可以轻松转换为 for 循环。图 10 显示了程序 6 中的 while 循环和程序 9 中的 for 循环各自如何具有初始化、测试和更新表达式。

![](img/ea048bc65e8ee21d98a0fbb890f80641_256_0.png)

## `for` 循环是预测试循环

由于 `for` 循环在执行迭代之前测试其测试表达式，因此它是预测试循环。可以以一种方式编写 `for` 循环，使其永远不会迭代。以下是一个示例：

```cpp
for (count = 11; count <= 10; count++)
    cout << "Hello" << endl;
```

由于变量 count 被初始化为一个使测试表达式从一开始就为假的值，因此此循环一旦开始就会立即终止。

## 避免在 `for` 循环体中修改计数器变量

小心不要在 `for` 循环体中放置修改计数器变量的语句。对计数器变量的所有修改都应在更新表达式中进行，该表达式会在每次迭代结束时自动执行。如果循环体中的语句也修改计数器变量，则循环可能不会在您预期的时候终止。例如，以下循环在每次迭代中将 x 递增两次：

```cpp
for (x = 1; x <= 10; x++)
{
    cout << x << endl;
    x++; // Wrong!
}
```

## 更新表达式的其他形式

您不局限于在更新表达式中使用递增语句。以下是一个循环，它通过向计数器添加 2 来显示 2 到 100 之间的所有偶数：

```cpp
for (num = 2; num <= 100; num += 2)
    cout << num << endl;
```

以下是一个从 10 倒计时到 0 的循环：

```cpp
for (num = 10; num >= 0; num--)
    cout << num << endl;
```

## 在 for 循环的初始化表达式中定义变量

计数器变量不仅可以在初始化表达式中初始化，还可以在那里定义。以下代码显示了一个示例。这是程序 9 中循环的修改版本。

```cpp
for (int num = MIN_NUMBER; num <= MAX_NUMBER; num++)
    cout << num << "\t" << (num * num) << endl;
```

在此循环中，num 变量在初始化表达式中既被定义又被初始化。如果计数器变量仅在循环中使用，那么在循环标题中定义它是有意义的。这使得变量的用途更加清晰。

当变量在 for 循环的初始化表达式中定义时，该变量的作用域仅限于循环。这意味着您无法在循环外部的语句中访问该变量。例如，以下程序段无法编译，因为最后的 cout 语句无法访问变量 count。

```cpp
for (int count = 1; count <= 10; count++)
    cout << count << endl;
cout << " count is now " << count << endl; // ERROR!
```

## 创建用户控制的 for 循环

有时您希望用户确定 for 循环中计数器变量的最大值，从而确定循环迭代的次数。例如，请参阅程序 10。这是另一个显示数字及其平方列表的程序。与显示 1 到 10 的数字不同，此程序允许用户输入要显示的最小值和最大值。

### 程序 10

```cpp
1  // This program demonstrates a user controlled for loop.
2  #include <iostream>
3  using namespace std;
4  
5  int main()
6  {
7      int minNumber, // Starting number to square
8          maxNumber; // Maximum number to square

// Get the minimum and maximum values to display.
cout << "I will display a table of numbers and "
     << "their squares.\n";
cout << "Enter the starting number: ";
cin >> minNumber;
cout << "Enter the ending number: ";
cin >> maxNumber;
// Display the table.
cout << "Number Number Squared\n"
     << "----------------------------\n";
for (int num = minNumber; num <= maxNumber; num++)
    cout << num << "\t\t" << (num * num) << endl;
return 0;
}
```

### 程序输出，示例输入以粗体显示

我将显示一个数字及其平方的表格。
输入起始数字：6 [Enter]
输入结束数字：12 [Enter]

| 数字 | 数字的平方 |
|--------|----------------|
| 6 | 36 |
| 7 | 49 |
| 8 | 64 |
| 9 | 81 |
| 10 | 100 |
| 11 | 121 |
| 12 | 144 |

在循环之前，第 11 到 16 行的代码要求用户输入起始数字和结束数字。这些值存储在 minNumber 和 maxNumber 变量中。这些值用于 for 循环的初始化和测试表达式：
for (int num = minNumber; num <= maxNumber; num++)

在此循环中，num 变量采用从 minNumber 到 maxNumber 的值，然后循环终止。

## 在初始化和更新表达式中使用多个语句

可以在初始化表达式和更新表达式中执行多个语句。在任一表达式中使用多个语句时，只需用逗号分隔语句即可。例如，请查看以下代码中的循环，该循环在初始化表达式中有两个语句。

```cpp
int x, y;
for (x = 1, y = 1; x <= 5; x++)
{
    cout << x << " plus " << y
         << " equals " << (x + y)
         << endl;
}
```

此循环的初始化表达式是

```
x = 1, y = 1
```

这将初始化两个变量 x 和 y。此循环产生的输出是

```
1 plus 1 equals 2
2 plus 1 equals 3
3 plus 1 equals 4
4 plus 1 equals 5
5 plus 1 equals 6
```

我们可以进一步修改循环，在更新表达式中执行两个语句。以下是一个示例：

```cpp
int x, y;
for (x = 1, y = 1; x <= 5; x++, y++)
{
    cout << x << " plus " << y
         << " equals " << (x + y)
         << endl;
}
```

此循环的更新表达式是

```
x++, y++
```

此更新表达式递增 x 和 y 变量。此循环产生的输出是

```
1 plus 1 equals 2
2 plus 2 equals 4
3 plus 3 equals 6
4 plus 4 equals 8
5 plus 5 equals 10
```

用逗号连接多个语句在初始化和更新表达式中效果很好，但不要尝试以这种方式在测试表达式中连接多个表达式。如果您希望在测试表达式中组合多个表达式，必须使用 && 或 || 运算符。

## 省略 for 循环的表达式

如果初始化已执行或不需要初始化，则可以从 for 循环的括号内省略初始化表达式。以下是程序 10 中循环的示例，初始化在循环之前执行：

```cpp
int num = 1;
for ( ; num <= maxValue; num++)
    cout << num << "\t" << (num * num) << endl;
```

