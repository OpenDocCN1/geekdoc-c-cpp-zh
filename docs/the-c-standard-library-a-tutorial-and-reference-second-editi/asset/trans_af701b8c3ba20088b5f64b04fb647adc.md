

```cpp
// print maximum of floating-point types
  cout << "max(float): "
        << numeric_limits<float>::max() << endl;
  cout << "max(double): "
        << numeric_limits<double>::max() << endl;
  cout << "max(long double): "
        << numeric_limits<long double>::max() << endl;
  cout << endl;

  // print whether char is signed
  cout << "is_signed(char): "
        << numeric_limits<char>::is_signed << endl;
  cout << endl;

  // print whether numeric limits for type string exist
  cout << "is_specialized(string): "
        << numeric_limits<string>::is_specialized << endl;
```

该程序的输出依赖于平台。以下是该程序的一个可能输出：

```
max(short): 32767
max(int):    2147483647
max(long):   2147483647

max(float):  3.40282e+38
max(double): 1.79769e+308
max(long double): 1.79769e+308

is_signed(char): false

is_specialized(string): false
```

最后一行表明，对于 string 类型未定义任何数值限制。这很合理，因为字符串不是数值。然而，此示例表明，你可以针对任意类型查询其是否定义了数值限制。

## 5.4 类型特征与类型工具

C++ 标准库中几乎所有内容都是基于模板的。为了支持模板编程（有时也称为元编程），提供了模板工具，以帮助程序员和库实现者。

类型特征（Type traits）是与 TR1 一同引入并随 C++11 扩展的一种机制，用于根据类型定义行为。它们可以用于为提供特殊能力的类型优化代码。

其他工具，如引用和函数包装器，也可能很有帮助。

### 5.4.1 类型特征的目的

类型特征提供了一种处理类型属性的方式。它是一个模板，在编译时根据一个或多个传递的模板参数（通常是类型）产生特定的类型或值。

请看以下示例：

```cpp
template <typename T>
void foo (const T& val)
{
    if (std::is_pointer<T>::value) {
        std::cout << "foo() called for a pointer" << std::endl;
    }
    else {
        std::cout << "foo() called for a value" << std::endl;
    }
    ...
}
```

这里，定义在 <type_traits> 中的特征 std::is_pointer 用于检查类型 T 是否为指针类型。事实上，is_pointer<> 会产生类型 true_type 或 false_type，其 ::value 分别产生 true 或 false。因此，如果传递的参数 val 是指针，foo() 将输出 foo() called for a pointer。

但是请注意，你不能这样做：

```cpp
template <typename T>
void foo (const T& val)
{
    std::cout << (std::is_pointer<T>::value ? *val : val)
              << std::endl;
}
```

原因是 *val 和 val 都会生成代码。即使传递一个 int 使得表达式 is_pointer<T>::value 在编译时产生 false，代码也会展开为：

```cpp
cout << (false ? *val : val) << endl;
```

这无法编译，因为 *val 对于 int 来说是一个无效表达式。

但你可以这样做：

```cpp
// foo() implementation for pointer types:
template <typename T>
void foo_impl (const T& val, std::true_type)
{
 std::cout << "foo() called for pointer to " << *val
 << std::endl;
}
```

```cpp
// foo() implementation for non-pointer types:
template <typename T>
void foo_impl (const T& val, std::false_type)
{
 std::cout << "foo() called for value to " << val
 << std::endl;
}
```

```cpp
template <typename T>
void foo (const T& val)
{
 foo_impl (val, std::is_pointer<T>());
}
```

这里，在 foo() 内部，表达式 std::is_pointer<T>() 在编译时会产生 std::true_type 或 std::false_type，从而决定实例化哪个提供的 foo_impl() 重载。

这比提供两个 foo() 重载（一个用于普通类型，一个用于指针类型）要好在哪里？

```cpp
template <typename T>
void foo (const T& val); // general implementation
```

```cpp
template <typename T>
void foo<T*>(const T& val); // partial specialization for pointers
```

一个答案是，有时需要太多的重载。一般来说，类型特征的威力更多地来自于它们是泛型代码的构建块，这可以通过两个示例来演示。

### 针对整型的灵活重载

在 [Becker:LibExt] 中，Pete Becker 给出了一个很好的示例，我在此稍作修改。假设你有一个函数 foo()，它应该针对整型和浮点型参数分别实现。通常的方法是为所有可用的整型和浮点型重载此函数：21

```cpp
void foo (short);
    // provide integral version
void foo (unsigned short);
void foo (int);
...
void foo (float);
    // provide floating-point version
void foo (double);
void foo (long double);
```

这种重复不仅乏味，还引入了一个问题：它可能不适用于新的整型或浮点型，无论是标准提供的（如 long long）还是用户定义的类型。

使用类型特征，你可以改为提供以下内容：

```cpp
template <typename T>
void foo_impl (T val, true_type);
    // provide integral version
template <typename T>
void foo_impl (T val, false_type);
    // provide floating-point version
template <typename T>
void foo (T val)
{
    foo_impl (val, std::is_integral<T>());
}
```

因此，你提供两个实现——一个用于整型，一个用于浮点型——并根据 std::is_integral<> 对该类型产生的结果来选择正确的实现。

### 处理公共类型

类型特征的另一个实用示例是需要处理两个或多个类型的“公共类型”。这是一种我可以用来处理两个不同类型值的类型，前提是存在公共类型。例如，它将是两个不同类型值的最小值或和的适当类型。否则，如果我想实现一个返回两个不同类型值中最小值的函数，其返回类型应该是什么：

```cpp
template <typename T1, typename T2>
??? min (const T1& x, const T2& y);
```

21 根据 C++ 标准，整型术语包括 bool 和字符类型，但此处并非此意。

使用类型特征，你可以简单地使用 `std::common_type<>` 来声明此类型：

```cpp
template <typename T1, typename T2>
typename std::common_type<T1,T2>::type min (const T1& x, const T2& y);
```

例如，表达式 `std::common_type<T1,T2>::type` 如果两个参数都是 `int` 则产生 `int`，如果一个是 `int` 另一个是 `long` 则产生 `long`，如果一个是 `string` 另一个是 `string` 字面量（类型 `const char*`）则产生 `std::string`。

它是如何做到的呢？嗯，它只是使用为运算符 `? :` 实现的规则，该运算符必须根据两个操作数的类型产生一个结果类型。事实上，`std::common_type<>` 的实现如下：

```cpp
template <typename T1, typename T2>
struct common_type<T1,T2> {
    typedef decltype(true? declval<T1>(): declval<T2>()) type;
};
```

其中 `decltype` 是 C++11 的新关键字（参见 *第 3.1.11 节，第 32 页*），用于产生表达式的类型，而 `declval<>` 是一个辅助特征，用于在不求值的情况下提供传递类型的已声明值（为其生成一个右值引用）。

因此，当运算符 `? :` 能够找到公共类型时，`common_type<>` 将产生它。否则，你仍然可以为 `common_type<>` 提供一个重载（例如，`chrono` 库就是这么做的，以便能够组合持续时间；参见 *第 5.7.2 节，第 145 页*）。

## 5.4.2 类型特征详解

类型特征通常定义在 `<type_traits>` 中。

### （一元）类型谓词

如 *第 5.4.1 节，第 122 页* 所介绍，如果特定属性适用，类型谓词会产生 `std::true_type`，否则产生 `std::false_type`。这些类型是辅助类 `std::integral_constant` 的特化，因此：它们对应的值成员会产生 `true` 或 `false`：

```cpp
namespace std {

    template <typename T, T val>
    struct integral_constant {
        static constexpr T value = val;
        typedef T value_type;

        typedef integral_constant<T,val> type;
        constexpr operator value_type() {
            return value;
        }
    };

    typedef integral_constant<bool,true>  true_type;
    typedef integral_constant<bool,false> false_type;
}
```

