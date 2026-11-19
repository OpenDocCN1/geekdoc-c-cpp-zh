

清单 6.15 给出了使用引用变量的示例。

### 清单 6.15 TestReferenceVariable.cpp

```cpp
#include <iostream>
using namespace std;
int main()
{
    int count = 1;
    int& r = count;        // declare reference variable
    cout << "count is " << count << endl;
    cout << "r is " << r << endl;

    r++;
    cout << "count is " << count << endl;
    cout << "r is " << r << endl;

    count = 10;            // change count
    cout << "count is " << count << endl;
    cout << "r is " << r << endl;

    return 0;
}
```

```
count is 1
r is 1
count is 2
r is 2
count is 10
r is 10
```

第 7 行声明了一个名为 r 的引用变量，它仅是 count 的别名。如图 6.7a 所示，r 和 count 引用同一个值。第 11 行递增 r，这实际上也递增了 count，因为它们共享同一个值，如图 6.7b 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_257_0.png)

图 6.7 r 和 count 共享同一个值。

第 15 行将 10 赋值给 count。由于 count 和 r 引用同一个值，count 和 r 现在都为 10。

你可以将引用变量用作函数的参数，并传递普通变量来调用该函数。该参数成为原变量的别名。这被称为按引用传递。你可以通过引用变量访问和修改原变量中存储的值。为了演示按引用传递的效果，让我们重写清单 6.13 中的 Increment 函数，如清单 6.16 所示。

### 清单 6.16 IncrementWithPassByReference.cpp

```cpp
#include <iostream>
using namespace std;

void increment(int& n)
{
    n++;
    cout << "n inside the function is " << n << endl;
}

int main()
{
    int x = 1;
    cout << "Before the call, x is " << x << endl;
    increment(x);
    cout << "After the call, x is " << x << endl;

    return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_258_0.png)

在第 14 行调用 increment(x) 将变量 x 的引用传递给 increment 函数中的引用变量 n。现在 n 和 x 相同，如输出所示。在函数中递增 n（第 6 行）与递增 x 相同。因此，在调用函数之前，x 为 1，之后，x 变为 2。

按值传递和按引用传递是向函数参数传递参数的两种方式。按值传递将值传递给一个独立变量，而按引用传递共享同一个变量。从语义上讲，按引用传递可以描述为按共享传递。

现在你可以使用引用参数来实现一个正确的 swap 函数，如清单 6.17 所示。

### 清单 6.17 SwapByReference.cpp

```cpp
#include <iostream>
using namespace std;

// Swap two variables
void swap(int& n1, int& n2)
{
    cout << "\tInside the swap function" << endl;
    cout << "\tBefore swapping n1 is " << n1 <<
    " n2 is " << n2 << endl;

    // Swap n1 with n2
    int temp = n1;
    n1 = n2;
    n2 = temp;

    cout << "\tAfter swapping n1 is " << n1 <<
    " n2 is " << n2 << endl;
}
```

```cpp
int main()
{
    // Declare and initialize variables
    int num1 = 1;
    int num2 = 2;

    cout << "Before invoking the swap function, num1 is "
         << num1 << " and num2 is " << num2 << endl;

    // Invoke the swap function to attempt to swap two variables
    swap(num1, num2);       invoke swap function

    cout << "After invoking the swap function, num1 is " << num1 <<
         " and num2 is " << num2 << endl;

    return 0;
}
```

```
Before invoking the swap function, num1 is 1 and num2 is 2
Inside the swap function
Before swapping n1 is 1 n2 is 2
After swapping n1 is 2 n2 is 1
After invoking the swap function, num1 is 2 and num2 is 1
```

在调用 swap 函数之前（第 30 行），num1 为 1，num2 为 2。调用 swap 函数后，num1 变为 2，num2 变为 1。它们的值已被互换。如图 6.8 所示，num1 和 num2 的引用被传递给 n1 和 n2，因此 n1 和 num1 是别名，n2 和 num2 是别名。在 n1 和 n2 之间交换值与在 num1 和 num2 之间交换值相同。

![](img/ee1edca5e149dc7b6a059a942086b278_259_0.png)

当按引用传递参数时，形式参数和实参必须具有相同的类型。例如，在以下代码中，变量 x 的引用被传递给函数，这是可以的。但是，变量 y 的引用被传递给函数是错误的，因为 y 和 n 的类型不同。

```cpp
#include <iostream>
using namespace std;

void increment(double& n)
{
    n++;
}

int main()
{
    double x = 1;
    int y = 1;

    increment(x);
    increment(y); // Cannot invoke increment(y) with an int argument

    cout << "x is " << x << endl;
    cout << "y is " << y << endl;

    return 0;
}
```

当按引用传递参数时，实参必须是一个变量。当按值传递参数时，实参可以是字面量、变量、表达式，甚至是另一个函数的返回值。

### 6.22 什么是按值传递？什么是按引用传递？显示以下程序的结果：

| (a) | (b) |
| --- | --- |
| #include <iostream><br>using namespace std;<br><br>void maxValue(int value1, int value2, int max)<br>{<br>    if (value1 > value2)<br>        max = value1;<br>    else<br>        max = value2;<br>}<br><br>int main()<br>{<br>    int max = 0;<br>    maxValue(1, 2, max);<br>    cout << "max is " << max << endl;<br><br>    return 0;<br>} | #include <iostream><br>using namespace std;<br><br>void maxValue(int value1, int value2, int& max)<br>{<br>    if (value1 > value2)<br>        max = value1;<br>    else<br>        max = value2;<br>}<br><br>int main()<br>{<br>    int max = 0;<br>    maxValue(1, 2, max);<br>    cout << "max is " << max << endl;<br><br>    return 0;<br>} |

```cpp
#include <iostream>
using namespace std;
void f(int i, int num)
{
    for (int j = 1; j <= i; j++)
    {
        cout << num << " ";
        num *= 2;
    }
    cout << endl;
}
int main()
{
    int i = 1;
    while (i <= 6)
    {
        f(i, 2);
        i++;
    }
    return 0;
}
```

```cpp
#include <iostream>
using namespace std;
void f(int& i, int num)
{
    for (int j = 1; j <= i; j++)
    {
        cout << num << " ";
        num *= 2;
    }
    cout << endl;
}
int main()
{
    int i = 1;
    while (i <= 6)
    {
        f(i, 2);
        i++;
    }
    return 0;
}
```

### 6.23 一名学生编写了以下函数来查找两个值 a 和 b 之间的最小值和最大值。程序有什么问题？

```cpp
#include <iostream>
using namespace std;
void minMax(double a, double b, double min, double max)
{
    if (a < b)
    {
        min = a;
        max = b;
    }
    else
    {
        min = b;
        max = a;
    }
}
int main()
{
    double a = 5, b = 6, min, max;
    minMax(a, b, min, max);
    cout << "min is " << min << " and max is " << max << endl;
    return 0;
}
```

### 6.24 一名学生编写了以下函数来查找两个值 `a` 和 `b` 之间的最小值和最大值。程序有什么问题？

```cpp
#include <iostream>
using namespace std;

void minMax(double a, double b, double& min, double& max)
{
    if (a < b)
    {
        double min = a;
        double max = b;
    }
    else
    {
        double min = b;
        double max = a;
    }
}

int main()
{
    double a = 5, b = 6, min, max;
    minMax(a, b, min, max);

    cout << "min is " << min << " and max is " << max << endl;
    return 0;
}
```

### 6.25 对于检查点 6.24，在调用函数 `minMax` 之前、进入 `minMax` 之后、`minMax` 返回之前以及 `minMax` 返回后立即，显示栈的内容。

### 6.26 显示以下代码的输出：

```cpp
#include <iostream>
using namespace std;

void f(double& p)
{
    p *= 2;
}

int main()
{
    double x = 10;
    int y = 10;
    f(x);
    f(y);

    cout << "x is " << x << endl;
    cout << "y is " << y << endl;

    return 0;
}
```

### 6.27 以下程序有什么问题？

```cpp
#include <iostream>
using namespace std;
void p(int& i)
{
    cout << i << endl;
}
int p(int j)
{
    cout << j << endl;
}
int main()
{
    int k = 5;
    p(k);
    return 0;
}
```

## 6.13 常量引用参数

你可以指定常量引用参数，以防止其值被意外更改。

![](img/ee1edca5e149dc7b6a059a942086b278_263_0.png)

如果你的程序使用按引用传递的参数，且该参数在函数中未被更改，则应将其标记为常量，以告诉编译器该参数不应被更改。为此，在函数声明中将 **const** 关键字放在参数之前。这样的参数称为 _常量引用参数_。例如，在以下函数中，**num1** 和 **num2** 被声明为常量引用参数。

```cpp
// Return the max between two numbers
int max(const int& num1, const int& num2)
{
    int result;
    if (num1 > num2)
        result = num1;
    else
        result = num2;
    return result;
}
```

在按值传递中，实际参数及其形式参数是独立变量。在按引用传递中，实际参数及其形式参数引用同一个变量。对于字符串等对象类型，按引用传递比按值传递更高效，因为对象可能占用大量内存。但是，对于 **int** 和 **double** 等原始类型的参数，差异可以忽略不计。因此，如果函数中未更改原始数据类型参数，则应简单地将其声明为按值传递参数。

使用按值传递还是按引用传递？

## 6.14 案例研究：将十六进制转换为十进制

本节介绍一个将十六进制数转换为十进制数的程序。

![](img/ee1edca5e149dc7b6a059a942086b278_263_1.png)

第 5.8 节“案例研究：将十进制转换为十六进制”给出了一个将十进制转换为十六进制的程序。如何将十六进制数转换为十进制？

