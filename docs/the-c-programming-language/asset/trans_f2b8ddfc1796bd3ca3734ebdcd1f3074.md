

```cpp
// new user.c:

#include "A.h"
#include "B.h"

using namespace A;
using namespace B;

void g()
{
    f("a");        // calls the f() from B.h
}
```

如果我们想让 user.c 完全保持不变，就会把 using 指令放在头文件中。然而，通常最好避免在头文件中使用 using 指令，因为把它们放在那里会大大增加名称冲突的机会。

这条重载规则也为扩展库提供了一种机制。例如，人们常常疑惑，为什么使用标准库算法操作容器时必须显式指定一个序列。例如：

```cpp
sort(v.begin(), v.end());
```

为什么不写成：

```cpp
sort(v);
```

原因是通用性的需要（§32.2），但操作容器是迄今为止最常见的情况。我们可以这样适应这种情况：

```cpp
#include <algorithm>

namespace Estd {
    using namespace std;
    template<class C>
        void sort(C& c) { std::sort(c.begin(),c.end()); }
    template<class C, class P>
        void sort(C& c, P p) { std::sort(c.begin(),c.end(),p); }
}
```

Estd（我的“扩展 std”）提供了人们经常想要的 sort() 的容器版本。它们当然是通过 <algorithm> 中的 std::sort 实现的。我们可以这样使用它：

```cpp
using namespace Estd;

template<class T>
void print(const vector<T>& v)
{
    for (auto& x : v)
        cout << x << ' ';
    cout << '\n';
}

void f()
{
    std::vector<int> v {7, 3, 9, 4, 0, 1};

    sort(v);
    print(v);
    sort(v,[](int x, int y) { return x>y; });
    print(v);
    sort(v.begin(),v.end());
    print(v);
    sort(v.begin(),v.end(),[](int x, int y) { return x>y; });
    print(v);
}
```

命名空间查找规则和模板的重载规则确保我们找到并调用正确的 `sort()` 变体，并得到预期的输出：

```text
0 1 3 4 7 9
9 7 4 3 1 0
0 1 3 4 7 9
9 7 4 3 1 0
```

如果我们从 Estd 中移除 `using namespace std;`，这个示例仍然有效，因为 `std` 的 `sort()` 会通过参数依赖查找（§14.2.4）找到。然而，这样一来，我们就无法为定义在 `std` 之外的我们自己的容器找到标准的 `sort()`。

### 14.4.6 版本管理

对许多类型的接口来说，最严峻的考验是应对一系列新发布（版本）。考虑一个广泛使用的接口，比如一个 ISO C++ 标准头文件。一段时间后，定义了一个新版本，比如 C++98 头文件的 C++11 版本。函数可能被添加，类可能被重命名，专有的扩展（它们本不该存在）可能被移除，类型可能被更改，模板可能被修改。为了让实现者的生活“有趣”，有数亿行代码“在外面”使用旧头文件，而新版本的实现者永远无法看到或修改它们。不用说，破坏这样的代码会引发愤怒的吼叫，缺少一个更新更好的版本也同样如此。到目前为止描述的命名空间设施可以用于处理这个问题，只有非常小的例外，但当涉及大量代码时，“非常小”仍然意味着很多代码。因此，有一种在两个版本之间进行选择的方法，它简单而明显地保证用户只看到某一个特定版本。这称为*内联命名空间*：

```cpp
namespace Popular {

    inline namespace V3_2 { // V3_2 provides the default meaning of Popular
        double f(double);
        int f(int);
        template<class T>
            class C { /* ... */ };
    }
}

namespace V3_0 {
    // ...
}
namespace V2_4_2 {
    double f(double);
    template<class T>
    class C { /* ... */ };
}
```

这里，`Popular` 包含三个子命名空间，每个都定义一个版本。`inline` 指定 `V3_2` 是 `Popular` 的默认含义。因此我们可以写：

```cpp
using namespace Popular;

void f()
{
    f(1);            // Popular::V3_2::f(int)
    V3_0::f(1);     // Popular::V3_0::f(double)
    V2_4_2::f(1);   // Popular::V2_4_2::f(double)
}
```

```cpp
template<class T>
Popular::C<T> c { /* ... */ };
```

这种 `inline namespace` 解决方案是侵入式的；也就是说，要更改哪个版本（子命名空间）是默认版本，需要修改头文件源代码。此外，天真地使用这种处理版本管理的方式会涉及大量复制（不同版本中的公共代码）。不过，可以使用 `#include` 技巧将这种复制降到最低。例如：

```cpp
// file V3_common:
// ... lots of declarations ...

// file V3_2:
namespace V3_2 {  // V3_2 provides the default meaning of Popular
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
```

```cpp
// file Popular.h:
    namespace Popular {
    inline
        #include "V3_2.h"
        #include "V3_0.h"
        #include "V2_4_2.h"
    }
```

除非确实必要，否则我不建议这样复杂地使用头文件。上面的示例反复违反了不得将内容包含到非局部作用域的规则，以及不得让语法构造跨越文件边界的规则（这里使用了 inline）；参见 §15.2.2。遗憾的是，我见过更糟的。

在大多数情况下，我们可以通过侵入性较小的方式实现版本管理。我能想到的完全无法用其他方法实现的唯一例子，是使用命名空间名显式特化模板（例如 Popular::C<T>）。然而，在许多重要情况下，“大多数情况下”还不够好。此外，基于其他技术组合的方案也不那么明显地完全正确。

### 14.4.7 嵌套命名空间

命名空间的一个明显用途是将一整套声明和定义包装在一个单独的命名空间中：

```cpp
namespace X {
    // ... all my declarations ...
}
```

一般来说，声明列表会包含命名空间。因此，允许嵌套命名空间。这样做是出于实际原因，也是出于一个简单的理由：除非有强有力的理由不这样做，否则构造应当可以嵌套。例如：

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

通常的作用域和限定规则适用：

```cpp
void X::Y::ff()
{
    f(); g(); h();
}

void X::g()
{
  f();         // error: no f() in X
  Y::f();      // OK
}

void h()
{
  f();         // error: no global f()
  Y::f();      // error: no global Y
  X::f();      // error: no f() in X
  X::Y::f();   // OK
}
```

标准库中嵌套命名空间的示例，参见 **chrono**（§35.2）和 **rel_ops**（§35.5.3）。

### 14.4.8 未命名命名空间

有时，将一组声明包装在命名空间中只是为了防止名称冲突的可能性，这是有用的。也就是说，目的是保持代码的局部性，而不是向用户呈现接口。例如：

```cpp
#include "header.h"
namespace Mine {
  int a;
  void f() { /* ... */}
  int g() { /* ... */}
}
```

由于我们不想让名称 **Mine** 在局部上下文之外被知道，因此发明一个冗余的全局名称（它可能意外地与别人的名称冲突）就成了一件麻烦事。在这种情况下，我们可以直接让命名空间没有名字：

```cpp
#include "header.h"
namespace {
  int a;
  void f() { /* ... */}
  int g() { /* ... */}
}
```

显然，必须有某种方法从未命名命名空间外部访问未命名命名空间的成员。因此，未命名命名空间有一个隐含的 **using** 指令。前面的声明等价于

```cpp
namespace $$$ {
  int a;
  void f() { /* ... */}
  int g() { /* ... */}
}
using namespace $$$;
```

其中 `$$$` 是某个在该命名空间所定义的作用域中唯一的名称。特别地，不同翻译单元中的未命名命名空间是不同的。正如所愿，无法从另一个翻译单元中命名未命名命名空间的成员。

### 14.4.9 C 头文件

考虑经典的第一个 C 程序：

```cpp
#include <stdio.h>

int main()
{
    printf("Hello, world!\n");
}
```

破坏这个程序不是个好主意。将标准库作为特例也不是个好主意。因此，命名空间的语言规则旨在使将不使用命名空间编写的程序转换为使用命名空间的更明确结构化的程序相对容易。事实上，计算器程序（§10.2）就是这样一个例子。

在命名空间中提供标准 C I/O 设施的一种方法是，将 C 头文件 `stdio.h` 中的声明放入命名空间 `std` 中：

```cpp
// cstdio:

namespace std {
    int printf(const char* ... );
    // ...
}
```

给定这个 `<cstdio>`，我们可以通过添加 `using` 指令来提供向后兼容性：

```cpp
// stdio.h:

#include<cstdio>
using namespace std;
```

这个 `<stdio.h>` 使 `Hello, world!` 程序能够编译。不幸的是，`using` 指令使命名空间 `std` 中的每个名称都可以在全局命名空间中访问。例如：

```cpp
#include<vector>        // carefully avoids polluting the global namespace
vector v1;              // error: no "vector" in global scope
#include<stdio.h>       // contains a "using namespace std;"
vector v2;              // oops: this now works
```

因此，标准要求 `<stdio.h>` 只将 `<cstdio>` 中的名称放入全局作用域。这可以通过为 `<cstdio>` 中的每个声明提供一个 `using` 声明来实现：

```cpp
// stdio.h:

#include<cstdio>
using std::printf;
// ...
```

