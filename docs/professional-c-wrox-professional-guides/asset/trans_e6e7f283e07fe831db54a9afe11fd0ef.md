

| \n | 换行 |
| --- | --- |
| \r | 回车 |
| \t | 制表符 |
| \\ | 反斜杠字符 |
| \' | 引号 |

流也可用于接受来自用户的输入。最简单的方法是将 >> 运算符与输入流配合使用。std::cin 输入流接受来自用户的键盘输入。用户输入可能很棘手，因为你永远不知道用户会输入什么类型的数据。有关如何使用输入流的完整说明，请参见第 15 章。

## 命名空间

命名空间解决了不同代码片段之间命名冲突的问题。例如，你可能正在编写一个名为 foo() 的函数的代码。有一天，你决定开始使用一个第三方库，该库也有一个 foo() 函数。编译器无法知道你在代码中指的是哪个版本的 foo()。你不能更改库的函数名，而更改自己的函数名则非常麻烦。

在这样的场景中，命名空间可以解救你，因为你可以定义名称所在的上下文。要将代码放入命名空间，请将其括在命名空间块中：

```
namespace mycode {
    void foo();
}
```

来自 namespaces\namespaces.h 的代码片段

方法或函数的实现也可以在命名空间中处理：

```
#include <iostream>
#include "namespaces.h"
namespace mycode {
    void foo() {
        std::cout << " foo() called in the mycode namespace" << std::endl;
    }
}
```

来自 namespaces\namespaces.cpp 的代码片段

通过将你的 foo() 版本放在命名空间 "mycode" 中，它与第三方库提供的 foo() 函数隔离开来。要调用启用命名空间的 foo() 版本，请使用 ::（也称为作用域解析运算符）将命名空间前置到函数名，如下所示。

```
mycode::foo(); // Calls the "foo" function in the "mycode" namespace
```

任何位于 "mycode" 命名空间块中的代码都可以调用同一命名空间中的其他代码，而无需显式前置命名空间。这种隐式命名空间有助于使代码更精确、更易读。你也可以使用 using 指令避免前置命名空间。该指令告诉编译器，后续代码正在使用指定命名空间中的名称。因此，对于后续代码，命名空间是隐式的：

![](img/54b594caaf7430c479dc1b5dd490a4e6_39_0.png)

```
#include "namespaces.h"
using namespace mycode;
int main()
{
    foo(); // Implies mycode::foo();
    return 0;
}
```

来自 namespaces/usingnamespaces.cpp 的代码片段

单个源文件可以包含多个 using 指令，但要注意不要过度使用这种快捷方式。在极端情况下，如果你声明使用人类已知的每个命名空间，那么你实际上就完全消除了命名空间！如果你使用两个包含相同名称的命名空间，名称冲突将再次发生。同样重要的是要知道你的代码在哪个命名空间中运行，以免不小心调用错误版本的函数。

你之前见过命名空间语法——你在 Hello, World 程序中使用过它，其中 cout 和 endl 实际上是在 std 命名空间中定义的名称。你可以像下面这样使用 using 指令编写 Hello, World：

```
#include <iostream>
using namespace std;
int main()
{
    cout << "Hello, World!" << endl;
    return 0;
}
```

using 指令也可用于引用命名空间中的特定项。例如，如果你打算使用的 std 命名空间的唯一部分是 cout，则可以按如下方式引用它：

```
using std::cout;
```

后续代码可以引用 cout 而无需前置命名空间，但 std 命名空间中的其他项仍需要显式指定：

```
using std::cout; cout << "Hello, World!" << std::endl;
```

## 变量

在 C++ 中，变量可以在代码中几乎任何位置声明，并且可以在当前块中声明行下方的任何位置使用。变量可以在不赋值的情况下声明。这些未初始化的变量通常会根据内存中当时的内容获得一个半随机值，并且是无数错误的根源。在 C++ 中，变量也可以在声明时赋予初始值。以下代码展示了两种变量声明方式，均使用 ints，表示整数值。

```
int uninitializedInt;
int initializedInt = 7;
cout << "uninitializedInt" << " is a random value" << endl;
cout << "initializedInt" << " was assigned an initial value" << endl;
```

运行时，此代码将为第一行输出内存中的随机值，为第二行输出数字 7。此代码还展示了如何将变量与输出流一起使用。

> 大多数编译器在代码使用未初始化变量时会发出警告，某些 C++ 环境在访问未初始化变量时可能会报告运行时错误。

以下表格显示了 C++ 中最常用的变量类型。

| 类型 | 描述 | 用法 |
| :--- | :--- | :--- |
| int | 正整数和负整数，范围取决于编译器 | int i = 7; |
| short (int) | 短整数（通常 2 字节） | short s = 13; |
| long (int) | 长整数（通常 4 字节） | long l = -7; |
| long long (int) | 长长整数，范围取决于编译器，但至少与 long 相同（通常 8 字节） | long long ll = 14; |
| unsigned int unsigned short (int) unsigned long (int) unsigned long long (int) | 将前述类型限制为 >= 0 的值 | unsigned int i = 2; unsigned short s = 23; unsigned long l = 5400; unsigned long long ll = 140; |
| float | 浮点数 | float f = 7.2f; |
| double | 双精度数，精度至少与 `float` 相同 | `double d = 7.2;` |
| long double | 长双精度数，精度至少与 `double` 相同 | `long double d = 16.98L;` |
| char | 单个字符 | `char ch = 'm';` |
| char16_t | 单个 16 位字符 | `char16_t ch16 = u'm';` |
| char32_t | 单个 32 位字符 | `char32_t ch32 = U'm';` |
| wchar_t | 单个宽字符，大小取决于编译器 | `wchar_t w = L'm';` |
| bool | true 或 false（与非 0 或 0 相同） | `bool b = true;` |
| auto | 编译器将自动确定类型 | `auto i = 7; // i will be an int` |
| decltype(expr) | 类型将是表达式 expr 的类型 | `int i = 7; decltype(i) j = 8; // j will also be an int` |

> C++ 不提供基本字符串类型。但是，标准库中提供了字符串的标准实现，如本章后面和第 14 章中所述。

可以通过强制转换将变量转换为其他类型。例如，可以将 int 强制转换为 bool。C++ 提供了三种显式更改变量类型的方法。第一种方法是 C 语言的遗留方式，但仍是最常用的。第二种方法乍看起来更自然，但很少见。第三种方法最为冗长，但通常被认为是最整洁的。

```
bool someBool = (bool) someInt; // method 1
bool someBool = bool(someInt); // method 2
bool someBool = static_cast<bool>(someInt); // method 3
```

如果整数为 0，结果为 false，否则为 true。第 9 章更详细地描述了不同的强制转换方法。在某些上下文中，变量可以自动强制转换，或称为 _强制转换_。例如，short 可以自动转换为 long，因为 long 表示相同类型的数据并具有额外精度。

```
long someLong = someShort; // no explicit cast needed
```

自动强制转换变量时，需要注意潜在的数据丢失。例如，将 float 强制转换为 int 会丢弃信息（数字的小数部分）。如果在没有显式强制转换的情况下将 float 赋值给 int，许多编译器会发出警告。如果你确定左侧类型与右侧类型完全兼容，则可以隐式强制转换。

## 运算符

如果没有方法更改变量，变量又有什么用？以下表格显示了 C++ 中最常用的运算符及其示例代码。请注意，C++ 中的运算符可以是二元运算符（作用于两个变量）、一元运算符（作用于单个变量），甚至是三元运算符（作用于三个变量）。C++ 中只有一个三元运算符，它将在“条件语句”部分中介绍。

| 运算符 | 描述 | 用法 |
| :--- | :--- | :--- |
| = | 二元运算符，将右侧值赋给左侧变量。 | `int i;`<br>`i = 3;`<br>`int j;`<br>`j = i;` |
| ! | 一元运算符，取变量 true/false（非 0/0）状态的补码。 | `bool b1 = !true;`<br>`bool b2 = !b1;` |
| + | 二元运算符，用于加法。 | `int i = 3 + 2;`<br>`int j = i + 5;`<br>`int k = i + j;` |
| - * / | 二元运算符，用于减法、乘法和除法。 | `int i = 5-1;`<br>`int j = 5*2;`<br>`int k = j / i;` |
| % | 二元运算符，用于除法运算的余数。也称为 `mod` 运算符。 | `int remainder = 5 % 2;` |
| ++ | 一元运算符，将变量递增 1。如果运算符出现在变量之后或称为 `post-increment`，则表达式的结果是未递增的值。如果运算符出现在变量之前或称为 `pre-increment`，则表达式的结果是新值。 | `i++;`<br>`++i;` |
| -- | 一元运算符，将变量递减 1。 | `i--;`<br>`--i;` |

