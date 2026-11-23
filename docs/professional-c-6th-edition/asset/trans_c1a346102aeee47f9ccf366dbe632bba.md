
这段代码首先定义了两个混入类：Mixin1 和 Mixin2。为了示例起见，它们被保持得非常简单。它们的构造函数接受一个整数并将其存储，并且它们有一个函数用于打印关于类特定实例的信息。MyClass 可变模板使用参数包 typename... Mixins 来接受可变数量的混入类。然后该类从所有这些混入类继承，构造函数接受相同数量的参数以初始化每个继承的混入类。请记住，... 展开运算符基本上获取运算符左侧的内容，并对参数包中的每个模板参数重复一次，用逗号分隔。该类可以如下使用：

```
MyClass<Mixin1, Mixin2> a { Mixin1 { 11 }, Mixin2 { 22 } };
a.mixin1Func();
a.mixin2Func();

MyClass<Mixin1> b { Mixin1 { 33 } };
b.mixin1Func();
//b.mixin2Func(); // Error: does not compile.

MyClass<> c;
//c.mixin1Func(); // Error: does not compile.
//c.mixin2Func(); // Error: does not compile.
```

当你尝试在 b 上调用 mixin2Func() 时，会得到编译错误，因为 b 没有从 Mixin2 类继承。该程序的输出如下：

```
Mixin1: 11
Mixin2: 22
Mixin1: 33
```

## 折叠表达式

C++ 支持折叠表达式。这使得在可变模板中处理参数包变得容易得多。折叠表达式可用于对参数包中的每个值应用某个操作，将参数包中的所有值归约为单个值，等等。

下表列出了支持的四种折叠类型。在此表中，Θ 可以是以下任意运算符：+ - * / % ^ & | << >> += -= *= /= %= ^= &= |= <=> >>= == != < > <= >= == || | .* ->*。

| 名称 | 表达式 | 展开为 |
|---|---|---|
| 一元右折 | (pack Θ ...) | pack₀ Θ (... Θ (packₙ₋₁ Θ packₙ)) |
| 一元左折 | (... Θ pack) | ((pack₀ Θ pack₁) ... Θ) Θ packₙ |
| 二元右折 | (pack Θ ... Θ init) | pack₀ Θ (... Θ (packₙ₋₁ Θ (packₙ Θ init))) |
| 二元左折 | (init Θ ... Θ pack) | (((init Θ pack₀) Θ pack₁) Θ ... ) Θ packₙ |

让我们看一些示例。之前，processValue() 函数模板被递归定义如下：

```
void processValues() { /* Nothing to do in this base case.*/ }
```

```
template <typename T1, typename... Tn>
void processValues(T1&& arg1, Tn&... args)
{
  handleValue(forward<T1>(arg1));
  processValues(forward<Tn>(args)...);
}
```

由于它是递归定义的，因此需要一个基础用例来停止递归。使用折叠表达式，这可以使用单个函数模板实现，对逗号运算符进行一元右折：

```
template <typename... Tn>
void processValues(Tn&... args) { (handleValue(forward<Tn>(args)), ...); };
```

基本上，函数体中的三个点会对 $\Theta$ 使用逗号运算符触发折叠。该行将展开为对参数包中每个参数调用 `handleValue()`，每次 `handleValue()` 调用之间用逗号分隔。例如，假设 `args` 是包含三个参数 `a1`、`a2` 和 `a3` 的参数包，类型分别为 `A1`、`A2` 和 `A3`。那么一元右折的展开如下：

```
(handleValue(forward<A1>(a1)),
(handleValue(forward<A2>(a2)), handleValue(forward<A3>(a3))));
```

这里是另一个示例。`printValues()` 函数模板将其所有参数写入控制台，用换行符分隔。

```
template <typename... Values>
void printValues(const Values&... values) { (printLn("{}", values), ...); }
```

假设 `values` 是包含三个参数 `v1`、`v2` 和 `v3` 的参数包。那么一元右折的展开如下：

```
(printLn("{}", v1), (printLn("{}", v2), printLn("{}", v3)));
```

你可以使用任意数量的参数调用 `printValues()`，例如：

```
printValues(1, "test", 2.34);
```

到目前为止的示例中，折叠是使用逗号运算符完成的，但它可以用于几乎任何类型的运算符。例如，以下代码定义了一个可变函数模板，使用二元左折来计算传递给它的所有值的总和。二元左折始终需要一个 `Init` 值（请参见前面的概览表）。因此，`sumValues()` 有两个模板类型参数：一个用于指定 `Init` 的类型，另一个是可以接受 0 个或多个参数的参数包。

```
template <typename T, typename... Values>
auto sumValues(const T& init, const Values&... values)
{
  return (init + ... + values);
}
```

假设 `values` 是包含三个参数 `v1`、`v2` 和 `v3` 的参数包。在这种情况下，二元左折的展开如下：

```
return (((init + v1) + v2) + v3);
```

可以按如下方式测试 `sumValues()` 函数模板：

```
printLn("{}", sumValues(1, 2, 3.3));
printLn("{}", sumValues(1));
```

`sumValues()` 函数模板也可以定义为一元左折，如下所示。

```
template <typename... Values>
auto sumValues(const Values&... values) { return (... + values); }
```

第 12 章讨论的概念也可以是可变的。例如，可以对 `sumValues()` 函数模板进行约束，使其只能使用同一类型的一组参数来调用：

```
template <typename T, typename... Us>
concept SameTypes = (std::same_as<T, Us> && ...);
```

```
template <typename T, typename... Values>
requires SameTypes<T, Values...>
auto sumValues(const T& tInit, const Values&... values)
{ return (init + ... + values); }
```

按如下方式调用此受约束版本可以正常工作：

```
printLn("{}", sumValues(1.1, 2.2, 3.3)); // OK: 3 doubles, output is 6.6
printLn("{}", sumValues(1)); // OK: 1 integer, output is 1
printLn("{}", sumValues("a", "b"s)); // OK: 2 strings, output is ab
```

但是，以下调用会失败，因为参数列表包含一个整数和两个双精度浮点数：

```
printLn("{}", sumValues(1, 2.2, 3.3)); // Error
```

一元折叠允许零长度的参数包，但仅限于与逻辑与 (&&)、逻辑或 (||) 和逗号 (,) 运算符结合使用。对于空参数包，对其应用 && 结果为 true，应用 || 结果为 false，应用 , 结果为 void()，即空操作。例如：

```
template <typename... Values>
bool allEven(const Values&... values) { return ((values % 2 == 0) && ...); }

template <typename... Values>
bool anyEven(const Values&... values) { return ((values % 2 == 0) || ...); }

int main()
{
    printLn("{}, {}, {}", allEven(2, 4, 6), allEven(2, 3), allEven()); // true false true
    printLn("{}, {}, {}", anyEven(1, 2, 3), anyEven(1, 3), anyEven()); // true false false
}
```

## 元编程

本节涉及模板元编程。这是一个复杂且广泛的主题，有关此方面的书籍详细解释了所有细节。本书没有空间深入探讨所有这些细节。相反，本节借助几个示例解释了最重要的概念。

模板元编程的目标是在编译时而不是运行时执行某些计算。它基本上是一种构建在另一种编程语言之上的编程语言。下一节以一个简单示例开始讨论，该示例在编译时计算一个数的阶乘，并将结果作为简单常量在运行时可用。

### 编译时阶乘

模板元编程允许你在编译时而不是运行时执行计算。以下代码是一个示例，用于在编译时计算一个数的阶乘。该代码使用本章前面解释的模板递归，这需要一个递归模板和一个基础模板来停止递归。根据数学定义，0 的阶乘是 1，因此将其用作基础用例。

```
template <int f>
class Factorial
{
    public:
        static constexpr unsigned long long value { f * Factorial<f - 1>::value };
};

template <>
class Factorial<0>
{
    public:
        static constexpr unsigned long long value { 1 };
};

int main()
{
    printf("%llu", Factorial<6>::value);
}
```

这计算了 6 的阶乘，数学上写作 6!，即 1x2x3x4x5x6 或 720。

> **注意** 请务必记住，阶乘计算发生在编译时。在运行时，你只需通过 value 数据成员访问在编译时计算的值，它只是一个静态常量值。

对于在编译时计算数的阶乘的这个特定示例，你不需要使用模板元编程。你可以按如下方式将其实现为 constexpr 即时函数，无需任何模板，尽管模板实现仍然是实现递归模板的一个好示例。

```
constexpr unsigned long long factorial(int f)
{
    if (f == 0) { return 1; }
    else { return f * factorial(f - 1); }
}
```

你可以像调用任何其他函数一样调用 factorial()，区别在于 constexpr 函数保证在编译时执行。例如：

```
printf("%llu", factorial(6));
```
