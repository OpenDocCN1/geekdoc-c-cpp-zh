

如显示 5.13 所示。我们还通过在行首放置 // 将原始代码行注释掉了。这告诉编译器忽略原始代码行，但仍将其保留在程序中供我们参考。如果我们希望恢复代码，只需删除 //，而不必在代码被删除时重新输入该行。

通过检查 cout 语句的结果，我们现在已经确定了错误的确切位置。在此例中，转换因子未正确计算。由于我们将转换因子设置为 5 / 9，

## 显示 5.13 使用 cout 语句进行调试

```
1 #include <iostream>
2 
3 using namespace std;
4 
5 int main()
6 {
7     double fahrenheit;
8     double celsius;
9 
10    cout << "Enter temperature in Fahrenheit." << endl;
11    cin >> fahrenheit;
12 
13    // Comment out original line of code but leave it
14    // in the program for your reference
15    // celsius = (5 / 9) * (fahrenheit - 32);
16 
17    // Add cout statements to verify (5 / 9) and (fahrenheit - 32)
18    // are computed correctly
19    double conversionFactor = 5 / 9;
20    double tempFahrenheit = (fahrenheit - 32);
21 
22    cout << "fahrenheit - 32 = " << tempFahrenheit << endl;
23    cout << "conversionFactor = " << conversionFactor << endl;
24    celsius = conversionFactor * tempFahrenheit;
25    cout << "Temperature in Celsius is " << celsius << endl;
26 
27    return 0;
28 }
```

### 示例对话

Enter temperature in Fahrenheit.
100
fahrenheit - 32 = 68
conversionFactor = 0
Temperature in Celsius is 0

这指示编译器计算两个整数的除法，结果为零。简单的修复方法是执行浮点除法而非整数除法，方法是将一个操作数更改为浮点类型，例如：

```
double conversionFactor = 5.0 / 9;
```

一旦确定了错误，我们现在可以删除或注释掉调试代码，并通过修改计算公式的行来返回原始程序的更正版本，如下所示：

```
celsius = (5.0 / 9) * (fahrenheit - 32);
```

添加调试代码和插入 cout 语句是一种简单的技术，适用于几乎所有编程环境。然而，向程序中添加大量 cout 语句有时可能很繁琐。此外，cout 语句的输出可能很长或难以解释，引入调试代码甚至可能引入新错误。许多编译器和集成开发环境包含一个名为调试器的独立程序，它允许程序员在称为断点的特定代码行处停止程序执行，并逐行执行代码。当调试器逐行执行代码时，程序员可以检查变量的内容，甚至手动更改存储在变量中的值。查看关键变量的值不需要 cout 语句。调试器的界面、命令和功能在不同的 C++ 编译器中有所不同，因此请查阅用户手册或咨询讲师，了解如何使用这些功能。

## assert 宏

在第 5.3 节中，我们讨论了子程序的前置条件和后置条件的概念。assert 宏是一种工具，用于确保在 assert 语句的位置满足预期条件。如果条件不满足，程序将显示错误消息并中止。要使用 assert，首先使用以下包含语句在程序中包含 assert 的定义：

```
#include <cassert>
```

要使用 assert，在希望强制执行断言的位置添加以下代码行，使用应计算为 true 的布尔表达式：

```
assert(boolean_expression);
```

assert 语句是一个宏，是一种类似于函数的结构。例如，考虑一个使用牛顿法计算数字 n 平方根的子程序：

sqrt_{i+1} = \frac{1}{2} \left( sqrt_i + \frac{n}{sqrt_i} \right)

此处 sqrt_0 = 1，且随着 i 趋向于无穷大，sqrt_i 趋近于 n 的平方根。实现此算法的子程序要求 n 为正数，且重复计算的迭代次数也为正数。我们可以通过向子程序添加 assert 来保证此条件，如下所示：

```
// Approximates the square root of n using Newton's
// Iteration.
// Precondition: n is positive, num_iterations is positive
// Postcondition: returns the square root of n
double newton_sqrtroot(double n, int num_iterations)
{
    double answer = 1;
    int i = 0;

    assert((n > 0) && (num_iterations > 0));
    while (i < num_iterations)
    {
        answer = 0.5 * (answer + n / answer);
        i++;
    }
    return answer;
}
```

如果尝试使用任何负参数执行此子程序，程序将中止并显示失败的断言。assert 语句可以以类似方式用于任何希望强制执行的断言，是防御性编程的绝佳技术。

如果你打算分发程序，可能不希望可执行程序包含 assert 语句，因为用户可能会收到他们无法理解的错误消息。如果你向代码中添加了许多 assert 语句，逐一删除它们可能很繁琐。幸运的是，你可以通过在程序开头（在 <cassert> 的包含语句之前）添加以下行来禁用所有 assert 宏：

```
#define NDEBUG
#include <cassert>
```

如果你后来修改程序并需要再次调试它，可以通过删除行 #define NDEBUG（或将其注释掉）来重新启用 assert 语句。

## 自测练习

- 23. 如果计算语句：x = (x * y / z)；如何使用 assert 宏避免除以零？

- 24. 什么是调试器？

- 25. 你可以使用哪些一般技术来确定错误的来源？

## 章节摘要

- 程序中的所有子任务都可以实现为函数，可以是返回值的函数，也可以是 `void` 函数。

- 形式参数是一种占位符，在调用函数时用函数参数填充。执行此替换有两种方法：按值传递和按引用传递。

- 在按值传递替换机制中，参数的值替换其对应的形式参数。在按引用传递替换机制中，参数应为变量，整个变量替换对应的参数。

- 在函数定义中指示按引用传递参数的方法是在形式参数的类型后附加和号 &。

- 对应按值传递参数的实参不能通过函数调用更改。对应按引用传递参数的实参可以通过函数调用更改。如果你希望函数更改变量的值，则必须使用按引用传递参数。

- 编写函数声明注释的好方法是使用前置条件和后置条件。前置条件说明在调用函数时假设为真的内容。后置条件描述函数调用的效果；也就是说，后置条件说明在前置条件成立的情况下，函数执行后将为真的内容。

- 每个函数都应该在程序中进行测试，该程序中的其他所有函数都已完全测试和调试。

- 驱动程序是仅用于测试函数的程序。

- 函数的简化版本称为桩。桩用于替代尚未测试（或可能甚至未编写）的函数定义，以便可以测试程序的其余部分。

- 调试器、策略性放置的 cout 语句以及 assert 宏都是可帮助你调试程序的工具。

