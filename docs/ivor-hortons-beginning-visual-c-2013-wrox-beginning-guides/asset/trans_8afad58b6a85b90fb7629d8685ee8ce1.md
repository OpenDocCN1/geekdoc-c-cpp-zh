

这非常有用，但还有一个更强大的功能。functional 头文件的一个扩展定义了 function<> 类模板，你可以使用它为函数对象定义一个包装器；这包括 lambda 表达式。function<> 模板被称为多态函数包装器，因为模板的一个实例可以包装具有给定参数列表和返回类型的各种函数对象。我不会讨论 function<> 类模板的所有细节，但我将展示如何使用它来包装 lambda 表达式。使用 function<> 模板包装 lambda 实际上给 lambda 命名，这不仅提供了在 lambda 表达式内实现递归的可能性，还允许你在多个语句中使用 lambda 或将其传递给多个不同的函数。同一个函数包装器在不同时间还可以包装不同的 lambda 表达式。

要从 function<> 模板创建包装器对象，你需要向 lambda 表达式提供关于返回类型和任何参数类型的信息。下面是如何创建一个 function 类型的对象，它可以包装具有一个 double 类型参数并返回 int 类型值的函数对象：

```
std::function<int(double)> f = [] (double x) ->int { return static_cast<int>(x*x); };
```

function 模板的类型说明是要包装的函数对象的返回类型，后跟括号内的参数类型，并用逗号分隔。让我们尝试一个工作示例，它使用 C++ 语言内置的基本功能以及 function<> 模板。

## 试一试：Lambda 表达式中的递归

此示例将查找一对整数值的最大公因数（HCF）。HCF 是能同时整除两个整数的最大数。HCF 也称为最大公约数（GCD）。以下是代码：

```
// Ex10_16.cpp Wrapping a lambda expression
#include <iostream>
#include <functional>

// Global wrapper for lambda expression computing HCF
std::function<long long(long, long)> hcf =
    [](long m, long n) mutable ->long long{
        if(n == 0) return hcf(m,n);
        long long remainder = m%n;
        if(0 == remainder) return n;
        return hcf(n, remainder);
    };

int main()
{
    // A lambda expression assigned to a function pointer
    // that outputs the highest common factor of the arguments
    auto showHCF = [](long a, long long b){
        std::cout << "For numbers " << a << " and " << b
                  << " the highest common factor is " << hcf(a, b) << std::endl;
    };

    long long a {177195L}, b {108795L};
    showHCF(a,b);
    showHCF(103LL*53*17*97, 31L*29*103);
    showHCF(53LL*941*557*43*29*229, 83LL*89*941*11*17*863*431);
}
```

这将产生以下输出：

```
For numbers 17719 and 18979 the highest common factor is 29
For numbers 9001891 and 9961 the highest common factor is 103
For numbers 7932729108943 and 483489887381237 the highest common factor is 941
```

## 工作原理

你在全局作用域中定义了一个名为 `hcf` 的包装器，用于计算 HCF 的 lambda 表达式：

```
std::function<long long(long long,long long)> hcf =
    [&] (long long m, long long n) mutable ->long long{
        if(m < n) return hcf(n,m);
        long long remainder(m%n);
        if(0 == remainder) return n;
        return hcf(n, remainder);
    };
```

lambda 需要引用 `hcf` 才能工作，并且因为它在 lambda 作用域之外定义，所以你不能为 `hcf` 使用常规函数指针。

lambda 表达式有两个 `long long` 类型的参数并返回 `long long` 类型的值，因此 `hcf` 的类型为：

```
function<long long(long long, long long)>
```

lambda 表达式使用欧几里得方法来查找两个整数值的最大公因数。这涉及用较大的数除以较小的数，如果余数为零，则 HCF 为较小的数。如果余数非零，则过程继续，用之前的较小数除以余数，并重复此过程，直到余数为零。

lambda 表达式的代码假设 `m` 是作为参数传递的两个数中较大的一个，如果不是，则它会交换参数调用 `hcf()`。如果第一个参数是较大的数，则计算 `m` 除以 `n` 后的余数。如果余数为零，则 `n` 是最大公因数并被返回。如果余数不为零，则用 `n` 和余数调用 `hcf()`。

`main()` 中的第一条语句假设 `showHCF` 指针是一个无状态 lambda：

```
auto showHCF = [] (long long a, long long b) {
    std::cout << "For numbers " << a << " and " << b << " the highest common factor is " << hcf(a, b) << std::endl;
};
```

此块输出请求 HCF 的值以及使用 `hcf` 对象生成的 HCF。`main()` 的其余部分通过 `showHCF` 函数指针三次调用此 lambda 以生成你看到的结果。结果表明，`hcf` 指向的 lambda 确实为其参数生成了最大公因数。

你可以使用 `function<>` 类模板来指定函数参数的类型。这使你能够定义一个带有参数的函数，你可以为该参数提供一个参数，该参数可以是函数对象、lambda 表达式或常规函数指针。

## 摘要

本章介绍了 STL 的功能。本章的目标是介绍足够多的 STL 细节，以便你能够自行探索其余部分。尽管这是一个篇幅较大的章节，但我只是触及了 STL 功能的表面，因此我鼓励你进一步探索。

## 练习

- 1. 编写一个程序，从标准输入流读取一些文本（可能涉及多行输入），并将文本中的字母存储在 list<T> 容器中。按升序排序字母并输出它们。

- 2. 使用 priority_queue<T> 容器实现与练习 1 相同的结果。

- 3. 修改 Ex10_12.cpp，使其允许为给定姓名存储多个电话号码。程序的功能应反映这一点：getEntry() 函数应显示给定姓名的所有号码，deleteEntry() 函数应删除特定的人/号码组合。

- 4. 编写一个程序来实现电话簿功能，允许输入姓名以检索一个或多个号码，或输入号码以检索姓名。

- 5. 如你所知，斐波那契数列由整数序列 0, 1, 1, 2, 3, 5, 8, 13, 21, ... 组成，其中前两个整数之后的每个整数都是前两个整数之和（注意该数列有时会省略初始零）。编写一个程序，使用 lambda 表达式用斐波那契数列中的值初始化一个整数向量。

## 本章所学

| 主题 | 概念 |
| :--- | :--- |
| 标准模板库 | STL 包含用于容器、迭代器、算法和函数对象的模板。 |
| 容器 | 容器是用于存储和组织其他对象的类对象。序列容器按序列存储对象，类似于数组。关联容器存储键/对象对的元素，其中键决定该对在容器中的存储位置。 |
| 迭代器 | 迭代器是表现得像指针的对象。迭代器成对使用，通过半开区间定义一组对象，其中第一个迭代器指向系列中的第一个对象，第二个迭代器指向最后一个对象之后的一个位置。 |
| 流迭代器 | 流迭代器是允许你访问或修改流内容的迭代器。 |
| 迭代器类别 | 迭代器有四类：输入和输出迭代器、前向迭代器、双向迭代器和随机访问迭代器。每个后续的迭代器类别提供的功能比前一个更多；因此，输入和输出迭代器提供的功能最少，随机访问迭代器提供的功能最多。 |
| 智能指针 | 智能指针是封装原始指针的模板类类型的对象。通过使用智能指针而不是原始指针，你通常可以避免需要担心删除在堆上分配的对象，从而避免内存泄漏的风险。 |
| 算法 | 算法是作用于由一对迭代器指定的一系列对象的模板函数。 |
| 函数对象 | 函数对象是重载 () 运算符（通过在类中实现 operator()）的类型的对象。STL 定义了大量用于容器和算法的标准函数对象；你也可以编写自己的类来定义函数对象。 |
| Lambda 表达式 | Lambda 表达式定义一个匿名函数对象，而无需显式定义类类型。你可以将 Lambda 表达式作为期望函数对象作为参数的 STL 算法的参数。 |
| 无状态 Lambda 表达式 | 无状态 Lambda 表达式不引用封闭作用域中的任何变量。你可以将无状态 Lambda 表达式的指针存储在函数指针中。 |
| 多态函数包装器 | 多态函数包装器是 function<> 模板的一个实例，你可以使用它来包装函数对象。你也可以使用多态函数包装器来包装 Lambda 表达式。 |

