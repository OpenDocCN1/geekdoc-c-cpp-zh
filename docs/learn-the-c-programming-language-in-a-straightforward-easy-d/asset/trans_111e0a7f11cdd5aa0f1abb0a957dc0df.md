

{
return 123;
}

在我们的 main.cpp 文件中，我们还包含了上述头文件并调用了该函数：

```
#include "mylibrary.h"

int main()
{
	int x = myfunction();
}
```

我们多次包含同一个头文件。这会增加编译时间。

模块只被包含一次，我们不需要将代码分为接口和实现。一种方法是使用一个单一的模块文件，例如 mymodule.cpp，在其中提供此函数的完整实现和导出。

要创建一个实现并导出上述函数的简单模块文件，我们编写：

```
mymodule.cpp:

export module mymodule;

export int myfunction() { return 123; }
```

## 第40章 C++ 标准

说明：export module mymodule; 行表示该文件中有一个名为 mymodule 的模块。在第二行中，函数上的 export 说明符意味着一旦模块被导入主程序，该函数将可见。

我们在主程序中通过编写 import mymodule; 语句来包含该模块。

main.cpp:

```
import mymodule;

int main()
{
	int x = myfunction();
}
```

在我们的主程序中，我们导入模块并调用导出的 myfunction() 函数。

模块也可以提供实现，但不需要导出它。如果我们不希望函数对主程序可见，将在模块中省略 export 说明符。这使得实现对模块是私有的：

```
export module mymodule;
export int myfunction() { return 123; }
int myprivatefunction() { return 456; }
```

如果我们有一个带有命名空间的模块，并且该命名空间内的声明被导出，则整个命名空间都会被导出。在该命名空间内，只有导出的函数是可见的 示例：

```
mymodule2.cpp:
export module mymodule2;
namespace MyModule
{
    export int myfunction() { return 123; }
}
```

```
main2.cpp:
import mymodule2;
int main()
{
    int x = MyModule::myfunction();
}
```

### 40.4.2 概念

还记得提供泛型类型 T 的类模板和函数模板吗？如果我们希望模板参数 T 满足某些要求，则使用概念。换句话说，我们希望 T 满足某些编译时标准。概念的签名如下：

```
template <typename T>
concept concept_name = requires (T var_name) { requirement_expression; };
```

第二行定义了一个概念名称，后跟保留字 requires，然后是可选的模板参数 T 和局部 var_name，最后是 requirement_expression，它是 bool 类型的 constexpr。

简而言之，概念谓词指定了模板参数必须满足的要求，以便在模板中使用。有些要求我们可以自己编写，有些是预先制作好的。

可以说，概念将类型限制为某些要求。它们也可以被视为一种针对模板类型的编译时断言。

例如，如果我们希望模板参数可以加一，则为其指定如下概念：

```
template <typename T>
concept MustBeIncrementable = requires (T x) { x += 1; };
```

## 第40章 C++ 标准

在模板中使用此概念，我们编写：

```
template<MustBeIncrementable T>
void myfunction(T x)
{
 // code goes in here
}
```

将概念包含到模板中的另一种方法是：

```
template<typename T> requires MustBeIncrementable <T>
void myfunction(T x)
{
 // code goes in here
}
```

一个完整的工作示例如下：

```
#include <iostream>
#include <concepts>

template <typename T>
concept MustBeIncrementable = requires (T x) { x++; };

template<MustBeIncrementable T>
void myFunction(T x)
{
    x += 1;
    std::cout << x << '\n';
}

int main()
{
    myFunction<char>(42); // OK
    myFunction<int>(123); // OK
    myFunction<double>(345.678); // OK
}
```

此概念确保我们的类型为 T 的参数 x 必须能够接受 ++ 运算符，并且该参数必须能够加一。此检查在编译时执行。对于 char、int 和 double 类型，该要求确实成立。如果我们使用了不满足该要求的类型，编译器将发出编译时错误。

我们可以组合多个概念。例如，让我们有一个要求 T 参数是偶数或奇数的概念。

```
template <typename T>
concept MustBeEvenOrOdd = requires (T x) { x % 2; };
```

现在我们的模板可以同时包含 MustBeIncrementable 和 MustBeEvenOrOdd 概念：

```
template <typename T> requires MustBeIncrementable<T> && MustBeEvenOrOdd<T>
void myfunction(T x)
{
    // code goes in here
}
```

关键字 requires 既用于概念中的表达式，也用于将概念包含到我们的模板类/函数中。

包含两个概念要求的完整程序如下：

```
#include <iostream>
#include <concepts>

template <typename T>
concept MustBeIncrementable = requires (T x) { x++; };

template <typename T>
concept MustBeEvenOrOdd = requires (T x) { x % 2; };

template<typename T> requires MustBeIncrementable<T> && MustBeEvenOrOdd<T>
void myfunction(T x)
{
    std::cout << "The value conforms to both conditions: " << x << '\n';
}
```

## 第40章 C++ 标准

```
int main()
{
    myfunction<char>(123); // OK
    myfunction<int>(124); // OK
    myfunction<double>(345); // Error, a floating point number is not even
    // not odd
}
```

在此示例中，如果两个概念要求在编译时都评估为 true，则将实例化模板。只有 myfunction<char>(123); 和 myfunction<int>(124); 函数可以被实例化并通过编译。char 和 int 类型的参数确实可以加一，并且可以是偶数或奇数。但是，语句 myfunction<double>(345); 不能通过编译。原因是第二个要求 MustBeEvenOrOdd 未满足，因为浮点数既不是奇数也不是偶数。

重要！两个概念都表示：对于类型 T 的每个 x，代码块 {} 内的语句编译通过，仅此而已。它只是编译。如果编译通过，则该类型的要求已满足。

如果我们希望类型 T 具有一个成员函数，例如 .empty()，并且希望该函数的结果可转换为 bool 类型，我们编写：

```
template <typename T>
concept HasMemberFunction requires (T x)
{
    { x.empty() } -> std::convertible_to<bool>;
};
```

C++20 标准中有多个预定义概念。它们检查类型是否满足某些要求。这些预定义概念位于 <concepts> 头文件中。其中一些是：

- a. std::integral - 指定类型应为整型
- b. std::boolean - 指定类型可用作布尔类型
- c. std::move_constructible - 指定特定类型的对象可以使用移动语义构造
- d. std::movable - 指定某类型 T 的对象可以被移动
- e. std::signed_integral - 表示类型既是整型又是有符号整型

### 40.4.3 Lambda 模板

我们现在可以在 Lambda 函数中使用模板语法。示例：

```
auto mylambda = []<typename T>(T param)
{
    // code
};
```

例如，要使用带模板的 Lambda 表达式打印泛型类型名称，我们将编写：

```
#include <iostream>
#include <vector>
#include <typeinfo>

int main()
{
    auto mylambda = []<typename T>(T param)
    {
        std::cout << typeid(T).name() << '\n';
    };

    std::vector<int> v = { 1, 2, 3, 4, 5 };
    mylambda(v); // integer

    std::vector<double> v2 = { 3.14, 123.456, 7.13 };
    mylambda(v2); // double
}
```

## 第40章 C++ 标准

### 40.4.4 [likely] 和 [unlikely] 属性

如果我们知道某些执行路径比其他路径更有可能被执行，可以通过放置属性来帮助编译器优化代码。我们在更有可能执行的语句前使用 [[likely]] 属性。我们也可以在不太可能执行的语句前放置 [[unlikely]] 属性。例如，这些属性可以用于 switch 语句内的 case 分支：

```
#include <iostream>

void mychoice(int i)
{
    switch (i)
    {
```

