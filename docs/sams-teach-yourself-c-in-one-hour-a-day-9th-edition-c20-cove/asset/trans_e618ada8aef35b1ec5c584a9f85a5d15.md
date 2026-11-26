

```
sizeof long long: 8
sizeof unsigned int: 4
sizeof float: 4
sizeof double: 8
The output changes with compiler, hardware and OS
```

### 分析

清单 3.5 的输出揭示了各种类型的大小（以字节为单位），且特定于我的平台：编译器、操作系统和硬件。此输出特指在 64 位操作系统上以 32 位模式（由 32 位编译器编译）运行程序的结果。请注意，64 位编译器可能会产生不同的结果，我之所以选择 32 位编译器，是为了能够在 32 位和 64 位系统上运行该应用程序。输出表明，变量的大小在无符号类型和有符号类型之间不会改变；两者之间唯一的区别是最高有效位（MSB），它在有符号类型中承载符号信息。

> **提示**
>
> 如果需要使用固定宽度整数类型，请包含头文件 <cstdint>。它提供了大小明确且有保障的类型。分别是：8 位的 int8_t 或 uint8_t，16 位的 int16_t 和 uint16_t，32 位的 int32_t 和 uint32_t，以及 64 位有符号和无符号整数类型的 int64_t 和 uint64_t。

## 使用列表初始化避免缩小转换错误

当您使用较大类型（例如 int）的另一个变量来初始化较小整数类型（例如 short）的变量时，就会面临缩小转换错误的风险，因为编译器必须将存储在可能容纳更大数字的类型中的数据放入容量不同（即较窄）的类型中。以下是一个示例：

```
int largeNum = 500000;
short smallNum = largeNum; // compiles OK, yet narrowing error
```

缩小不仅限于整数类型之间的转换。如果您使用 double 初始化 float，使用 int（或 double）初始化 float，或使用 float 初始化 int，也可能会遇到缩小错误。某些编译器可能会发出警告，但此警告不会导致停止编译的错误。在这种情况下，您可能会遇到在运行时偶尔发生的 bug。

为防止因缩小而导致的错误，请使用列表初始化技术，并将初始化值/变量放在花括号 (...) 中。列表初始化的工作原理如下：

```
int largeNum = 500000;
short anotherNum{ largeNum }; // error! Amend types
int anotherNum{ largeNum }; // OK!
float someFloat{ largeNum }; // error! Type int being narrowed
```

```
float someFloat { 500000 }; // OK! 500000 can be accommodated
```

这可能并不立即显而易见，但此功能有潜力防止在运行时发生缩小转换时导致的 bug。这些 bug 在初始化过程中隐式发生，且难以排查。

## 使用 auto 进行自动类型推断

在某些情况下，根据赋给变量的初始化值，变量的类型是显而易见的。例如，如果变量使用值 true 进行初始化，则该变量的类型最好估计为 bool。编译器允许您在使用关键字 auto 时无需显式指定变量类型。在此示例中，我们将为变量 coinFlippedHeads 定义确切类型的任务留给了编译器：

```
auto coinFlippedHeads = true;
```

编译器会检查变量被初始化的值，然后为该变量决定最佳可能类型。在此特定情况下，很明显初始化值 true 最适合类型为 bool 的变量。因此，编译器推断 bool 为最适合变量 coinFlippedHeads 的类型，并在内部将 coinFlippedHeads 视为 bool，如清单 3.6 所示。

### 输入

### 清单 3.6 使用 auto 关键字并依赖编译器的类型推断能力

```
1: #include <iostream>
2: using namespace std;
3:
4: int main()
5: {
6:     auto coinFlippedHeads = true;
7:     auto largeNumber = 25000000000000;
8:
9:     cout << "coinFlippedHeads = " << coinFlippedHeads << ", ";
10:    cout << "sizeof(coinFlippedHeads) = " << sizeof(coinFlippedHeads);
11:    cout << endl << "largeNumber = " << largeNumber << ", ";
12:    cout << "sizeof(largeNumber) = " << sizeof(largeNumber) << endl;
13:
14:    return 0;
15: }
```

### 输出

```
coinFlippedHeads = 1, sizeof(coinFlippedHeads) = 1
largeNumber = 25000000000000, sizeof(largeNumber) = 8
```

### 分析

请注意第 6 行和第 7 行中 `auto` 关键字的用法，这两个变量已在此处声明。通过使用 `auto`，您将变量类型的决定权委托给编译器，编译器使用初始化值作为参考。第 10 行和第 12 行使用 `sizeof()` 来检查编译器是否创建了预期的类型，输出证实它确实如此。

> **注意**
>
> `auto` 要求您初始化变量，因为编译器使用此初始值来决定类型。
>
> 当您不初始化类型为 `auto` 的变量时，会得到编译错误。

即使 `auto` 乍看之下似乎是一个微不足道的功能，但在变量是复杂类型的情况下，它也能让编程变得容易得多。`auto` 在编写更简单且类型安全的代码中的作用将在第 15 课“标准模板库简介”及后续章节中再次探讨。

## 使用 `typedef` 替换变量类型

C++ 允许您使用您可能觉得方便的内容来替换变量类型。为此，您使用关键字 `typedef`。以下是一个示例，其中程序员希望将 `unsigned int` 称为描述性的 `STRICTLY_POSITIVE_INTEGER`：

```
typedef unsigned int STRICTLY_POSITIVE_INTEGER;
STRICTLY_POSITIVE_INTEGER numEggsInBasket = 45;
```

编译此代码时，第一行告诉编译器 `STRICTLY_POSITIVE_INTEGER` 只不过是一个 `unsigned int`。在后续阶段，当编译器遇到已定义的类型 `STRICTLY_POSITIVE_INTEGER` 时，它会将其替换为 `unsigned int` 并继续编译。

> **注意**
>
> 使用 `typedef` 或类型替换在处理具有繁琐语法的复杂类型（例如使用模板的类型）时特别方便。模板将在第 14 课“宏和模板简介”中讨论。

## 什么是常量？

假设您正在编写一个程序来计算圆的面积和周长。

### 公式如下

```
area = pi * radius * radius;
circumference = 2 * pi * radius
```

在这些公式中，pi 是值为 22 / 7 的常量。您不希望 pi 的值在程序的任何地方发生变化。您还希望避免向 pi 分配可能不正确的值的意外赋值。C++ 允许您将 pi 定义为在声明后无法更改的常量。换句话说，定义后，常量的值不能被更改。在 C++ 中对常量进行赋值会导致编译错误。

因此，常量类似于 C++ 中的变量，只是它们不能被更改。与变量一样，常量也占用内存空间，并有一个名称来标识保留空间的地址。但是，该空间的内容不能被覆盖。C++ 中的常量可以是

- 字面常量
- 使用 `const` 关键字声明的常量
- 使用 `constexpr` 关键字的常量表达式
- 使用 `enum` 关键字的枚举常量
- 定义的常量（不推荐使用，且已弃用）

### 字面常量

字面常量可以有多种类型：整数、字符串等。在清单 1.1 中的第一个 C++ 程序里，您使用以下语句显示了"你好世界"：

```
std::cout << "Hello World" << std::endl;
```

在此代码中，"你好世界" 是一个字符串字面常量。从那时起，您实际上一直在使用字面常量！当您像这样声明一个整数 `someNumber` 时：

```
int someNumber = 10;
```

整数变量 `someNumber` 被赋予初始值 10。这里的十进制 10 是代码的一部分，被编译到应用程序中，不可更改，也是一个字面常量。您可以使用八进制表示法的字面量来初始化整数，如下所示：

```
int someNumber = 012 // octal 12 evaluates to decimal 10
```

您也可以使用二进制字面量，如下所示：

```
int someNumber = 0b1010; // binary 1010 evaluates to decimal 10
```

### 提示

C++ 还允许您定义自己的字面量。例如，您可以将温度定义为 `32.0_F`（华氏度）或 `0.0_C`（摄氏度），将距离定义为

