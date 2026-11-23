

建议谨慎使用 SFINAE。仅在需要解决无法通过任何其他技术（如特殊化、概念等）解决的重载歧义时才使用它。例如，如果你只是希望在使用错误类型的模板时编译失败，请使用概念或使用本章后面解释的 `static_assert()`，而不是 SFINAE。当然，SFINAE 也有合理的用例，但请牢记以下几点。

**警告** 依赖 SFINAE 很棘手且复杂。如果你在重载集中使用 SFINAE 和 enable_if 选择性地禁用了错误的重载，你将会得到难以追踪的晦涩编译器错误。

## 使用 constexpr if 简化 enable_if 构造

如前面的示例所示，使用 enable_if 可能会变得相当复杂。constexpr if 功能有助于大幅简化 enable_if 的某些用例。

例如，假设你有以下两个类：

```cpp
class IsDoable
{
    public:
    virtual void doit() const { println("IsDoable::doit()"); }
};

class Derived : public IsDoable { };
```

你可以编写一个函数模板 callDoit()，如果可用则调用 doit() 成员函数；否则，打印错误消息。你可以通过检查给定类型是否派生自 IsDoable 来使用 enable_if 实现这一点：

```cpp
template <typename T>
enable_if_t<is_base_of_v<IsDoable, T>, void> callDoit(const T& t)
{
    t.doit();
}
```

```cpp
template <typename T>
enable_if_t<!is_base_of_v<IsDoable, T>, void> callDoit(const T& t)
{
    println("Cannot call doit()");
}
```

以下代码测试此实现：

```cpp
Derived d;
callDoit(d);
callDoit(123);
```

输出如下：

```
IsDoable::doit()
Cannot call doit()
```

你可以通过使用 constexpr if 大大简化此 enable_if 实现：

```cpp
template <typename T>
void callDoit(const T& t)
{
    if constexpr (is_base_of_v<IsDoable, T>) {
        t.doit();
    } else {
        println("Cannot call doit()!");
    }
}
```

你无法使用普通 if 语句来实现这一点。使用普通 if 语句时，两个分支都需要编译，如果你提供的类型 T 不是从 IsDoable 派生的，则会失败。在这种情况下，语句 t.doit() 将无法编译。但是，使用 constexpr if 语句时，如果提供的类型不是从 IsDoable 派生的，那么语句 t.doit() 甚至不会被编译。

除了使用 is_base_of 类型特征外，你还可以使用 requires 表达式；参见第 12 章。以下是使用 requires 表达式检查是否可以在对象 t 上调用 doit() 成员函数的 callDoit() 实现：

```cpp
template <typename T>
void callDoit(const T& t)
{
    if constexpr (requires { t.doit(); }) {
        t.doit();
    } else {
        println("Cannot call doit()!");
    }
}
```

## 逻辑运算符特征

有三个逻辑运算符特征：conjunction、disjunction 和 negation。变量模板后缀 _v 也可用。这些特征接受可变数量的模板类型参数，可用于对类型特征执行逻辑运算，如以下示例所示：

```cpp
print("{} ", conjunction_v<is_integral<int>, is_integral<short>>);
print("{} ", conjunction_v<is_integral<int>, is_integral<double>>);
print("{} ", disjunction_v<is_integral<int>, is_integral<double>,
                         is_integral<short>>);
print("{} ", negation_v<is_integral<int>>);
```

输出如下：

```
true false true false
```

## 静态断言

static_assert() 允许在编译时断言某些条件。断言是需要为真的内容。如果断言为假，编译器会发出错误。对 static_assert() 的调用接受两个参数：在编译时求值的表达式和（可选）字符串。当表达式求值为假时，编译器会发出包含给定字符串的错误。例如，检查你是否使用 64 位编译器进行编译：

```cpp
static_assert(sizeof(void*) == 8, "Requires 64-bit compilation.");
```

如果你使用 32 位编译器（指针为四字节）编译此代码，编译器会发出类似以下的错误：

```
test.cpp(3): error C2388: Requires 64-bit compilation.
```

字符串参数是可选的，如以下示例所示：

```cpp
static_assert(sizeof(void*) == 8);
```

在这种情况下，如果表达式求值为假，你会得到一个依赖于编译器的错误消息。例如，Microsoft Visual C++ 会给出以下错误：

```
test.cpp(3): error C2607: static assertion failed
```

static_assert() 可以与类型特征结合使用。以下是一个示例：

```cpp
template <typename T>
void foo(const T& t)
{
    static_assert(is_integral_v<T>, "T must be an integral type.");
}
```

## 元编程总结

如前面所述，模板元编程可以是一个强大的工具，但也可能变得相当复杂。模板元编程的一个此前未提及的问题是，一切都在编译时发生，因此你无法使用调试器来定位问题。如果你决定在代码中使用模板元编程，请确保编写良好的注释来准确说明正在发生什么以及为什么以某种方式做某事。如果你没有正确记录模板元编程代码，其他人可能很难理解你的代码，甚至未来你自己也可能难以理解自己的代码。

## 摘要

本章是对第 12 章中模板讨论的延续。这些章节向你展示了如何使用模板进行泛型编程，以及如何使用模板元编程进行编译时计算。理想情况下，你已经对这些功能的强大功能和能力有所了解，并了解如何将这些技术应用到自己的代码中。如果你第一次阅读时没有理解所有语法，或者没有跟上所有示例，请不要担心。当你第一次接触这些技术时，它们可能难以掌握，而且每当你想要编写更复杂的模板时，语法都很棘手。当你实际坐下来编写类或函数模板时，可以参考本章和第 12 章，以获取正确语法的参考。

## 练习

通过解决以下练习，你可以练习本章讨论的内容。所有练习的解答均可随书代码下载获得，网址为 www.wiley.com/go/proc++6e。但是，如果你在某个练习上卡住了，请先重新阅读本章的相关部分，尝试自己找到答案，再查看网站上的解答。

- **练习 26-1：** 在练习 12-2 中，你为 const char* 键和值编写了 KeyValuePair 类模板的全特化。用一个偏特化替换该全特化，其中值的类型为 const char*，但键可以是任何类型。

- **练习 26-2：** 使用模板递归在编译时计算斐波那契数列的第 n 个数。斐波那契数列以 0 和 1 开始，任何后续值都是前两个值之和，即：0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89，等等。你能否也提供一个变量模板，使你的递归斐波那契模板更易于使用？

- **练习 26-3：** 采用练习 26-2 的解答并对其进行修改，使计算仍在编译时进行，但不使用任何模板或函数递归。

- **练习 26-4：** 编写一个名为 push_back_values() 的可变参数函数模板，接受一个 vector 的引用和可变数量的值。该函数应使用折叠表达式将所有值推入给定的 vector。然后，编写一个 insert_values() 函数模板，执行相同的操作，但使用 vector::insert(std::initializer_list<value_type>)。与 push_back_values() 实现有什么区别？

- **练习 26-5：** 编写一个名为 multiply() 的非缩写函数模板，接受两个模板类型参数 T1 和 T2。使用类型特征验证两种类型都是算术类型。如果是，执行乘法并返回结果。如果不是，抛出一个包含两种类型名称的异常。

- **练习 26-6：** 高级。将练习 26-5 的解答转换为使用缩写函数模板。

