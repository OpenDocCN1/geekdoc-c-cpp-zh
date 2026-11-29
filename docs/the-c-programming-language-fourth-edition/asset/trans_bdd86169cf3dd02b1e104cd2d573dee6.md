

## 23.6 模板别名

我们可以使用 using 语法或 typedef 语法（§6.5）为类型定义别名。using 语法更为通用，其重要意义在于它可以用来为某个模板定义别名，并绑定该模板的部分实参。考虑：

```cpp
template<typename T, typename Allocator = allocator<T>>
using vector = std::vector<T, Allocator>;

using Cvec = vector<char>; // both arguments are bound
Cvec vc = {'a', 'b', 'c'}; // vc is a vector<char,allocator<char>>
```

```cpp
template<typename T>
using Vec = vector<T,My_alloc<T>>;

// vector using my allocator (2nd argument is bound)
Vec<int> fib = {0, 1, 1, 2, 3, 5, 8, 13};

// fib is a vector<int,My_alloc<int>>
```

一般来说，如果我们绑定了模板的所有实参，就得到一个类型；但如果只绑定其中一部分，则得到一个模板。注意，在别名定义中使用 using 所得到的始终是一个别名。也就是说，当我们使用该别名时，它与直接使用原模板完全等价。例如：

```cpp
vector<char,allocator<char>> vc2 = vc; // vc2 and vc are of the same type
vector<int,My_alloc<int>> verbose = fib; // verbose and fib are of the same type
```

别名与原模板的等价性意味着，如果你对模板进行了特化，那么当你使用该别名时，（正确地）会得到相应的特化。例如：

```cpp
template<int N>
struct int_exact_traits { // idea: int_exact_traits<N>::type is a type with exactly N bits
    using type = int;
};

template<>
struct int_exact_traits<8> {
    using type = char;
};

template<>
struct int_exact_traits<16> {
    using type = short;
};

template<int N>
using int_exact = typename int_exact_traits<N>::type; // define alias for convenient notation

int_exact<8> a = 7; // int_exact<8> is an int with 8 bits
```

如果通过别名无法使用特化，我们就不能声称 int_exact 只是 int_exact_traits<N>::type 的别名；它们的行为将会不同。另一方面，你不能为别名定义特化。如果你能够这样做，人类读者就很容易对究竟特化了什么感到困惑，因此没有提供用于特化别名的语法。

## 23.7 源代码组织

使用模板组织代码有三种相当明显的方式：

-   [1] 在翻译单元中，先包含模板定义，再使用模板。
-   [2] 在翻译单元中，先只包含模板声明，再使用模板；在该翻译单元中稍后（可能在使用之后）包含模板定义。
-   [3] 在翻译单元中，先只包含模板声明，再使用模板；在其他某个翻译单元中定义模板。

出于技术和历史原因，选项 [3]（模板定义与其使用的分离编译）并未提供。迄今为止最常见的做法是在每个使用模板的翻译单元中都包含（通常是 #include）所用模板的定义，并依赖实现来优化编译时间、消除目标代码的重复。例如，我可以在头文件 out.h 中提供一个模板 out()：

```cpp
// file out.h:
#include<iostream>

template<typename T>
void out(const T& t)
{
    std::cerr << t;
}
```

无论哪里需要 out()，我们都会 #include 这个头文件。例如：

```cpp
// file user1.cpp:
#include "out.h"
// use out()
```

以及

```cpp
// file user2.cpp:
#include "out.h"
// use out()
```

也就是说，out() 的定义以及它所依赖的所有声明都被 #include 进了几个不同的编译单元。由编译器负责在需要时（且仅在此需要时）生成代码，并优化读取冗余声明的过程。这种策略对待模板函数的方式与对待内联函数相同。

这种策略的一个明显问题是，用户可能会无意中依赖于那些仅仅为了 out() 的定义而被包含进来的声明。通过采用方法 [2]（“稍后包含模板定义”）、使用命名空间、避免使用宏，以及总体上减少被包含的信息量，可以限制这种危险。理想的做法是将模板定义对其环境的依赖降到最低。

为了在我们简单的 out() 示例中使用“稍后包含模板定义”的方法，我们首先把 out.h 拆分成两个文件。声明放入一个 .h 文件：

```cpp
// file outdecl.h:
template<typename T>
void out(const T & t);
```

定义放入 out.cpp：

```cpp
// file out.cpp:
#include<iostream>

template<typename T>
void out(const T & t)
{
    std::cerr << t;
}
```

现在用户把两者都 #include 进来：

```cpp
// file user3.cpp:
#include "out.h"
#include "out.cpp"
// use out()
```

这将模板实现对用户代码产生不良影响的可能性降到最低。遗憾的是，它同时也增加了用户代码中的某些东西（比如一个宏）对模板定义产生不良影响的可能性。

一如既往，非内联、非模板函数以及静态成员（§16.2.12）必须在某个编译单元中具有唯一定义。这意味着，最好不要在那些本来会被包含进许多翻译单元的模板中使用这类成员。正如 out() 所示，模板函数的定义可能会在不同的翻译单元中重复出现，因此要警惕那些可能微妙地改变定义含义的上下文：

```cpp
// file user1.cpp:
#include "out.h"
// use out()
```

以及

```cpp
// file user4.cpp:
#define std MyLib
#include "out.cpp"
// use out()
```

这种阴险且容易出错的宏用法改变了 out 的定义，使得 user4.cpp 中的定义与 user1.cpp 中的不同。这是一个错误，但实现可能捕获不到这个错误。这类错误在大型程序中可能非常难以发现，因此要小心地把模板对上下文的依赖降到最低，并对宏保持高度怀疑（§12.6）。

如果你需要对实例化上下文进行更多控制，可以使用显式实例化和 extern 模板（§26.2.2）。

### 23.7.1 链接

模板的链接规则就是所生成的类和函数的链接规则（§15.2、§15.2.3）。这意味着，如果类模板的布局或内联函数模板的定义发生变化，所有使用该类的代码都必须重新编译。

对于定义在头文件中并被“到处”包含的模板，这可能意味着大量的重新编译，因为模板往往会在头文件中包含大量信息，比使用 .cpp 文件的非模板代码更多。特别是，如果使用动态链接库，就必须注意模板的所有使用都有一致的定义。

有时，可以通过把复杂模板库的使用封装在具有非模板接口的函数中，来最小化对模板库变化的暴露。例如，我可能想用某个支持多种类型的通用数值库来实现一些计算（例如第 29 章、§40.4、§40.5、§40.6）。然而，我往往知道自己计算所用的类型。

例如，在某个程序中我可能始终使用 double 和 `vector<double>`。在这种情况下，我可以定义：

```cpp
double accum(const vector<double>& v)
{
    return accumulate(v.begin(),v.end(),0.0);
}
```

有了这个定义，我就可以在自己的代码中使用 accum() 的简单非模板声明：`double accum(const vector<double>& v);`

对 `std::accumulate` 的依赖已经消失在一个我的其余代码看不到的 .cpp 文件中。而且，我只需在那个 .cpp 文件中承担 `#include<numeric>` 带来的编译时间开销。

注意，我借机简化了 accum() 的接口，与 `std::accumulate()` 相比更为简单。通用性是优秀模板库的关键属性，但在某个特定应用中，它可能被视为复杂性的来源。

我猜自己不会把这项技术用于标准库模板。那些模板多年来都很稳定，并且实现方都了解它们。特别是，我没有费心去封装 `vector<double>`。然而，对于更复杂、更冷僻或经常变化的模板库，这样的封装可能很有用。

## 23.8 建议

-   [1] 使用模板来表达适用于多种实参类型的算法；§23.1。
-   [2] 使用模板来表达容器；§23.2。
-   [3] 注意 `template<class T>` 和 `template<typename T>` 是同义的；§23.2。

