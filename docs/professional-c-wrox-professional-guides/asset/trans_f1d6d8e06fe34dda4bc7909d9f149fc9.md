

例如，以下 Rect 类定义了一个满足先前要求的 constexpr 构造函数，还定义了一个执行某些计算的 constexpr getArea() 方法。

```cpp
class Rect
{
public:
    constexpr Rect(int width, int height)
        : mWidth(width), mHeight(height) {}
    constexpr int getArea() const { return mWidth * mHeight; }
private:
    int mWidth, mHeight;
};
```

代码片段来自 Constexpr/constexprClasses.cpp

使用此类声明 constexpr 对象非常简单：

```cpp
constexpr Rect r(8, 2);
myArray[r.getArea()]; // OK with C++11
```

代码片段来自 Constexpr/constexprClasses.cpp

## static 关键字

C++ 中 static 关键字有多种用途，看似互不相关。“重载”该关键字的部分动机是试图避免向语言中引入新关键字。

### 静态数据成员和方法

你可以声明类的静态数据成员和方法。与非静态数据成员不同，静态数据成员不是每个对象的一部分。相反，该数据成员只有一个副本，存在于该类的任何对象之外。

静态方法同样位于类级别而非对象级别。静态方法不在特定对象的上下文中执行。

第 7 章提供了静态成员和方法的示例。

### 静态链接

在介绍 static 关键字用于链接的用法之前，你需要了解 C++ 中链接的概念。C++ 源文件分别独立编译，生成的目标文件随后链接在一起。C++ 源文件中的每个名称（包括函数和全局变量）都有一个链接属性，要么是内部链接，要么是外部链接。外部链接意味着该名称可从其他源文件访问。内部链接（也称为静态链接）意味着不可。默认情况下，函数和全局变量具有外部链接。不过，你可以通过在声明前加上 static 关键字来指定内部（或静态）链接。例如，假设你有两个源文件：FirstFile.cpp 和 AnotherFile.cpp。以下是 FirstFile.cpp：

![](img/54b594caaf7430c479dc1b5dd490a4e6_320_0.png)

```cpp
void f();
int main()
{
    f();
    return 0;
}
```

代码片段来自 Static/FirstFile.cpp

请注意，此文件为 f() 提供了原型，但未显示定义。

以下是 AnotherFile.cpp：

![](img/54b594caaf7430c479dc1b5dd490a4e6_320_1.png)

```cpp
#include <iostream>
using namespace std;
void f();
void f()
{
    cout << "f\n";
}
```

代码片段来自 Static/AnotherFile.cpp

此文件同时为 f() 提供了原型和定义。请注意，在两个不同的文件中为同一函数编写原型是合法的。如果你将原型放在一个头文件中并在每个源文件中 #include 它，预处理器就会为你做这件事。使用头文件的原因是更容易维护（并保持同步）原型的一份副本。不过，对于本示例，我们不使用头文件。

这些源文件均可无错误编译，程序也能正确链接：因为 f() 具有外部链接，main() 可以从不同文件中调用它。

不过，假设你在 AnotherFile.cpp 中将 static 应用于 f() 的原型。请注意，你不需要在 f() 的定义前重复 static 关键字。只要它位于函数名首次出现之前，就无需重复。

![](img/54b594caaf7430c479dc1b5dd490a4e6_320_2.png)

```cpp
#include <iostream>
using namespace std;
static void f();
void f()
{
    cout << "f\n";
}
```

代码片段来自 Static/AnotherFile.cpp

现在，每个源文件均可无错误编译，但链接步骤会失败，因为 f() 具有内部（静态）链接，导致其从 FirstFile.cpp 不可用。当静态方法在源文件中被定义但未使用时，某些编译器会发出警告（暗示它们不应该是 static，因为它们可能在其他地方被使用）。

现在你已经了解了这种 `static` 用法的所有内容，很高兴地告诉你，C++ 委员会终于意识到 `static` 过于重载，并弃用了关键字的这种特定用法。这意味着它目前仍是标准的一部分，但未来不保证继续存在。不过，大量旧版 C++ 代码仍以这种方式使用 `static`。

受支持的替代方案是使用 *匿名命名空间* 来实现相同效果。不要将变量或函数标记为 `static`，而是像这样将其包装在未命名的命名空间中：

![](img/54b594caaf7430c479dc1b5dd490a4e6_321_0.png)

```cpp
#include <iostream>
using namespace std;
namespace {
void f(){
    cout << "\n";
}
}
```

代码片段来自 AnonymousNamespaces/AnotherFile.cpp

匿名命名空间中的实体可以在同一源文件的声明之后的任何位置访问，但不能从其他源文件访问。这些语义与使用 `static` 关键字获得的语义相同。

## extern 关键字

相关关键字 `extern` 看起来应该是 `static` 的反义词，为其前面的名称指定外部链接。在某些情况下可以这样使用。例如，`const` 和 `typedef` 默认具有内部链接。你可以使用 `extern` 为它们赋予外部链接。

不过，`extern` 有一些复杂之处。当你将名称指定为 `extern` 时，编译器将其视为声明而非定义。对于变量，这意味着编译器不会为变量分配空间。你必须为变量提供一条不带 `extern` 关键字的单独定义行。例如：

![](img/54b594caaf7430c479dc1b5dd490a4e6_321_1.png)

```cpp
extern int x;
int x = 3;
```

代码片段来自 Extern/AnotherFile.cpp

或者，你可以在 `extern` 行中初始化 `x`，这样它就同时充当声明和定义：

![](img/54b594caaf7430c479dc1b5dd490a4e6_321_2.png)

```cpp
extern int x = 3;
```

代码片段来自 Extern/AnotherFile.cpp

此文件中的 extern 并不十分有用，因为 x 默认就具有外部链接。extern 的真正用途是当你想要从另一个源文件使用 x 时：

```cpp
#include <iostream>
using namespace std;
extern int x;
int main()
{
    cout << x << endl;
}
```

代码片段来自 ExternFirstFile.cpp

这里 FirstFile.cpp 使用 extern 声明以便能够使用 x。编译器需要 x 的声明才能在 main() 中使用它。不过，如果你在没有 extern 关键字的情况下声明 x，编译器会认为它是定义并为 x 分配空间，导致链接步骤失败（因为全局作用域中现在有两个 x 变量）。使用 extern，你可以使变量可从多个源文件全局访问。

不过，我们根本不建议使用全局变量。它们令人困惑且容易出错，尤其是在大型程序中。为了实现类似功能，你应该使用静态类成员和方法。

### 函数中的静态变量

C++ 中 static 关键字的最后一种用法是创建局部变量，这些变量在离开和进入其作用域之间保留其值。函数内的静态变量就像一个只能从该函数访问的全局变量。静态变量的一种常见用途是“记住”某个函数是否已执行特定初始化。例如，采用这种技术的代码可能如下所示：

```cpp
void performTask()
{
    static bool inited = false;
    if (!inited)
    {
        cout << "Initing\n";
        // Perform initialization.
        inited = true;
    }
    // Perform the desired task.
}
```

代码片段来自 StaticStaticsInFunctions.cpp

不过，静态变量令人困惑，通常有更好的方式来组织代码，以便避免使用它们。在这种情况下，你可能希望编写一个类，其构造函数执行所需的初始化。

> 避免使用独立的静态变量。改在对象内部维护状态。

