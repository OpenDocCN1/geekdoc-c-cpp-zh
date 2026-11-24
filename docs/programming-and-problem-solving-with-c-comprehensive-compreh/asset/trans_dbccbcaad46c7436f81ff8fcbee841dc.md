

```cpp
// **************************************************
// SPECIFICATION File for a Date ADT
// **************************************************

class Date
{
public:
    Date();
    Date(int initMonth, int initDay, int initYear);
    // Knowledge responsibilities
    int GetMonth() const;
    int GetDay() const;
    int GetYear() const;
    bool operator<(const Date& otherDate) const;
    bool operator>(const Date& otherDate) const;
    bool operator==(const Date& otherDate) const;

private:
    int month;
    int day;
    int year;
};
```

重载符号的语法是单词 **operator** 后跟要重载的符号。当我们使用这些运算符时，它们各有两个操作数，但参数列表中只显示了一个参数。另一个操作数在哪里？第一个操作数是应用运算符的对象，第二个操作数是参数。在 C++ 中，此类函数称为 *运算符函数*。以下是它们的实现：

```cpp
bool Date::operator<(const Date& otherDate) const
{
    if (year < otherDate.year)
        return true;
    else if (year > otherDate.year)
        return false;
    else if (month < otherDate.month)
        return true;
    else if (month > otherDate.month)
        return false;
    else if (day < otherDate.day)
        return true;
    else return false;
}
```

```cpp
bool Date::operator>(const Date& otherDate) const
{
    if (year > otherDate.year)
        return true;
    else if (year < otherDate.year)
        return false;
    else if (month > otherDate.month)
        return true;
    else if (month < otherDate.month)
        return false;
    else if (day > otherDate.day)
        return true;
    else return false;
}
```

```cpp
bool Date::operator==(const Date& otherDate) const
{
    return (month==otherDate.month) && (day==otherDate.day)
        && (year==otherDate.year);
}
```

以下是一个测试驱动程序，展示如何使用这些函数。在练习中，你需要为类 **Date** 构建测试计划，并重载剩余的关系运算符。

```cpp
// ***********************************************************
// This is a test driver for class Date
// ***********************************************************
#include <iostream>
#include "Date.h"
using namespace std;

int main ()
{
   Date date1(1, 1, 2008);
   Date date2(2, 2, 2007);
   if (date1 > date2)
      cout << "date1 is greater than date2" << endl;
   if (date2 < date1)
      cout << "date2 is less than date1" << endl;
   if (date1 == date1)
      cout << "date1 is equal to date1" << endl;

   return 0 ;
}
```

```
date1 is greater than date2
date2 is less than date1
date1 is equal to date1
```

由此可见，类 **Date** 的对象现在可以使用关系运算符 <、> 和 == 进行比较。在这些示例中，运算符左侧的操作数作为参数传递给函数的第一个操作数；也就是说，它是函数应用的对象。运算符右侧的操作数作为参数传递给函数参数列表中的参数。

### 重载运算符的准则如下：

- 1. 除 ::、.、sizeof 和 ?: 之外，所有 C++ 运算符均可重载。
- 2. 重载运算符的一个操作数必须是类实例。
- 3. 不能更改运算符的标准优先顺序、定义新的运算符符号、更改运算符的操作数个数，或更改运算符的结合性。
- 4. 重载一元运算符：如果 data 是 SomeClass 类型，并且你想重载（例如）一元减运算符，那么你会将运算符函数标题写为 **data.operator-()**。空参数列表告诉编译器，你指的是减运算符的一元版本。当你调用重载的一元减运算符时，运算符右侧的操作数是函数应用的对象。
- 5. 重载二元运算符：如果 **data** 是 **SomeClass** 类型，并且你在类 **SomeClass** 中重载了（例如）加法运算符 (+)，那么 **data + otherData** 等效于 **data.operator+(otherData)**。

如准则 1 所述，除少数运算符外，所有 C++ 运算符均可重载，包括赋值、数组索引、函数调用、指针解引用以及流（移位）运算符。在尝试重载 ()、[]、->、<< 和 >> 之前，你应查阅 C++ 参考资料，因为这些运算符涉及一些本文未涵盖的额外注意事项。

### 使用 *this*

在前面的示例中，> 函数基本上与 < 函数相同，只是在所有 if 语句中都使用了 > 关系运算符。一旦为 **Date** 定义了 <，最好能避免检查 **Date** 的每个成员，只需将 > 函数的函数体写成如下形式：**return otherDate < thisDate; // Would be nice, but doesn't work**

该语句的问题是 **thisDate** 处处未定义。我们如何从对象内部引用整个对象呢？C++ 通过提供一个保留字 **this** 来解决这个问题，它表示指向当前对象的指针。要访问该对象，我们需要使用 * 运算符对 **this** 进行解引用。然后可以将 > 函数重写如下：

```cpp
bool Date::operator>(const Date& otherDate) const
{
    return otherDate < *this; // Compares parameter with current object
}
```

运算符重载是 C++ 的一项非常强大的特性，它可以使用户定义的类型在表达式和输入/输出的使用方式上与内置类型几乎相同。编程语言社区内部关于运算符重载是否可取一直存在一些争论（例如，Java 的设计者刻意从该语言中省略了该功能）。在特定上下文中，例如为科学计算创建矩阵代数包时，这种效果可以使程序员以非常自然且紧凑的语法表达算法。然而，过度使用运算符重载也可能导致令人困惑的代码，表面上表达式在操作内置类型，但实际上是在操作用户定义的类型。出于此原因，仔细的文档编写和使用解释性注释是运算符重载的重要辅助手段。

### 快速检查

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1128_0.png)

- 16.3.1 为重载小于运算符 (<) 的运算符函数编写一个函数标题。（第 845-847 页）
- 16.3.2 使用运算符重载的好处是什么？（第 848 页）
- 16.3.3 使用运算符重载的缺点是什么？（第 848 页）

## 16.4 异常

假设我们正在编写一个程序，其中经常需要将两个整数相除并获取商。在每种情况下，我们都需要检查是否除以 0，因此我们编写一个名为 Quotient 的函数，它返回任意两个整数的商，除非分母为 0：

```cpp
int Quotient(int numer, int denom)
{
    if (denom != 0)
        return numer / denom;
    else
        // What to do?
}
```

我们面临一个问题：如果分母为 0，这个函数应该怎么做？这个问题不容易回答。以下是一些可能性，但没有一种是完全令人满意的：

- 1. 不执行除法，并悄悄返回到调用代码。
- 2. 打印错误消息并返回一个任意整数值。
- 3. 将 -9999 等特殊值返回给调用者，作为出错的信号。
- 4. 使用第三个参数重写该函数，该参数是一个布尔标志，指示成功或失败。
- 5. 打印错误消息并停止程序。

选择 1 显然不负责任。选择 2 可能通过显示错误消息来帮助运行程序的人，但不会通知调用代码出了问题。选择 3 在某些情况下可能可以接受，但通常不是一个好的解决方案。如果分子和分母可以是任何整数，那么 –9999 是一个完全有效的商，无法与特殊信号值区分开来。选择 4 是一种合理的方法，程序员经常使用。在我们的情况中，它的缺点是我们应该将返回值的函数（仅返回一个值）更改为 void 函数，以便通过参数列表作为引用参数返回两个值：商和布尔标志。选择 5 几乎从不令人满意。应允许调用代码——而不是被调用的函数——决定在出错时该怎么做。也许调用者希望采取措施从错误中恢复并继续执行程序，而不是终止它。

摆脱困境的一种方法是消除困境！按如下方式使用函数前置条件：

```cpp
int Quotient(int numer, int denom)
// Pre: denom is not zero
// Post: Return value is numer / denom
{
    return numer / denom;
}
```

在此，调用者必须在调用函数之前确保前置条件为真；因此，函数不需要执行任何错误检测。相反，使用这种方法时，调用者负责错误检测和错误处理。在本书中，我们一直使用这种利用前置条件从被调用函数中消除错误检测的策略。然而，在某些情况下，只有在尝试操作后才能检测到错误，而不能在操作之前检测。

例如，一个名为 ReadInt 的函数应该从键盘读取一个整数值，但可能会发现用户错误地输入了一些字母（在这种情况下，输入变量不会更改，并且 cin 流进入失败状态）。在这种情况下，我们无法为 ReadInt 声明“下一个输入值是有效整数”的前置条件，因为 ReadInt 的调用者无法预测键盘前的人会输入什么。为了处理此类错误（以及对于不希望使用前置条件方法的程序员），C++ 语言提供了异常处理机制。

