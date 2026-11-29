

“非常小”仍然意味着大量代码。因此，有一种在两种版本之间进行选择的方法，它简单而明确地保证用户看到的恰好是某一个特定版本。这称为内联命名空间（inline namespace）：

```cpp
namespace Popular {
inline namespace V3_2 { // V3_2 provides the default meaning of Popular
double f(double);
int f(int);
template<class T>
class C { /* ... */ };
}
}
```

## 14.4.6 版本管理

```cpp
namespace V3_0 {
// ...
}
```

```cpp
namespace V2_4_2 {
double f(double);
template<class T>
class C { /* ... */ };
}
```

这里，Popular 包含三个子命名空间，每个都定义了一个版本。inline 指定 V3_2 是 Popular 的默认含义。于是我们可以这样写：

```cpp
using namespace Popular;
void f()
{
f(1); // Popular::V3_2::f(int)
V3_0::f(1); // Popular::V3_0::f(double)
V2_4_2::f(1); // Popular::V2_4_2::f(double)
}
```

```cpp
template<class T>
Popular::C<T*> { /* ... */ };
```

这种内联命名空间的方案具有侵入性；也就是说，要改变哪个版本（子命名空间）是默认的，就必须修改头文件的源代码。此外，如果天真地采用这种方式来处理版本管理，就会涉及大量的复制（各版本中的公共代码）。不过，可以通过 #include 的技巧把这类复制降到最低。例如：

```cpp
// file V3_common:
// ... lots of declarations ...
// file V3_2:
namespace V3_2 { // V3_2 provides the default meaning of Popular
double f(double);
int f(int);
template<class T>
class C { /* ... */ };
#include "V3_common"
}

// file V3_0.h:
namespace V3_0 {
#include "V3_common"
}

// file Popular.h:
namespace Popular {
inline
#include "V3_2.h"
#include "V3_0.h"
#include "V2_4_2.h"
}
```

除非确实必要，否则我不建议这样错综复杂地使用头文件。上面的例子反复违反了“不要包含到非局部作用域”以及“不要让语法结构跨越文件边界”（这里使用了 inline）的规则；参见 §15.2.2。遗憾的是，我见过更糟的。

在大多数情况下，我们可以用侵入性更小的手段来实现版本管理。我能想到的、完全无法用其他手段实现的唯一例子，是使用命名空间名显式地特化模板（例如 Popular::C<T*>）。然而，在许多重要的场合，“大多数情况下”并不够好。而且，基于其他技术组合而成的方案，其“完全正确”这一点也不那么显而易见。

## 14.4.7 嵌套命名空间

命名空间的一个明显用途，是把一整套声明和定义包装在一个独立的命名空间中：

```cpp
namespace X {
// ... all my declarations ...
}
```

一般来说，声明列表中会包含命名空间。因此，允许嵌套命名空间。

允许这样做既有实用方面的原因，也有一个简单的理由：除非有强有力的理由不这样做，否则各种结构就应当能够嵌套。例如：

```cpp
void h();
namespace X {
void g();
// ...
namespace Y {
void f();
void ff();
// ...
}
}
```

通常的作用域与限定规则同样适用：

```cpp
void X::Y::ff()
{
f(); g(); h();
}
```

```cpp
void X::g()
{
f(); // error : no f() in X
Y::f(); // OK
}
```

```cpp
void h()
{
f(); // error : no global f()
Y::f(); // error : no global Y
X::f(); // error : no f() in X
X::Y::f(); // OK
}
```

标准库中嵌套命名空间的例子，参见 chrono（§35.2）和 rel_ops（§35.5.3）。

## 14.4.8 无名命名空间

有时，把一组声明包装在命名空间中，仅仅是为了防止名字冲突的可能性。也就是说，其目的是保持代码的局部性，而不是向用户提供一个接口。例如：

```cpp
#include "header.h"
namespace Mine {
int a;
void f() { /* ... */ }
int g() { /* ... */ }
}
```

既然我们不希望 Mine 这个名字在局部上下文之外为人所知，那么去发明一个多余的、可能与别人的名字意外冲突的全局名字，就纯粹是一种麻烦。在这种情况下，我们可以干脆让命名空间没有名字：

```cpp
#include "header.h"
namespace {
int a;
void f() { /* ... */ }
int g() { /* ... */ }
}
```

显然，必须有一种从无名命名空间外部访问其成员的方式。因此，无名命名空间隐含了一个 using 指令（using-directive）。

前面的声明等价于

```cpp
namespace $$$ {
int a;
void f() { /* ... */ }
int g() { /* ... */ }
}
using namespace $$$;
```

其中 $$$ 是在该命名空间所定义的作用域内唯一的某个名字。特别地，不同翻译单元中的无名命名空间是不同的。正如所期望的那样，无法从另一个翻译单元中命名无名命名空间的成员。

## 14.4.9 C 头文件

来看那个经典的第一个 C 程序：

```cpp
#include <stdio.h>
int main()
{
printf("Hello, world!\n");
}
```

破坏这个程序可不是个好主意。把标准库当作特例处理也不是个好主意。因此，关于命名空间的语言规则被设计成：把一个没有使用命名空间编写的程序改造成一个使用命名空间、结构更明确的形式，相对容易做到。事实上，计算器程序（§10.2）就是这样的例子。

在命名空间中提供标准 C I/O 设施的一种办法，是把 C 头文件 stdio.h 中的声明放进命名空间 std：

```cpp
// cstdio:
namespace std {
int printf(const char* ... );
// ...
}
```

有了这个 <cstdio>，我们可以通过添加一个 using 指令来提供向后兼容：

```cpp
// stdio.h:
#include <cstdio>
using namespace std;
```

这个 <stdio.h> 使 Hello, world! 程序能够编译。遗憾的是，该 using 指令使命名空间 std 中的每一个名字在全局命名空间中都可访问。例如：

```cpp
#include <vector> // carefully avoids polluting the global namespace
vector v1;
```

```cpp
// error : no “vector” in global scope
```

```cpp
#include <stdio.h> // contains a “using namespace std;”
```

```cpp
vector v2;
```

```cpp
// oops: this now works
```

因此，标准要求 <stdio.h> 只把 <cstdio> 中的名字引入全局作用域。这可以通过为 <cstdio> 中的每个声明提供一个 using 声明（using-declaration）来实现：

```cpp
// stdio.h:
#include <cstdio>
using std::printf;
// ...
```

另一个好处是，针对 printf() 的 using 声明可以防止用户（有意或无意地）在全局作用域中定义一个非标准的 printf()。我认为非局部的 using 指令主要是一种过渡工具。我也把它们用于必不可少的基础库，比如 ISO C++ 标准库（std）。大多数引用其他命名空间中名字的代码，都可以用显式限定和 using 声明表达得更清楚。

命名空间与链接（linkage）之间的关系在 §15.2.5 中描述。

## 14.5 建议

-   [1] 使用命名空间来表达逻辑结构；§14.3.1。
-   [2] 除 main() 之外，把每个非局部名字都放进某个命名空间；§14.3.1。
-   [3] 设计命名空间时要做到：你能方便地使用它，而不会意外获得对无关命名空间的访问；§14.3.3。
-   [4] 避免给命名空间起很短的名字；§14.4.2。
-   [5] 必要时，使用命名空间别名来缩短过长的命名空间名；§14.4.2。
-   [6] 避免给你的命名空间的使用者带来沉重的书写负担；§14.2.2、§14.2.3。
-   [7] 为接口和实现使用不同的命名空间；§14.3.3。
-   [8] 定义命名空间成员时使用 Namespace::member 记法；§14.4。
-   [9] 使用内联命名空间来支持版本管理；§14.4.6。
-   [10] 在过渡阶段、为基础库（如 std）或在局部作用域内使用 using 指令；§14.4.9。
-   [11] 不要在头文件中放置 using 指令；§14.2.3。

本页有意留空

## 15 源文件与程序

> 形式必须服从功能。
> - 勒·柯布西耶

-   .
-   分离编译
-   .
-   链接
-   文件局部名字；头文件；单一定义规则；标准库头文件；与非 C++ 代码的链接；链接与函数指针
-   .

