

return doubleToString(m_value);
} // Omitted for brevity
};
```

注意 如果你在调试器中对内联函数调用进行单步调试，一些高级 C++ 调试器会跳转到内联函数的实际源代码，让你产生函数调用的错觉，而实际上代码是内联的。

许多 C++ 程序员发现内联函数语法并使用它，却不了解其后果。将函数标记为 inline 仅向编译器提供一个提示。编译器只会内联最简单的函数。如果你定义了一个编译器不想内联的内联函数，它会静默忽略该提示。现代编译器在决定是否内联函数之前，会考虑代码膨胀等指标，并且不会对任何不划算的内容进行内联。

## 默认参数

与 C++ 中函数重载类似的一个特性是默认参数。你可以在原型中为函数参数指定默认值。如果用户为这些参数提供了实参，则默认值被忽略。如果用户省略了这些参数，则使用默认值。不过有一个限制：你只能为从最右侧参数开始的连续参数列表提供默认值。否则，编译器将无法将缺失的实参与默认参数匹配。默认参数可用于函数、成员函数和构造函数。例如，你可以如下为 Spreadsheet 构造函数中的宽度和高度分配默认值：

```
export class Spreadsheet
{
 public:
 explicit Spreadsheet(std::size_t width = 100, std::size_t height = 100);
 // Omitted for brevity
};
```

Spreadsheet 构造函数的实现保持不变。请注意，默认参数仅在函数声明中指定，而不在定义中指定。

现在你可以用零个、一个或两个实参调用 Spreadsheet 构造函数，尽管只有一个非拷贝构造函数：

```
Spreadsheet s1;
Spreadsheet s2 { 5 };
Spreadsheet s3 { 5, 6 };
```

为所有参数提供默认值的构造函数可以充当默认构造函数。也就是说，你可以在不指定任何实参的情况下构造该类的对象。如果你尝试同时声明一个默认构造函数和一个为所有参数提供默认值的多参数构造函数，编译器会报错，因为如果不指定任何实参，它将不知道调用哪个构造函数。

注意 使用默认参数能做的任何事情，都可以通过函数重载来实现。你可以编写三个不同的构造函数，每个构造函数接受不同数量的实参。不过，默认参数允许你只编写一个构造函数，该构造函数可以接受三种不同数量的实参。你应该使用自己最熟悉的机制。

## constexpr 和 consteval

在现代 C++ 中，可以轻松地在编译时而不是运行时执行计算。这将提高代码的运行时性能。用于实现此目的的两个重要关键字是 constexpr 和 consteval。

### constexpr 关键字

C++ 一直有常量表达式的概念，即在编译时求值的表达式。在某些情况下，常量表达式是必需的。例如，在定义数组时，数组的大小需要是常量表达式。由于这一限制，以下代码在 C++ 中无效：

```
const int getArraySize() { return 32; }

int main()
{
   int myArray[getArraySize()]; // ERROR: Invalid in C++
   printf("Size of array = {}" , size(myArray));
}
```

使用 constexpr 关键字，getArraySize() 可以重新定义以允许从常量表达式中调用它：

```
constexpr int getArraySize() { return 32; }

int main()
{
   int myArray[getArraySize()]; // OK
   printf("Size of array = {}" , size(myArray));
}
```

你甚至可以这样做：

```
int myArray[getArraySize() + 1]; // OK
```

常量表达式只能使用 constexpr 实体以及整型、布尔型、字符型和枚举常量。

将函数声明为 `constexpr` 会对函数的功能施加限制，因为编译器必须能够在编译时对该函数求值。例如，`constexpr` 函数不允许有任何副作用，也不允许让任何异常逃离函数。在函数内部的 `try` 块中抛出异常并捕获它们是允许的。`constexpr` 函数允许无条件地调用其他 `constexpr` 函数。它也允许调用非 `constexpr` 函数，但前提是这些调用仅在运行时求值期间触发，而不在常量求值期间触发。例如：

```
void log(string_view message) { print("*", message); }

constexpr int computeSomething(bool someFlag)
{
    if (someFlag) {
        log("someFlag is true");
        return 42;
    }
    else { return 84; }
}
```

`computeSomething()` 函数是 `constexpr` 的，并包含对 `log()` 的调用，而 `log()` 不是 `constexpr` 的，但该调用仅在 `someFlag` 为 `true` 时执行。只要 `computeSomething()` 以 `someFlag` 设置为 `false` 的方式调用，它就可以在常量表达式中调用，例如：

```
constexpr auto value1 { computeSomething(false) };
```

以 `someFlag` 设置为 `true` 调用该函数不能在常量表达式中完成。以下代码无法编译：

```
constexpr auto value2 { computeSomething(true) };
```

以下代码可以正常工作，因为求值现在发生在运行时而不是编译时：

```
const auto value3 { computeSomething(true) };
```

C++23 稍微放宽了对 `constexpr` 函数的限制：`goto` 语句、标签（`case` 标签除外）以及 `static` 和 `static constexpr` 变量现在在 `constexpr` 函数中是允许的，但之前不允许。

### consteval 关键字

`constexpr` 关键字指定函数*可能*在编译时执行，但它_不保证_编译时执行。请看以下 `constexpr` 函数：

```
constexpr double inchToMm(double inch) { return inch * 25.4; }
```

如果按以下方式调用，函数会按预期在编译时求值：

```
constexpr double const_inch { 6.0 };
constexpr double mm1 { inchToMm(const_inch) }; // at compile time
```

然而，如果按以下方式调用，函数不会在编译时求值，而是在运行时求值！

```
double dynamic_inch { 8.0 };
double mm2 { inchToMm(dynamic_inch) }; // at run time
```

如果你确实想要保证函数始终在编译时求值，则需要使用 `consteval` 关键字将函数转换为 _立即函数_。可以将 `inchToMm()` 函数更改为以下内容：

```
consteval double inchToMm(double inch) { return inch * 25.4; }
```

现在，之前在 `mm1` 定义中对 `inchToMm()` 的调用仍然可以正常编译并导致编译时求值。然而，在 `mm2` 定义中的调用现在会导致编译错误，因为它无法在编译时求值。

立即函数只能在常量求值期间调用。例如，假设你有以下立即函数：

```
consteval int f(int i) { return i; }
```

这个立即函数可以从 `constexpr` 函数中调用，但仅当 `constexpr` 函数在常量求值期间执行时才可以。例如，以下函数使用 `if constexpr` 语句来检查是否正在进行常量求值，如果是，则可以调用 `f()`。在 else 分支中，不能调用 `f()`。

```
constexpr int g(int i)
{
    if constexpr { return f(i); }
    else { return 42; }
}
```

### constexpr 和 consteval 类

通过定义 `constexpr` 或 `consteval` 构造函数，你可以创建用户定义类型的常量表达式变量。就像 `constexpr` 函数一样，`constexpr` 类可能也可能不会在编译时求值，而 consteval 类保证在编译时求值。

以下 `Matrix` 类定义了一个 `constexpr` 构造函数。它还定义了一个执行某些计算的 `constexpr getSize()` 成员函数。

```
class Matrix
{
public:
    Matrix() = default; // Implicitly constexpr

    constexpr explicit Matrix(unsigned rows, unsigned columns)
        : m_rows { rows }, m_columns { columns } { }

    constexpr unsigned getSize() const { return m_rows * m_columns; }

private:
    unsigned m_rows { 0 }, m_columns { 0 };
};
```

使用此类声明 `constexpr` 对象非常简单：

```
constexpr Matrix matrix { 8, 2 };
constexpr Matrix matrixXDefault;
```

