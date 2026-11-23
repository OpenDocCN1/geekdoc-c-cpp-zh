

## Windows DLL 和函数指针

使用函数指针的一个常见用例是获取动态链接库中函数的指针。以下示例获取 Microsoft Windows 动态链接库 (DLL) 中函数的指针。DLL 基本上是一个由代码和数据组成的库，可以被任何程序使用。特定 Windows DLL 的一个示例是 User32 DLL，它除了提供许多其他功能外，还提供在屏幕上显示消息框的函数。Windows DLL 的细节超出了本书关于平台无关 C++ 的范围，但对于 Windows 程序员来说非常重要，值得简要讨论，并且它是函数指针的一个很好的示例。

User32.dll 中用于显示消息框的一个函数称为 `MessageBoxA()`。假设你只在需要显示消息框时才加载此库。可以使用 Windows `LoadLibraryA()` 函数（需要 `<Windows.h>`）在运行时加载库：

```cpp
HMODULE lib ( ::LoadLibraryA("User32.dll") );
```

此调用的结果是一个 _库句柄_，如果出错则为 `NULL`。在从库中加载函数之前，你需要知道函数的原型。`MessageBoxA()` 的原型如下：

```cpp
int MessageBoxA(HWND, LPCSTR, LPCSTR, UINT);
```

第一个参数是拥有消息框的窗口（可以为 NULL），第二个是要显示为消息的字符串，第三个是窗口标题，第四个是消息框的配置标志，例如要显示哪些按钮和哪个图标。

现在可以为具有所需原型的函数指针定义一个类型别名 `MessageBoxFunction`：

```cpp
using MessageBoxFunction = int (*)(HWND, LPCSTR, LPCSTR, UINT);
```

成功加载库并为函数指针定义类型别名后，可以按如下方式获取库中函数的指针：

```cpp
MessageBoxFunction messageBox {
    (MessageBoxFunction)::GetProcAddress(lib, "MessageBoxA") };
```

如果失败，`messageBox` 将为 `nullptr`。如果成功，可以按如下方式调用加载的函数。`MB_OK` 是一个标志，用于在消息框中仅显示一个确定按钮。

```cpp
messageBox (NULL, "Hello World!", "ProC++", MB_OK);
```

## 成员函数指针（和数据成员）

如前一节所述，你可以创建和使用指向独立函数的指针。你也知道可以使用指向独立变量的指针。现在，考虑指向类数据成员和成员函数的指针。在 C++ 中，获取类数据成员和成员函数的地址以获得指向它们的指针是完全合法的。但是，你不能在没有对象的情况下访问非静态数据成员或调用非静态成员函数。类数据成员和成员函数的整个要点在于它们按对象基础存在。因此，当你想要通过指针调用成员函数或访问数据成员时，必须在对象的上下文中解引用指针。以下是使用第 1 章“C++ 与标准库速成课”中介绍的 Employee 类的示例：

```cpp
int (Employee::*functionPtr)() const { &Employee::getSalary };
Employee employee { "John", "Doe" };
println("{}", (employee.*functionPtr)());
```

不要对语法惊慌。第一行声明一个名为 functionPtr 的变量，类型为指向 Employee 的非静态 const 成员函数的指针，该函数不接受参数并返回 int。同时，它将此变量初始化为指向 Employee 类的 getSalary() 成员函数。此语法与声明简单函数指针非常相似，只是在 *functionPtr 之前添加了 Employee::。还要注意，在这种情况下 & 是必需的。

第三行（通过 functionPtr 指针）在 employee 对象上调用 getSalary() 成员函数。注意 employee.*functionPtr 周围的括号。它们是必需的，因为 operator() 的优先级高于 .*。

如果你有一个指向对象的指针，可以使用 ->* 而不是 .*，如以下代码片段所示：

```cpp
int (Employee::*functionPtr)() const { &Employee::getSalary };
Employee johnd { "John", "Doe" };
Employee* employee { &johnd };
println("{}", (employee->*functionPtr)());
```

functionPtr 的定义可以通过类型别名变得更易于阅读：

```cpp
using PtrToGet = int (Employee::*)() const;
PtrToGet functionPtr { &Employee::getSalary };
Employee employee { "John", "Doe" };
println("{}", (employee.*functionPtr)());
```

最后，可以使用 auto 进一步简化：

```cpp
auto functionPtr { &Employee::getSalary };
Employee employee { "John", "Doe" };
println("{}", (employee.*functionPtr)());
```

> **NOTE** 你可以通过使用 std::mem_fn() 摆脱 .* 或 ->* 语法，将在本章后面关于函数对象的上下文中解释。

指向成员函数和数据成员的指针在日常编程中不会经常出现。但是，请记住，你不能在没有对象的情况下解引用指向非静态成员函数或数据成员的指针。偶尔，你可能想尝试将指向非静态成员函数的指针传递给需要函数指针的函数（如 qsort()），这根本行不通。

> **NOTE** C++ 允许你在没有对象的情况下解引用指向静态数据成员或静态成员函数的指针。

## 函数对象

你可以重载类中的函数调用运算符，使得类的对象可以用来代替函数指针。这些对象称为 *函数对象*，或者简称 *functors*。使用函数对象而不是简单函数的好处是，函数对象可以在调用之间保持状态。

### 编写你的第一个函数对象

如第 15 章“重载 C++ 运算符”中所述，要使任何类成为函数对象，你只需为函数调用运算符提供一个重载。以下是一个快速提醒：

```cpp
class IsLargerThan
{
public:
    explicit IsLargerThan(int value) : m_value { value } {}
    bool operator()(int value1, int value2) const {
        return value1 > m_value && value2 > m_value;
    }
private:
    int m_value;
};

int main()
{
    vector values1 { 2, 500, 6, 9, 10, 101, 1 };
    vector values2 { 4, 4, 2, 9, 0, 300, 1 };
    findMatches(values1, values2, IsLargerThan { 100 }, printMatch);
}
```

请注意，`IsLargerThan` 类的重载函数调用运算符标记为 `const`。在这个示例中这并非严格必要，但如下一章所述，对于大多数标准库算法，谓词的函数调用运算符必须是 `const`。

还要记住，如第 15 章所述，从 C++23 开始，如果重载的 operator() 不需要访问仿函数的任何非静态数据成员和成员函数，则可以将其标记为 `static`。这样做允许编译器更好地优化代码。

### 标准库中的函数对象

下一章讨论的许多标准库算法，例如 `find_if()`、`accumulate()` 等，接受回调（例如函数指针和函数对象）作为参数以自定义算法的行为。C++ 在 `<functional>` 中提供了几个预定义的函数对象类，用于执行最常用的回调操作。本节对这些预定义函数对象进行了概述。

你的 `<functional>` 可能还包含 `bind1st()`、`bind2nd()`、`mem_fun()`、`mem_fun_ref()` 和 `ptr_fun()` 等函数。这些函数自 C++17 标准以来已被正式移除，因此本书不再进一步讨论。你应该避免使用它们。

## 算术函数对象

C++ 为五个二元算术运算符提供了函数对象类模板：plus、minus、multiplies、divides 和 modulus。此外，还提供了一元 negate。这些类以操作数的类型为参数，是实际运算符的包装器。它们接受一个或两个模板类型的参数，执行操作并返回结果。以下是使用 plus 类模板的示例：

```cpp
plus<int> myPlus;
int res { myPlus(4, 5) };
println("{}", res);
```

这个示例当然很愚蠢，因为当你可以直接使用 operator+ 时，没有理由使用 plus 类模板。算术函数对象的好处是，你可以将它们作为回调传递给其他函数，而这与直接使用算术运算符无法直接做到。

例如，以下代码片段定义了一个接受 Operation 作为其最后一个参数的受约束 accumulated() 函数模板。geometricMean() 的实现使用预定义的 multiplies 函数对象的实例调用 accumulated()：

```cpp
template <input_iterator Iter, copy_constructible StartValue,
         invocable<const StartValue&, const StartValue&, Operation>>
auto accumulatedData(Iter begin, Iter end,
                     const StartValue& startValue, Operation op)
{
    auto accumulated = startValue;
    for (Iter iter { begin }; iter != end; ++iter) {
        accumulated = op(accumulated, *iter);
    }
    return accumulated;
}

double geometricMean(span<const int> values)
{
    auto mult {accumulatedData(cbegin(values), cend(values), 1, multiplies<int>{})};
    return pow(mult, 1.0 / values.size()); // pow() is defined in <cmath>
}
```

表达式 multiplies<int>() 创建一个新的 multiplies 函数对象类模板对象，使用类型 int 实例化它。

其他算术函数对象的行为类似。

> WARNING 算术函数对象只是算术运算符的包装器。要在某个类型的对象上使用它们，你必须确保这些类型实现了适当的操作，例如 operator* 或 operator+。

### 透明运算符函数对象

C++ 支持透明运算符函数对象，允许你省略模板类型参数。例如，你可以只指定 multiplies<>，即 multiplies<void>{} 的简写，而不是 multiplies<int>{}：

