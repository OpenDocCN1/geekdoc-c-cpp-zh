

```cpp
using r2 = ratio<1, 30>;
using result = ratio_add<r1, r2>::type;
```

标准还定义了一些比率比较类模板：ratio_equal、ratio_not_equal、ratio_less、ratio_less_equal、ratio_greater 和 ratio_greater_equal。就像算术比率类模板一样，比率比较类模板也全部在编译时求值，同样不是针对对象，而是针对比率类型。这些比较模板定义了一个新类型，即 std::bool_constant，表示结果。bool_constant 是 std::integral_constant，一个存储类型和编译时常量值的结构体模板。例如，integral_constant<int, 15> 存储值为 15 的整数。bool_constant 是类型为 bool 的 integral_constant。例如，bool_constant<true> 是 integral_constant<bool, true>，它存储布尔值 true。比率比较模板的结果要么是 bool_constant<true>，要么是 bool_constant<false>。与 bool_constant 或 integral_constant 关联的值可以通过 value 数据成员访问。以下示例演示了 ratio_less 的用法：

```cpp
using r1 = ratio<1, 60>;
using r2 = ratio<1, 30>;
using res = ratio_less<r2, r1>;
println("{}", res::value); // false
```

以下代码片段结合了刚才介绍的所有内容。因为比率不是对象而是类型，你不能执行类似 println("{}", r1) 的操作；你需要获取分子和分母，并分别打印它们。

```cpp
// Define a compile-time rational number.
using r1 = ratio<1, 60>;

// Get numerator and denominator.
intmax_t num { r1::num };
intmax_t den { r1::den };

println("{} r1 = {}/{}", num, den);

// Add two rational numbers.
using r2 = ratio<1, 30>;
println("r2 = {}/{}", r2::num, r2::den);
println("result = ratio_add<r1, r2>::type;");
println("sum = {}/{}", result::num, result::den);

// Compare two rational numbers.
using res = ratio_less<r2, r1>;
println("{} r2 < r1: {}", res::value);
```

- 1. r1 = 1/60
- 2. r2 = 1/30
- 3. sum = 1/20
- 4. r2 < r1: false

该库提供了一些 SI（Système International）类型别名供你使用。它们如下：

```cpp
using yocto = ratio<1, 1'000'000'000'000'000'000'000'000'000>; // *
using zepto = ratio<1, 1'000'000'000'000'000'000'000'000>; // *
using atto = ratio<1, 1'000'000'000'000'000'000'000>; // *
using femto = ratio<1, 1'000'000'000'000'000'000>;
using pico = ratio<1, 1'000'000'000'000>;
using nano = ratio<1, 1'000'000'000>;
using micro = ratio<1, 1'000'000>;
using milli = ratio<1, 1'000>;
using centi = ratio<1, 100>;
using deci = ratio<1, 10>;
using deca = ratio<10, 1>;
using hecto = ratio<100, 1>;
using kilo = ratio<1'000, 1>;
using mega = ratio<1'000'000, 1>;
using giga = ratio<1'000'000'000, 1>;
using tera = ratio<1'000'000'000'000, 1>;
using peta = ratio<1'000'000'000'000'000, 1>;
using exa = ratio<1'000'000'000'000'000'000, 1>;
using zetta = ratio<1'000'000'000'000'000'000'000, 1>; // *
using yotta = ratio<1'000'000'000'000'000'000'000'000, 1>; // *
```

末尾带有星号的 SI 单位仅在编译器能够将这些类型别名的常量分子和分母值表示为 intmax_t 时才定义。有关如何使用这些预定义 SI 单位的示例，将在下一节讨论持续时间时给出。

## 持续时间

持续时间是两个时间点之间的间隔。它由 duration 类模板表示，该模板存储 tick 数量和 tick 周期。tick 周期是两个 tick 之间的秒数，表示为编译时比率常量，这意味着它可能是一秒的分数。比率在上一节中讨论过。duration 模板接受两个模板类型参数，定义如下：

```cpp
template <class Rep, class Period = ratio<1>> class duration {...}
```

第一个模板参数 Rep 是存储 tick 数量的变量类型，应为算术类型，例如 long、double 等。第二个模板参数 Period 是表示 tick 周期的有理常量。如果你不指定 tick 周期，则使用默认值 ratio<1>，它表示一秒的 tick 周期。

提供了三个构造函数：默认构造函数；接受单个值（tick 数量）的构造函数；以及接受另一个持续时间的构造函数。后一个构造函数可用于将一个持续时间转换为另一个持续时间，例如，从分钟转换为秒。本节稍后将给出示例。

持续时间支持算术运算，如 -、*、/、%、+、++、-、--、+=、-=、*=、/= 和 %=，并支持比较运算符 == 和 <->。该类还包含下表所示的成员函数：

| 成员函数 | 描述 |
| :--- | :--- |
| Rep count() const | 以 tick 数量形式返回持续时间值。返回类型是为 duration 模板指定的第一个模板类型参数的类型。 |
| `static duration zero()` | 返回持续时间值等效于零的持续时间。 |
| `static duration min()` | 返回持续时间值为最小/最大可能值的持续时间，该值由为 duration 模板指定的第一个模板类型参数的类型所能表示。 |
| `static duration max()` | |

该库支持对持续时间执行 floor()、ceil()、round() 和 abs() 操作，其行为与对数值数据的行为相同。

现在让我们看看如何定义持续时间。每个 tick 为一秒的持续时间可以定义如下：

```cpp
duration<long> d1;
```

因为 ratio<1> 是默认 tick 周期，这与写以下内容相同：

```cpp
duration<long, ratio<1>> d1;
```

下一条语句定义以分钟为单位的持续时间（tick 周期 = 60 秒）：

```cpp
duration<long, ratio<60>> d2;
```

以下是每个 tick 周期为六十分之一秒的持续时间：

```cpp
duration<double, ratio<1, 60>> d3;
```

如前一章所见，ratio<> 定义了一些 SI 有理常量。这些预定义常量在定义 tick 周期时非常有用。例如，下一条语句定义每个 tick 周期为一毫秒的持续时间：

```cpp
duration<long long, milli> d4;
```

### 示例和转换持续时间

让我们看看持续时间的实际应用。以下示例演示了持续时间的几个方面。它向你展示如何定义持续时间、如何对其执行算术运算、如何将其打印到屏幕上，以及如何将一个持续时间转换为具有不同 tick 周期的另一个持续时间：

```cpp
// Specify a duration where each tick is 60 seconds.
duration<long, ratio<60>> d1 { 123 };
println("{} ({})", d1, d1.count());

// Specify a duration represented by a double with each tick
// equal to 1 second and assign the largest possible duration to it.
auto d2 { duration<double>::max() };
println("{}", d2);

// Define durations:
// For the first duration, each tick is 1 minute.
// For the second duration, each tick is 1 second.
duration<long, ratio<60>> d3 { 10 }; // = 10 minutes
duration<long, ratio<1>> d4 { 14 }; // = 14 seconds

// Compare both durations.
if (d3 > d4) { println("d3 > d4"); }
else { println("d3 <= d4"); }
```

```cpp
// Increment d4 with 1 resulting in 15 seconds.
++d4;

// Multiply d4 by 2 resulting in 30 seconds.
d4 *= 2;

// Add both durations and store as minutes.
duration<double, ratio<60>> d5 { d3 + d4 };

// Add both durations and store as seconds.
duration<long, ratio<1>> d6 { d3 + d4 };
println("{} + {} = {} or {}", d3, d4, d5, d6);

// Create a duration of 30 seconds.
duration<long> d7 { 30 };

// Convert the seconds of d7 to minutes.
duration<double, ratio<60>> d8 { d7 };
println("{} = {}", d7, d8);
println("{} seconds = {} minutes", d7.count(), d8.count());
```

输出如下：

123min (123)
1.79769e+308s
d4 = 4
10m = 30s = 10.5min or 630s
30s = 0.5min
30 seconds = 0.5 minutes

> **注意** 第二行输出表示类型为 double 的最大可能持续时间。确切值可能因编译器而异。

请特别注意以下两行代码：

```cpp
duration<double, ratio<60>> d5 { d3 + d4 };
duration<long, ratio<1>> d6 { d3 + d4 };
```

它们都计算 d3+d4，其中 d3 以分钟给出，d4 以秒给出，但第一条语句将其存储为表示分钟的浮点值，而第二条语句将结果存储为表示秒的整数值。从分钟到秒或反之的转换会自动发生。

示例中的以下两行代码演示了如何在不同时间单位之间进行显式转换：

```cpp
duration<long> d7 { 30 }; // seconds
duration<double, ratio<60>> d8 { d7 }; // minutes
```

第一条语句定义表示 30 秒的持续时间。第二条语句将这 30 秒转换为分钟，结果为 0.5 分钟。向这个方向转换可能会导致非整数值，因此要求你使用由浮点类型表示的持续时间；否则，你会得到一些晦涩的编译错误。例如，以下语句无法编译，因为 d8 使用 long 而不是浮点类型：

```cpp
duration<long> d7 { 30 }; // seconds
duration<long, ratio<60>> d8 { d7 }; // minutes // Error!
```

