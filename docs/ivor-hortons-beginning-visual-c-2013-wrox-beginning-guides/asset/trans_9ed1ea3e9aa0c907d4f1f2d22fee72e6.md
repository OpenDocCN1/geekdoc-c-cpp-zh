

你可以在命名空间中定义一个变量值并在示例中使用它：

```
// Ex2_10.cpp
// Declaring a namespace
#include <iostream>
namespace myStuff
{
    int value {};
}
int main()
{
    std::cout << "Enter an integer: ";
    std::cin >> myStuff::value;
    std::cout << "\nYou entered " << myStuff::value
              << std::endl;
    return 0;
}
```

myStuff 命名空间定义了一个作用域，在该作用域内定义的每个名称都由命名空间名称限定。要从命名空间外部引用在命名空间内声明的名称，必须使用命名空间名称对其进行限定。在命名空间作用域内，其中的任何名称都可以不加限定地引用——它们都属于同一个家族。你必须使用命名空间名称 myStuff 来限定名称 value。否则，程序将无法编译。main() 引用两个不同命名空间中的名称，通常你可以在程序中拥有所需数量的命名空间。你可以通过添加 using 指令来消除对 value 进行限定的需要：

```
// Ex2_11.cpp
// Using a using directive
#include <iostream>
namespace myStuff
{
    int value {};
}
using namespace myStuff; // Make all the names in myStuff available
int main()
{
    std::cout << "Enter an integer: ";
    std::cin >> value;
    std::cout << "\nYou entered " << value
              << std::endl;
    return 0;
}
```

你也可以为 std 添加 using 指令。通常，如果你使用命名空间，就不应该在代码中到处添加它们的 using 指令；否则，一开始就不必费心使用命名空间。我会在一些示例中为 std 添加 using 指令，以保持代码简洁易读。当你刚开始学习一门新编程语言时，你可以避免混乱，无论它在实践中有多有用。

## 多个命名空间

实际程序可能涉及多个命名空间。你可以对给定名称的命名空间进行多次声明，所有同名命名空间块的内容都位于同一个命名空间中。例如，你可能有一个包含两个命名空间的程序文件：

```
namespace sortStuff
{
// Everything in here is within sortStuff namespace
}

namespace calculateStuff
{
// Everything in here is within calculateStuff namespace
// To refer to names from sortStuff they must be qualified
}

namespace sortStuff
{
// This is a continuation of the namespace sortStuff
// so from here you can refer to names in the first sortStuff namespace
// without qualifying them
}
```

对给定名称的命名空间的第二次声明是第一次声明的延续，因此你可以从第二个命名空间块引用第一个命名空间块中的名称，而无需对其进行限定。它们都在同一个命名空间中。当然，你不会故意以这种方式组织源文件，但这在头文件中可能会很自然地出现。例如，你可能会有这样的内容：

```
#include <iostream>   // Contents are in namespace std
#include "myheader.h" // Contents are in namespace myStuff
#include <string>     // Contents are in namespace std
// and so on...
```

这里，iostream 和 string 是标准库头文件，myheader.h 表示包含我们程序代码的头文件。你在命名空间方面面临的情况与前面的示例完全平行。

这让你对命名空间的工作原理有了基本了解。命名空间的内容远比我在这里讨论的要多，但如果你掌握了这部分，将来需要时应该能够毫不困难地进一步了解。

## 总结

本章介绍了计算的基础知识。你已经了解了语言提供的所有基本数据类型，以及直接操作这些类型的所有运算符。

虽然我讨论了所有基本类型，但不要误以为只有这些。还有基于基本类型的更复杂的类型，正如你将看到的，最终你将创建自己的原始类型。

## 练习

- 1. 编写一个程序，提示用户输入一个数字，然后将其打印出来，使用整数作为局部变量。

- 2. 编写一个程序，从键盘读取一个整数值到 int 类型的变量中，并使用位运算符之一（即，不是 % 运算符）来确定除以 8 时的正余数。例如，29 = (3 x 8) + 5 和 -14 = (-2 x 8) + 2 除以 8 时的正余数分别为 5 和 2。

- 3. 为以下表达式加上完整的括号，以显示优先级和结合性：
  - 1 + 2 + 3 + 4
  - 16 * 4 / 2 * 3
  - a > b? a : c > d? e: f
  - a & b && c & d

- 4. 创建一个程序，给定像素中的宽度和高度，使用以下语句计算计算机屏幕的宽高比：

```
int width {1280};
int height {1024};
double aspect {width / height};
```

输出结果时，你会得到什么答案？这结果令人满意吗——如果不满意，在不添加更多变量的情况下，你可以如何修改代码？

- 5. （高级）不运行它，你能算出以下代码将输出什么值，以及为什么吗？

```
unsigned s {555};
int i {static_cast<int>((s >> 4) & ~(-0 << 3))};
cout << i;
```

## 本章所学内容

| 主题 | 概念 |
| :--- | :--- |
| main() 函数 | C++ 程序由一个或多个函数组成，必须包含一个名为 `main()` 的全局函数，程序从这里开始执行。 |
| 函数体 | 函数的可执行部分由花括号之间的语句组成。 |
| 语句 | 语句以分号结束，可以跨多行编写。 |
| 名称 | 命名对象（如变量或函数）的名称可以由字母、下划线和数字组成，第一个字符必须是字母或下划线。区分大写和小写字母。 |
| 保留字 | C++ 中的保留字称为关键字。你不能在代码中将关键字用作名称。 |
| 基本类型 | C++ 中的所有常量和变量都有特定的类型。基本类型包括 `char`、`signed char`、`unsigned char`、`wchar_t`、`short`、`unsigned short`、`int`、`unsigned int`、`long`、`unsigned long`、`long long`、`unsigned long long`、`bool`、`float`、`double` 和 `long double`。 |
| 声明 | 你在以分号结尾的定义语句中定义变量的名称和类型。你也可以在定义中为变量指定初始值。 |
| const 修饰符 | 你可以使用 `const` 修饰符来保护变量的值。这将防止在程序中直接修改该变量。任何尝试修改 `const` 变量的操作都会导致编译器错误消息。 |
| 自动变量 | 默认情况下，变量是自动的，这意味着它仅从声明点存在到其定义所在作用域结束（即定义后的第一个右花括号）。 |
| static 变量 | 变量可以声明为 `static`，在这种情况下，它将在程序生命周期内继续存在。它只能在定义所在的作用域内访问。 |
| 全局变量 | 变量可以在程序的所有块之外声明，在这种情况下，它们具有全局命名空间作用域。具有全局命名空间作用域的变量在整个程序中都可访问，除非存在同名的局部变量。即使在这种情况下，它们仍然可以通过作用域解析运算符访问。 |
| 枚举 | 枚举是你定义的具有固定值集合的类型。你应该使用关键字 `enum class` 定义的类型安全枚举。 |
| 命名空间 | 命名空间定义了一个作用域，其中声明的每个名称都由命名空间名称限定。从命名空间外部引用名称时，需要对名称进行限定。你可以从命名空间外部通过使用命名空间名称来限定对象名称，从而访问命名空间中的单个对象。或者，你可以为要引用的命名空间中的每个名称提供一个 `using` 声明。 |

