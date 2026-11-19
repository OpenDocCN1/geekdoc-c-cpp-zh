

下图中(a)的`for`循环通常可以转换为(b)中的`while`循环，但在某些特殊情况下除外（有关此类情况，请参见检查点5.24）。

```
for (initial-action;
 loop-continuation-condition;
 action-after-each-iteration)
{
 // Loop body;
}
```

等效

```
initial-action;
while (loop-continuation-condition)
{
 // Loop body;
 action-after-each-iteration;
}
```

使用对你来说最直观、最舒适的循环语句。通常，如果重复次数预先已知，可以使用`for`循环，例如，当你需要显示一条消息100次时。如果重复次数不固定，可以使用`while`循环，例如读取数字直到输入为0的情况。如果循环体必须在测试继续条件之前执行，可以使用`do-while`循环来替换`while`循环。

![](img/a3e51f581794c1a71fc8822a36605679_199_0.png)

## 注意

在循环体之前的`for`子句末尾添加分号是一个常见错误，如下所示。在(a)中，分号表示循环过早结束。循环体实际上是空的，如(b)所示。(a)和(b)是等效的。

```
for (int i = 0; i < 10; i++);
{
 cout << "i is " << i << endl;
}
```

```
for (int i = 0; i < 10; i++) { };
 cout << "i is " << i << endl;
}
```

同样，(c)中的循环也是错误的。(c)等效于(d)。

```
int i = 0;
while (i < 10);
{
 cout << "i is " << i << endl;
 i++;
}
```

```
int i = 0;
while (i < 10) { };
 cout << "i is " << i << endl;
 i++;
}
```

对于`do-while`循环，需要分号来结束循环。

```
int i = 0;
do
{
 cout << "i is " << i << endl;
 i++;
} while (i < 10);
```

### 5.17 你能将for循环转换为while循环吗？列出使用for循环的优点。

### 5.18 你能总是将while循环转换为for循环吗？将以下while循环转换为for循环。

```
int i = 1;
int sum = 0;
while (sum < 10000)
{
    sum = sum + i;
    ++i;
}
```

### 5.19 识别并修复以下代码中的错误：

```
int main()
{
    for (int i = 0; i < 10; i++);
    sum += i;

    if (i < j);
    cout << i << endl;
    else
        cout << j << endl;

    while (j < 10);
    {
        j++;
    }

    do {
        j++;
    } while (j < 10)
}
```

### 5.20 以下程序有什么问题？

```
int main()
{
    for (int i = 0; i < 10; i++);
    cout << i + 4 << endl;
}
```

## 5.6 嵌套循环

一个循环可以嵌套在另一个循环中。

嵌套循环由一个外层循环和一个或多个内层循环组成。每次重复外层循环时，内层循环都会重新进入并重新开始。

### 清单5.8 MultiplicationTable.cpp

```
#include <iostream>
#include <iomanip>

using namespace std;
```

```
int main()
{
    cout << "\n Multiplication Table\n";
    cout << "----------------------------------\n";
    // Display the number title
    cout << " |";
    for (int j = 1; j <= 9; j++)
        cout << setw(3) << j;
    cout << "\n----------------------------------";
    cout << "\n";
    // Display table body
    for (int i = 1; i <= 9; i++)
    {
        cout << i << " |";
        for (int j = 1; j <= 9; j++)
        {
            // Display the product and align properly
            cout << setw(3) << i * j;
        }
        cout << "\n";
    }
    return 0;
}
```

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| 2 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 |
| 3 | 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 27 |
| 4 | 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 |
| 5 | 5 | 10 | 15 | 20 | 25 | 30 | 35 | 40 | 45 |
| 6 | 6 | 12 | 18 | 24 | 30 | 36 | 42 | 48 | 54 |
| 7 | 7 | 14 | 21 | 28 | 35 | 42 | 49 | 56 | 63 |
| 8 | 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 | 72 |
| 9 | 9 | 18 | 27 | 36 | 45 | 54 | 63 | 72 | 81 |

![](img/a3e51f581794c1a71fc8822a36605679_201_0.png)

该程序在第一行显示标题（第7行），在第二行显示短横线(-)（第8行）。第一个`for`循环（第12-13行）在第一行显示1到9的数字。下一个循环（第18-27行）是一个嵌套的`for`循环，外层循环的控制变量是`i`，内层循环的控制变量是`j`。对于每个`i`，乘积`i * j`在内层循环中显示在一行上，`j`为1、2、3、...、9。`setw(3)`操纵符（第24行）指定每个要显示的数字的宽度。

> **注意**
> 请注意，嵌套循环可能需要很长时间才能运行。请考虑以下三层嵌套的循环：
> 
> ```
> for (int i = 0; i < 10000; i++)
>     for (int j = 0; j < 10000; j++)
>         for (int k = 0; k < 10000; k++)
>             Perform an action
> ```
> 
> 该操作将执行1万亿次。如果执行该操作需要1微秒，则运行该循环的总时间将超过277小时。请注意，1微秒是一秒的一百万分之一（10^-6）。

### 5.21 打印语句执行多少次？

```
for (int i = 0; i < 10; ++i)
    for (int j = 0; j < i; j++)
        cout << i * j << endl;
```

### 5.22 显示以下程序的输出。（提示：绘制一个表格并在列中列出变量以跟踪这些程序。）

```
for (int i = 1; i < 5; i++)
{
    int j = 0;
    while (j < i)
    {
        cout << j << " ";
        j++;
    }
}
```

```
int i = 0;
while (i < 5)
{
    for (int j = i; j > 1; j--)
    {
        cout << j << " ";
    }
    cout << "\n" << endl;
    i++;
}
```

```
int i = 5;
while (i >= 1)
{
    int num = 1;
    for (int j = 1; j <= i; j++)
    {
        cout << num << "xxx";
        num *= 2;
    }
    cout << endl;
    i--;
}
```

```
int i = 1;
do
{
    int num = 1
    for (int j = 1; j <= i; j++)
    {
        cout << num << "G";
        num += 2;
    }
    cout << endl;
    i++;
} while (i <= 5);
```

## 5.7 尽量减少数值错误

在循环继续条件中使用浮点数可能会导致数值错误。

涉及浮点数的数值错误是不可避免的。本节讨论如何尽量减少此类错误。

### 清单5.9 TestSum.cpp

```
#include <iostream>
using namespace std;
```

```
int main()
{
    // Initialize sum
    double sum = 0;

    // Add 0.01, 0.02, ..., 0.99, 1 to sum
    for (double i = 0.01; i <= 1.0; i = i + 0.01)
        sum += i;

    // Display result
    cout << "The sum is " << sum << endl;

    return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_203_0.png)

结果是49.5，但正确结果应该是50.5。发生了什么？在循环的每次迭代中，i增加0.01。当循环结束时，i的值略大于1（不完全是1）。这导致最后一个i值没有被添加到sum中。根本问题是浮点数是通过近似表示的。

要修复此问题，请使用整数计数来确保所有数字都添加到sum中。

这是新的循环：

```
double currentValue = 0.01;
for (int count = 0; count < 100; count++)
{
    sum += currentValue;
    currentValue += 0.01;
}
```

此循环之后，sum为50.5。

## 5.8 案例研究

循环是编程的基础。编写循环的能力对于学习编程至关重要。

如果你能使用循环编写程序，那么你就知道如何编程了！出于这个原因，本节介绍了使用循环解决问题的四个额外示例。

### 5.8.1 案例研究：查找最大公约数

整数4和2的最大公约数（GCD）是2。整数16和24的最大公约数是8。如何确定最大公约数？设两个输入整数为n1和n2。你知道1是一个公约数，但它可能不是最大的。因此，你可以检查k（k = 2, 3, 4，等等）是否是n1和n2的公约数，直到k大于n1或n2。将公约数存储在名为gcd的变量中。最初，gcd为1。每当找到一个新的公约数时，它就成为新的最大公约数。当你检查完从2到n1或n2的所有可能公约数后，变量gcd的值就是最大公约数。该思路可以转换为以下循环。

```
int gcd = 1; // Initial gcd is 1
int k = 2; // Possible gcd
```

