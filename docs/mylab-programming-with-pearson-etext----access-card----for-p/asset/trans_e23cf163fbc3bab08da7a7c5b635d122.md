

- 8. 编写自测练习 2 中定义的函数的迭代版本。
- 9. 编写自测练习 3 中定义的函数的迭代版本。
- 10. 跟踪你为自测练习 4 编写的递归解法。
- 11. 跟踪你为自测练习 5 编写的递归解法。

## 14.2 用于返回值的递归函数

> 迭代是人的本性，递归才是神圣的。
> 匿名

### 返回值的递归函数的一般形式

迄今为止你所见到的递归函数全都是 `void` 函数，但递归并不仅限于 `void` 函数。递归函数可以返回任意类型的值。设计返回值的递归函数的技术与 `void` 函数基本相同。一个成功的返回值的递归函数定义的大纲如下。

- 有一个或多个情况，其中返回值是通过对同一函数的调用（即使用递归调用）来计算的。与 `void` 函数的情况一样，递归调用的参数直觉上应该是“更小”的。
- 有一个或多个情况，其中返回值是在不使用任何递归调用的情况下计算的。这些没有任何递归调用的情况称为 `base cases` 或 `stopping cases`（与 `void` 函数的情况相同）。

此技术在下一个编程示例中说明。

### 编程示例 另一个幂函数

在第 4 章中，我们介绍了用于计算幂的预定义函数 `pow`。例如，`pow(2.0, 3.0)` 返回 `2.0^3`，因此以下代码将变量 `x` 设置为 8.0。

```
double x = pow(2.0, 3.0);
```

函数 `pow` 接受两个类型为 `double` 的参数，并返回类型为 `double` 的值。显示 14.3 包含一个类似函数的递归定义，但该函数使用类型 `int` 而不是 `double`。这个新函数称为 `power`。例如，以下代码将 `y` 的值设置为 8，因为 2^3 是 8：

```
int y = power(2, 3);
```

### 显示 14.3 递归函数 power

```
//Program to demonstrate the recursive function power.
#include <iostream>
#include <cstdlib>
using namespace std;

int power(int x, int n);
//Precondition: n > 0.
//Returns x to the power n.

int main( )
{
    for (int n = 0; n < 4; n++)
        cout << "3 to the power " << n
             << " is " << power(3, n) << endl;

    return 0;
}
```

```
//uses iostream and cstdlib:
int power(int x, int n)
{
    if (n < 0)
    {
        cout << "Illegal argument to power.\n";
        exit(1);
    }

    if (n > 0)
        return ( power(x, n - 1) * x );
    else // n == 0
        return (1);
}
```

### 示例对话

```
3 to the power 0 is 1
3 to the power 1 is 3
3 to the power 2 is 9
3 to the power 3 is 27
```

我们定义函数 power 的主要目的是提供一个简单的递归函数示例，但在某些情况下，使用函数 power 优于使用函数 pow。函数 pow 返回类型为 double 的值，这些值只是近似量。函数 power 返回类型为 int 的值，这些值是精确量。在某些情况下，你可能需要函数 power 提供的额外精度。

函数 power 的定义基于以下公式：

x^n 等于 x^(n-1) * x

将此公式转换为 C++ 表示，power(x,n) 返回的值应与表达式的值相同

```
power(x, n - 1) * x
```

显示 14.3 中给出的函数 power 的定义确实在 n > 0 时返回 power(x, n) 的这个值。n 等于 0 的情况是停止情况。如果 n 为 0，则 power(x, n) 直接返回 1（因为 x^0 是 1）。

让我们看看当用一些示例值调用函数 power 时会发生什么。首先考虑以下简单表达式：

```
power(2, 0)
```

当调用函数时，x 的值设置为 2，n 的值设置为 0，并执行函数定义主体中的代码。由于 n 的值是合法值，因此执行 if-else 语句。由于这个 n 的值不大于 0，因此使用 else 后面的 return 语句，所以函数调用返回 1。因此，以下代码将 y 的值设置为 1：

```
int y = power(2, 0);
```

现在让我们看看一个涉及递归调用的示例。考虑表达式

```
power(2, 1)
```

当调用函数时，x 的值设置为 2，n 的值设置为 1，并执行函数定义主体中的代码。由于这个 n 的值大于 0，因此使用以下 return 语句来确定返回的值：

```
return ( power(x, n - 1) * x );
```

在这种情况下，这等价于

```
return ( power(2, 0) * 2 );
```

此时，power(2,1) 的计算被挂起，此挂起计算的副本被放入栈中，然后计算机开始一个新的函数调用来计算 power(2, 0) 的值。如你已经看到的，power(2, 0) 的值是 1。在确定 power(2, 0) 的值后，计算机将表达式 power(2, 0) 替换为其值 1 并恢复挂起的计算。恢复的计算根据上面的 return 语句确定 power(2,1) 的最终值，如下所示：

```
power(2, 1) = 1 * 2, which is 2.
```

因此，power(2,1) 返回的最终值是 2。以下代码因此将 z 的值设置为 2：

```
int z = power(2, 1);
```

第二个参数的较大值会产生更长的递归调用链。例如，考虑以下语句

```
cout << power(2, 3);
```

power(2, 3) 的值按以下方式计算：

- power(2, 3) 是 power(2, 2) * 2
- power(2, 2) 是 power(2, 1) * 2
- power(2, 1) 是 power(2, 0) * 2
- power(2, 0) 是 1（停止情况）

当计算机到达停止情况 power(2, 0) 时，有三个挂起的计算。在计算停止情况返回的值后，它恢复最近挂起的计算以确定 power(2, 1) 的值。之后，计算机完成其他每个挂起的计算，使用每个计算出的值作为代入另一个挂起计算的值，直到它到达并完成原始调用 power(2, 3) 的计算。整个计算的详细情况在显示 14.4 中说明。

### 显示 14.4 计算递归函数调用 power (2, 3)

![](img/5a11fc34633840a56950175c34ea4b9c_837_0.png)

### 自测练习

- 12. 以下程序的输出是什么？

```
#include <iostream>
using namespace std;
int mystery(int n);
//Precondition: n > 1.

int main()
{
    cout << mystery(3);
    return 0;
}

int mystery(int n)
{
    if (n < 1)
        return 1;
    else
        return ( mystery(n - 1) + n );
}
```

- 13. 以下程序的输出是什么？rose 是什么著名的数学函数？

```
#include <iostream>
using namespace std;
int rose(int n);
//Precondition: n >= 0.

int main()
{
    cout << rose(4);
    return 0;
}

int rose(int n)
{
    if (n <= 0)
        return 1;
    else
        return ( rose(n - 1) * n );
}
```

- 14. 重新定义函数 power，使其也适用于负指数。为此，你还必须将返回值的类型更改为 double。重新定义的 power 版本的函数声明和头注释如下：

```
double power(int x, int n);
```

```
//Precondition: If n < 0, then x is not 0.
//Returns x to the power n.
(Hint: x^-n is equal to 1/(x^n).)
```

## 14.3 递归式思维

世界上有两种人：把世界分成两种人的人，和不这样做的人。

> 匿名

### 递归设计技术

在定义和使用递归函数时，你不希望不断意识到栈和挂起的计算。递归的力量在于你可以忽略该细节，让计算机为你进行簿记。考虑显示 14.3 中函数 power 的示例。思考 power 定义的方式如下：

```
power(x, n) returns power (x, n - 1) * x
```

由于 x^n 等于 x^(n-1) * x，因此这是应返回的正确值，前提是计算总是会到达停止情况并正确计算停止情况。因此，在检查定义的递归部分是否正确后，你只需检查递归调用链总是会到达停止情况，并且停止情况总是返回正确值。

当你设计递归函数时，无需跟踪程序中该函数实例的完整递归调用序列。如果函数返回一个值，你只需确认满足以下三个属性即可：

返回值的函数的标准

- 1. 没有无限递归。（递归调用可能导致另一个递归调用，而那个又可能导致另一个，以此类推，但每个这样的递归调用链最终都会到达停止情况。）
- 2. 每个停止情况都返回该情况的正确值。
- 3. 对于涉及递归的情况：如果所有递归调用都返回正确值，那么函数返回的最终值就是正确值。

例如，考虑显示 14.3 中的函数 power：

- 1. 没有无限递归：power(x,n) 的第二个参数在每个递归调用中减 1，因此任何递归调用链最终都必须到达 power(x,0) 情况，即停止情况。因此，没有无限递归。

