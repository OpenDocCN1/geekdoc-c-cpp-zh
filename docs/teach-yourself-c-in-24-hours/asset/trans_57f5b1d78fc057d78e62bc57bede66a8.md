
此页故意留空

## 第 21 小时

## 使用 C++0x 的新特性

## 本小时你将学到：

- 如何创建更安全的空指针
- 如何创建常量表达式
- 如何为自动类型变量赋值
- 如何使用新的基于范围的 for 循环

### C++ 的下一个版本

自 1979 年由 Bjarne Stroustrup 创建 C++ 编程语言以来，它已经经历了多次重大修订。

1983 年，其名称从 C for Classes 改为 C++，并添加了虚函数、运算符重载和引用等众多特性。两年后，Stroustrup 的著作《C++ 程序设计语言》第一版出版，为一门尚未成为官方标准的语言提供了完整的参考。

1989 年，C++ 2.0 版本发布，包含多重继承、静态成员函数和抽象类等特性。

九年后，C++ 标准委员会发布了该语言的标准化版本，该版本非正式地被称为 C++98。

在编写本书时，对 C++ 下一个版本的工作仍在继续。它最初预计将在 2008 年或 2009 年完成，这些日期使其获得了 C++0x 的绰号。（0x 代表年份的最后两位数字。）

尽管 C++0x 尚未发布，但在其漫长的孵化期间，主要的 C++ 工具已经添加了一些特性。你今天就可以开始利用该语言的几项重大改进。

### 空指针常量

如你在第 10 小时“创建指针”中所学，使用指针时确保它们始终有一个值非常重要。未初始化的指针可能指向内存中的任何位置。这些所谓的野指针会对你的程序构成安全和稳定性风险。

为防止这种情况，创建指针时会为其赋予空值。可以使用 0 或 NULL 作为值：

```
int *pBuffer = 0;

int *pBuffer = NULL;
```

这两者完成的是同一件事。NULL 是一个预处理器宏，会被转换为 0（整数）或 0L（长整型）。

以这种方式设置空指针在几乎所有情况下都能正常工作，但当类依赖于函数重载时，会产生歧义。考虑一个重载函数，它接受字符指针或整数作为参数：

```
void displayBuffer(char *);
void displayBuffer(int);
```

如果用空指针调用此函数，将调用 displayBuffer(int) 成员函数，尽管这可能不是程序员的本意。

C++0x 通过添加一个新关键字 nullptr 来解决这个指针问题，它表示空指针的值：

```
int *pBuffer = nullptr;
```

出于向后兼容的原因，常量 0 仍然作为空指针值有效，但 nullptr 更受推荐。

nullptr 值不会隐式转换为整数类型，除了布尔值。对于布尔值，nullptr 转换为 false。

Swapper 程序（清单 21.1）使用指针将一个变量的值赋给另一个变量。

### 清单 21.1 Swapper.cpp 的完整文本

```
#include <iostream>

int main()
{
  int value1 = 12500;
  int value2 = 1700;
  int *pointer2 = nullptr;

  // give pointer the address of value2
  pointer2 = &value2;
  // dereference the pointer and assign to value1
  value1 = *pointer2;
  pointer2 = 0;

  std::cout << "value1 = " << value1 << "\n";

  return 0;
}
```

运行 Swapper 以生成以下输出：

value1 = 1700

pointer2 变量被初始化为空指针，然后在第 10 行被赋予 value2 变量的地址。这被解引用并存储在 value1 中（第 12 行），替换了其原始值。

> 你的编译器可能会报错，提示类似“nullptr”在此作用域中未声明的错误。此错误表明你的 C++ 开发环境不支持本小时描述的 C++0x 特性——或者你未启用这些特性进行编译。GNU 编译器套件 4.6.0 版支持 C++0x，前提是你使用命令行选项 -std=c++0x 进行编译。
>
> 即使你的编译器不支持这些特性，即使不亲自尝试，它们也应该足够简单，易于学习。

### 编译时常量表达式

C++ 编译器会竭尽全力使程序运行得更快，在可能的地方优化你编写的代码。提高效率的一个简单机会是将两个常量相加，如以下示例代码所示：

```
const int decade = 10;
int year = 2011 + decade;
```

因为表达式 2011 + decade 的两部分都是常量，编译器会对该表达式求值，并以结果 2021 的编译形式存储。编译器的行为就好像 year 被赋值为 2021。

函数可以使用 const 关键字返回常量值：

```
const int getCentury()
{
 return 100;
}
```

因此，你可能会认为以下表达式有优化的潜力：

```
int year = 2011 + getCentury();
```

虽然成员函数返回一个常量，但函数本身可能不是常量。它可能会更改全局变量或调用非常量成员函数。

C++0x 通过 constexpr 关键字将常量表达式添加到语言中：

```
constexpr int getCentury()
{
 return 100;
}
```

常量表达式必须具有非 void 返回类型，并且其内容必须包含 return 表达式。返回的表达式只能包含字面值、对其他常量表达式的调用，或也已使用 constexpr 定义的变量。

以下语句将变量定义为 constexpr：

```
const int century = 100;
constexpr year = 2011 + century;
```

Circle 程序（清单 21.2）使用常量表达式来表示 PI 的值，并根据用户输入的半径值计算圆的面积。

### 清单 21.2 Circle.cpp 的完整文本

```
#include <iostream>

// get an approximate value of PI
constexpr double getPi() {
return (double) 22 / 7;
}

int main()
{
float radius;

std::cout << "Enter the radius of the circle: ";
std::cin >> radius;

// the area equals PI * the radius squared
    double area = getPi() * (radius * radius);

    std::cout << "\nCircle's area: " << area << "\n";

    return 0;
}
```

以下是半径为 11 时程序的示例输出：

请输入圆的半径： 11
圆的面积： 380.286

C++ 没有用于 PI 值的关键字。将 22 除以 7 是其值的一个合理近似，适用于某些用途。在 C++ 中作为 double 存储时，它等于 3.14286，即 PI 四舍五入到五位小数后的值。

Circle 程序将 22 / 7 计算为常量表达式。该函数能够这样做是因为它只包含一条语句，即 return 表达式，并且只包含字面值、常量或常量表达式。

> constexpr 关键字在 Microsoft Visual Studio 10 中不受支持，因此如果你在该开发环境中进行 C++ 编程，就无法利用这一新特性。它应该在下一个版本中可用。

### 自动类型变量

你在 C++ 中学习关于变量的第一件事之一就是，内置数据类型（如 long 和 double）的大小在不同实现中可能不同。

sizeof() 函数告诉你一个类型占用多少字节：

```
std::cout << "Integers require " << sizeof(int) << " bytes."
```

C++0x 中的新 auto 关键字使类型能够根据最初赋给它的值进行推断。编译器会找出适当的数据类型。

以下是一个示例：

```
auto index = 3;
auto gpa = 2.25F;
auto rate = 500 / 3.0;
```

这些语句创建一个保存 int 值的 index 变量、一个保存 float 值的 gpa 变量和一个保存 double 值的 rate 变量。初始化时赋给变量的字面值决定了变量的类型。
