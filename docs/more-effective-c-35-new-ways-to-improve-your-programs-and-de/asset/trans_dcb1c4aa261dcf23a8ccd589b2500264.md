
运算符的赋值版本位于类的公共接口中，因此独立运算符永远不需要成为类的友元。

如果你不介意将所有独立运算符放在全局作用域中，可以使用模板来消除编写独立函数的需要：

```
template<class T>
const T operator+(const T& lhs, const T& rhs)
{
    return T(lhs) += rhs;    // see discussion below
}

template<class T>
const T operator-(const T& lhs, const T& rhs)
{
    return T(lhs) -= rhs;    // see discussion below
}
...
```

有了这些模板，只要为某个类型 T 定义了运算符的赋值版本，如果需要，相应的独立运算符就会自动生成。

这一切固然很好，但迄今为止我们尚未考虑效率问题，而效率毕竟是本章的主题。这里值得注意的效率方面有三点。首先，一般来说，运算符的赋值版本比独立版本更高效，因为独立版本通常必须返回一个新对象，这会带来临时对象的构造和析构开销（参见条款 19 和 20）。运算符的赋值版本写入其左侧参数，因此不需要生成临时对象来保存运算符的返回值。

第二点是，通过同时提供运算符的赋值版本和独立版本，你允许你的类的客户端在效率和便利性之间做出艰难的权衡。也就是说，你的客户端可以决定是否像这样编写代码：

```
Rational a, b, c, d;
...
result = a + b + c + d;    // probably uses 3 temporary
                           // objects, one for each call
                           // to operator+
```

或者像这样：

```
result = a;    // no temporary needed
result += b;   // no temporary needed
result += c;   // no temporary needed
result += d;   // no temporary needed
```

前者更容易编写、调试和维护，并且大约 80% 的时间提供可接受的性能（参见条款 16）。后者更高效，而且，人们认为，对汇编语言程序员来说更直观。通过提供这两种选择，你让客户端使用更易读的独立运算符来开发和调试代码，同时仍保留用更高效的运算符赋值版本替换它们的权利。此外，通过用赋值版本来实现独立运算符，你确保当客户端在两者之间切换时，操作的语义保持不变。

最后关于效率的观察涉及实现独立运算符。再看一下 operator+ 的实现：

```
template<class T>
const T operator+(const T& lhs, const T& rhs)
{
    return T(lhs) += rhs;
}
```

表达式 T(lhs) 是对 T 的拷贝构造函数的调用。它创建一个值与 lhs 相同的临时对象。然后使用这个临时对象与 rhs 一起调用 operator+=，并将该操作的结果从 operator+ 返回。这段代码似乎过于晦涩。难道不应该像这样写吗？

```
template<class T>
const T operator+(const T& lhs, const T& rhs)
{
    T result(lhs);        // copy lhs into result
    return result += rhs; // add rhs to it and return
}
```

这个模板与上面的模板几乎等价，但有一个关键区别。第二个模板包含一个名为 result 的命名对象。由于该对象有名称，直到最近，返回值优化（参见条款 20）对于这种 operator+ 实现一直不可用（参见第 104 页的脚注）。第一个实现始终符合返回值优化的条件，因此你使用的编译器更有可能为其生成优化后的代码。

现在，诚实原则迫使我指出，表达式

```
return T(lhs) += rhs;
```

比大多数编译器愿意用于返回值优化的表达式更复杂。因此，上面的第一个实现可能会在函数内部让你付出一个临时对象的代价，就像使用名为 result 的命名对象一样。然而，事实是，无名对象在历史上比命名对象更容易消除，因此在命名对象和临时对象之间做出选择时，使用临时对象可能更好。它永远不会比它的命名同事花费更多，而且，尤其是在旧编译器上，它可能花费更少。

关于命名对象、无名对象和编译器优化的所有这些讨论都很有趣，但让我们不要忘记大局。大局是，运算符的赋值版本（例如 `operator+=`）通常比这些运算符的独立版本（例如 `operator+`）更高效。作为库设计者，你应该同时提供两者；作为应用程序开发者，当性能至关重要时，你应该考虑使用运算符的赋值版本而不是独立版本。

## 条款 23：考虑替代库。

库设计是一门妥协的艺术。理想的库应该小巧、快速、强大、灵活、可扩展、直观、普遍可用、支持良好、无使用限制且无缺陷。但这样的库并不存在。针对大小和速度优化的库通常不可移植。功能丰富的库很少直观。无缺陷的库范围有限。在现实世界中，你不可能什么都有；总得有所取舍。

不同的设计者对这些标准赋予不同的优先级。因此，他们在设计中牺牲的东西也不同。结果是，提供类似功能的两个库具有截然不同的性能特征，这并不罕见。

例如，考虑 iostream 和 stdio 库，这两个库每个 C++ 程序员都应该可以使用。iostream 库相对于其 C 版本有几个优势。例如，它是类型安全的，并且可扩展。然而，就效率而言，iostream 库通常不如 stdio，因为 stdio 通常产生的可执行文件比 iostream 产生的更小、更快。

首先考虑速度问题。了解 iostream 和 stdio 之间性能差异的一种方法是同时使用这两个库运行基准应用程序。现在，重要的是要记住，基准测试会说谎。不仅很难找到一组与程序或库“典型”用法相对应的输入，而且除非你有可靠的方法来确定你或你的客户有多“典型”，否则也是无用的。尽管如此，基准测试可以对解决问题的不同方法的相对性能提供 _一些_ 洞察，因此，虽然完全依赖它们是愚蠢的，但忽视它们也是愚蠢的。

让我们来看一个简单的基准程序，它只测试最基本的 I/O 功能。该程序从标准输入读取 30,000 个浮点数，并以固定格式将它们写入标准输出。iostream 和 stdio 库之间的选择在编译期间进行，由预处理器符号 `STDIO` 决定。如果定义了该符号，则使用 stdio 库；否则使用 iostream 库。

```cpp
#ifdef STDIO
#include <stdio.h>
#else
#include <iostream>
#include <iomanip>
using namespace std;
#endif
```

```cpp
const int VALUES = 30000;   // # of values to read/write
int main()
{
    double d;
    for (int n = 1; n <= VALUES; ++n) {
#ifdef STDIO
        scanf("%lf", &d);
        printf("%10.5f", d);
#else
        cin >> d;
        cout << setw(10)       // set field width
             << setprecision(5)   // set decimal places
             << setiosflags(ios::showpoint) // keep trailing 0s
             << setiosflags(ios::fixed)     // use these settings
             << d;
#endif
        if (n % 5 == 0) {
#ifdef STDIO
        printf("\n");
#else
        cout << '\n';
#endif
        }
    }
    return 0;
}
```

当该程序以正整数的自然对数作为输入时，它会产生如下输出：
