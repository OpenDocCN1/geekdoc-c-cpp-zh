

struct Index {
    operator int();
    // ...
};

void f(vector<int>& v, short s, Index i)
{
    int i1 = get <nth<int>>(v); // exact match
    int i2 = get <nth<int>>(v, s); // standard conversion: short to int
    int i3 = get <nth<int>>(v, i); // user-defined conversion: Index to int
}

这种记法有时称为显式特化（§23.5.1）。

## 23.6 模板别名

我们可以使用 using 语法或 typedef 语法（§6.5）为类型定义别名。using 语法在一个重要意义上更为通用：它可以用于为某些参数已绑定的模板定义别名。请看：

```
template<typename T, typename Allocator = allocator<T>> class vector;
using Vec = vector<char>; // both arguments are bound
Vec vc = { 'a', 'b', 'c' }; // vc is a vector<char,allocator<char>>
```

```
template<typename T>
using Vec = vector<T,My_alloc<T>>; // vector using my allocator (2nd argument is bound)
Vec<int> fib = { 0, 1, 1, 2, 3, 5, 8, 13}; // fib is a vector<int,My_alloc<int>>
```

一般来说，如果绑定了模板的所有参数，我们得到的是一个类型；但如果只绑定了一部分参数，我们得到的是一个模板。请注意，在别名定义中，using 所得到的始终是一个别名。也就是说，当我们使用别名时，它与使用原始类型完全等价。例如：

```
vector<char,allocator<char>> vc2 = vc; // vc2 and vc are of the same type
vector<int,My_alloc<int>> verbose = fib; // verbose and fib are of the same type
```

别名与原始模板的等价性意味着，如果你对模板进行了特化，那么在使用别名时，你（正确地）会得到这些特化。例如：

```
template<int>
struct int_exact_traits { // idea: int_exact_traits<N>::type is a type with exactly N bits
    using type = int;
};
```

```
template<>
struct int_exact_traits<8> {
    using type = char;
};
```

```
template<>
struct int_exact_traits<16> {
    using type = short;
};
```

```
template<int N>
using int_exact = typename int_exact_traits<N>::type; // define alias for convenient notation
int_exact<8> a = 7; // int_exact<8> is an int with 8 bits
```

如果特化不能通过别名使用，我们就不能声称 `int_exact` 只是 `int_exact_traits<N>::type` 的一个别名：它们的行为会有所不同。另一方面，你不能为别名定义特化。如果可以这样做，人类读者很容易搞混到底特化了什么，因此不提供为别名特化的语法。

## 23.7 源代码组织

使用模板组织代码有三种相当明显的方法：

- [1] 在翻译单元中，在使用模板之前包含模板定义。
- [2] 在翻译单元中，在使用模板之前仅包含模板声明。在翻译单元的后面包含模板定义（可能在使用之后）。
- [3] 在翻译单元中，在使用模板之前仅包含模板声明。在其他翻译单元中定义模板。

出于技术和历史原因，选项 [3]（模板定义及其使用的分离编译）不提供。最常见的方法是，在使用模板的每个翻译单元中包含（通常是 `#include`）你所使用的模板的定义，并依赖你的实现来优化编译时间并消除目标代码重复。例如，我可能会在头文件 `out.h` 中提供一个模板 `out()`：

```
// file out.h:
#include <iostream>
template<typename T>
void out(const T& t)
{
    std::cerr << t;
}
```

我们会在需要 `out()` 的地方 `#include` 这个头文件。例如：

```
// file user1.cpp:
#include "out.h"
// use out()
```

和

```
// file user2.cpp:
// #include "out.h"
// use out()
```

也就是说，out() 的定义及其所依赖的所有声明都会在多个不同的编译单元中被 #include。编译器负责在需要时（仅在需要时）生成代码，并优化读取冗余定义的过程。这种策略将模板函数与内联函数以相同的方式对待。

这种策略的一个明显问题是，用户可能会意外地依赖于仅为了定义 out() 而包含的声明。可以通过采用方法 [2]“稍后包含模板定义”、使用命名空间、避免使用宏，以及通常减少包含的信息量来限制这种危险。理想情况是尽量减少模板定义对其环境的依赖。

要为我们简单的 out() 示例使用“稍后包含模板定义”的方法，我们首先将 out.h 拆分为两个文件。声明放入一个 .h 文件：

```
// file outdecl.h:
template<typename T>
void out(const T& t);
```

定义放入 out.cpp：

```
// file out.cpp:
#include <iostream>
template<typename T>
void out(const T& t)
{
    std::cerr << t;
}
```

用户现在 #include 这两个文件：

```
// file user3.cpp:
#include "outdecl.h"
#include "out.cpp"
// use out()
```

这将模板实现对用户代码产生不利影响的可能性降到最低。不幸的是，它也增加了用户代码中的某些东西（例如宏）对模板定义产生不利影响的可能性。

与往常一样，非内联、非模板函数和静态成员（§16.2.12）必须在某个编译单元中具有唯一定义。这意味着，对于那些否则会被包含在许多翻译单元中的模板，最好不要使用此类成员。如 out() 所示，模板函数的定义可能会在不同的翻译单元中复制，因此要警惕那些可能会微妙改变定义含义的上下文：

```
// file user1.cpp:

#include "out.h"
// use out()
```

和

```
// file user4.cpp:

#define std MyLib
#include "out.cpp"
// use out()
```

这种狡猾且容易出错的宏使用改变了 out 的定义，使得 user4.cpp 的定义与 user1.cpp 不同。这是一个错误，但实现可能无法捕获这种错误。这种错误在大型程序中可能非常难以检测，因此要小心尽量减少模板的上下文依赖，并对宏保持高度警惕（§12.6）。

如果你需要更多地控制实例化的上下文，可以使用显式实例化和 extern 模板（§26.2.2）。

### 23.7.1 链接

模板的链接规则与生成的类和函数的链接规则相同（§15.2, §15.2.3）。这意味着，如果类模板的布局或内联函数模板的定义发生变化，所有使用该类或函数的代码都必须重新编译。

对于定义在头文件中并被“到处包含”的模板，这可能意味着大量的重新编译，因为模板倾向于在头文件中包含大量信息，比使用 .cpp 文件的非模板代码更多。特别是，如果使用动态链接库，必须注意确保模板的所有使用都被一致地定义。

有时，可以通过将复杂模板库的使用封装在具有非模板接口的函数中，来最小化对其变化的暴露。例如，我可能希望使用一个支持多种类型的通用数值库来实现一些计算（例如，第 29 章，§40.4、§40.5、§40.6）。然而，我通常知道用于计算的类型。例如，在一个程序中，我可能会始终使用 doubles 和 vector<double>。在这种情况下，我可以定义：

```
double accum(const vector<double>& v)
{
    return accumulate(v.begin(),v.end(),0.0);
}
```

有了这个，我可以在代码中使用 accum() 的简单非模板声明：

```
double accum(const vector<double>& v);
```

对 std::accumulate 的依赖已消失到其余代码看不到的 .cpp 文件中。此外，我只在那个 .cpp 文件中承受 #include <numeric> 的编译时间开销。

