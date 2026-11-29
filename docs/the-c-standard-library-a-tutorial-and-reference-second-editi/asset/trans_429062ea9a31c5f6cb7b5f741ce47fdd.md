

- 在泛型代码中可用：在泛型代码中，通常无法知道对模板参数的操作可能抛出什么类型的异常，因此无法编写精确的异常规范。

在实践中，只有两种异常抛出保证形式有用：操作可能抛出异常（任何异常）或操作永远不会抛出任何异常。前者通过完全省略异常规范来表达，而后者可以表示为 throw()，但由于性能考虑，很少这样做。

尤其是因为 noexcept 不需要栈展开，程序员现在可以在没有额外开销的情况下表达不抛异常保证。因此，自 C++11 起，异常规范的使用已被弃用。

你甚至可以指定一个条件，在该条件下函数不抛出异常。例如，对于任何类型 Type，全局 swap() 通常定义如下：

```cpp
void swap(Type x, Type y) noexcept(x.swap(y)){
    x.swap(y);
}
```

这里，在 noexcept(...) 内部，你可以指定一个布尔条件，在该条件下不抛出异常。不带条件地指定 noexcept 是指定 noexcept(true) 的简写形式。

在这种情况下，条件是 noexcept(x.swap(y))。这里使用了 noexcept 运算符，如果括号内指定的求值表达式不会抛出异常，则该运算符产生 true。因此，全局 swap() 指定，如果为第一个参数调用的成员函数 swap() 不抛出异常，则它也不抛出异常。

作为另一个示例，值对的移动赋值运算符声明如下：

```cpp
pair& operator=(pair&& p)
    noexcept(is_nothrow_move_assignable<T1>::value &&
             is_nothrow_move_assignable<T2>::value);
```

这里使用了 is_nothrow_move_assignable 类型特征，它检查对于传递的类型，是否可能进行不抛出异常的移动赋值（参见第 5.4.2 节，第 127 页）。

根据 N3279-LibNoexcept，noexcept 按以下保守方法引入库中（斜体中的词语和短语是逐字引用的）：

- 每个库函数……如果……不能抛出异常且未指定任何未定义行为——例如，由违反前置条件引起——应标记为无条件 noexcept。
- 如果库 swap 函数、移动构造函数或移动赋值运算符……可以通过应用 noexcept 运算符证明不会抛出异常，则应标记为条件 noexcept。其他任何函数都不应使用条件 noexcept 规范。
- 任何库析构函数都不应抛出异常。它必须使用隐式提供的（不抛出异常的）异常规范。
- 为与 C 代码兼容而设计的库函数……可以标记为无条件 noexcept。

请注意，noexcept 故意未应用于任何具有前置条件的 C++ 函数，如果违反该前置条件，可能导致未定义行为。这允许库实现提供“安全模式”，在发生误用时抛出“前置条件违反”异常。

在整本书中，我通常会跳过 noexcept 规范以提高可读性并节省空间。

## 3.1.8 关键字 constexpr

自 C++11 起，constexpr 可用于启用表达式在编译时求值。例如：

```cpp
constexpr int square(int x)
{
  return x * x;
}
```

```cpp
float a[square(9)]; // OK since C++11: a has 81 elements
```

此关键字修复了 C++98 在使用数值限制时存在的问题（参见第 5.3 节，第 115 页）。

在 C++11 之前，诸如

```cpp
std::numeric_limits<short>::max()
```

无法用作整型常量，尽管它在功能上等同于宏 INT_MAX。现在，有了 C++11，此类表达式被声明为 constexpr，因此例如，你可以用它来声明数组或在编译时计算（元编程）中使用：

```cpp
std::array<float, std::numeric_limits<short>::max()> a;
```

在整本书中，我通常会跳过 constexpr 规范以提高可读性并节省空间。

## 3.1.9 新的模板特性

### 可变参数模板

自 C++11 起，模板可以拥有接受可变数量模板参数的参数。这种能力称为可变参数模板。例如，你可以使用以下方式为不同类型的可变数量参数调用 print()：

```cpp
void print()
{
}
```

```cpp
template <typename T, typename... Types>
void print(const T& firstArg, const Types&... args)
{
  std::cout << firstArg << std::endl; // print first argument
  print(args...); // call print() for remaining arguments
}
```

如果传递了一个或多个参数，则使用函数模板，它通过单独指定第一个参数来打印第一个参数，然后递归调用 print() 处理其余参数。为了结束递归，提供了 print() 的非模板重载。

例如，输入如下
`print (7.5, "hello", std::bitset<16>(377), 42);`
将输出以下内容（有关 bitset 的详细信息，参见第 12.5.1 节，第 652 页）：

```
7.5
hello
0000000101111001
42
```

请注意，目前正在讨论以下示例是否也有效。原因是，从形式上讲，对于单个参数，可变参数形式与非可变参数形式对于单个参数存在歧义；但是，编译器通常接受此代码：

```cpp
template <typename T>
void print (const T& arg)
{
    std::cout << arg << std::endl;
}
template <typename T, typename... Types>
void print (const T& firstArg, const Types&... args)
{
    std::cout << firstArg << std::endl; // print first argument
    print(args...); // call print() for remaining arguments
}
```

在可变参数模板内部，`sizeof... (args)` 返回参数的数量。
类 `std::tuple<>` 大量使用此特性（参见第 5.1.2 节，第 68 页）。

### 别名模板（`template typedef`）

自 C++11 起，`template`（部分）类型定义也受支持。但是，由于某种原因，所有使用 `typedef` 关键字的方法都失败了，因此在此引入了关键字 `using`，并为此使用术语“别名模板”。例如，在

```cpp
template <typename T>
using Vec = std::vector<T, MyAlloc<T>>; // standard vector using own allocator
```

术语

```cpp
Vec<int> coll;
```

等效于

```cpp
std::vector<int, MyAlloc<int>> coll;
```

另一个示例，请参见第 5.2.5 节，第 108 页。

### 其他新的模板特性

自 C++11 起，函数模板（参见第 3.2 节，第 34 页）可以具有默认模板参数。此外，局部类型现在可以用作模板参数，具有内部链接的函数现在可以用作函数指针或函数引用的非类型模板参数。

## 3.1.10 Lambdas

C++11 引入了 lambda 表达式，允许定义内联功能，可用作参数或局部对象。

Lambda 表达式改变了 C++ 标准库的使用方式。例如，第 6.9 节（第 229 页）和第 10.3 节（第 499 页）讨论了如何将 lambda 表达式与 STL 算法和容器一起使用。第 18.1.2 节（第 958 页）演示了如何使用 lambda 表达式定义可并发运行的代码。

### Lambda 表达式的语法

Lambda 表达式是一种功能定义，可以在语句和表达式内部定义。因此，你可以将 lambda 表达式用作内联函数。

最小的 lambda 函数没有参数，仅执行某些操作。例如：

```cpp
[] {
    std::cout << "hello lambda" << std::endl;
}
```

你可以直接调用它：

```cpp
[] {
    std::cout << "hello lambda" << std::endl;
} (); //prints "hello lambda"
```

或将其传递给对象以供调用：

```cpp
auto l = [] {
    std::cout << "hello lambda" << std::endl;
};
...
l(); //prints "hello lambda"
```

如你所见，lambda 表达式总是由所谓的 *lambda 引入符* 引导：括号，你可以在其中指定所谓的 *捕获*，以便在 lambda 内部访问非静态外部对象。当不需要访问外部数据时，括号为空，如本例所示。可以使用 `std::cout` 等静态对象。

在 lambda 引入符和 lambda 函数体之间，你可以指定参数、mutable、异常规范、属性说明符和返回类型。它们都是可选的，但如果其中任何一个出现，则参数的括号是强制性的。因此，lambda 表达式的语法要么是

```cpp
[...] (...)
```

或

```cpp
[...] (...) mutable_opt throwSpec_opt ->retType_opt (...)
```

Lambda 表达式可以在括号中指定参数，就像任何其他函数一样：

```cpp
auto l = [] (const std::string& s) {
    std::cout << s << std::endl;
};
l("hello lambda"); // prints "hello lambda"
```

