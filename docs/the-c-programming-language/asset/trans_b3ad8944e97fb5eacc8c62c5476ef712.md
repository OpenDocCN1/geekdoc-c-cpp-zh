
预定义宏名 __cplusplus（§12.6.2）用于确保当文件用作 C 头文件时，C++ 构造会被编辑掉。

名称声明可以出现在链接块中：

```cpp
extern "C" {    // any declaration here, for example:
    int g1;       // definition
    extern int g2; // declaration, not definition
}
```

特别地，变量的作用域和存储类（§6.3.4，§6.4.2）不受影响，因此 g1 仍然是全局变量——并且仍然是被定义而不仅仅是声明。要声明但不定义一个变量，你必须直接在声明中应用关键字 extern。例如：

```cpp
extern "C" int g3;    // declaration, not definition
extern "C" { int g4; } // definition
```

乍一看，这似乎很奇怪。然而，这只是给 extern 声明添加 "C" 时保持其含义不变，以及将一个文件包含在链接块中时保持该文件含义不变的简单结果。

具有 C 链接的名称可以在命名空间中声明。命名空间会影响该名称在 C++ 程序中的访问方式，但不会影响链接器看到它的方式。std 中的 printf() 是一个典型示例：

```cpp
#include <cstdio>

void f()
{
    std::printf("Hello, ");    // OK
    printf("world\n");         // error: no global printf()
}
```

即使以 std::printf 调用，它仍然是原来那个 C 的 printf()（§43.3）。

注意，这允许我们将具有 C 链接的库包含到我们选择的命名空间中，而不是污染全局命名空间。遗憾的是，对于在全局命名空间中定义具有 C++ 链接的函数的头文件，我们无法获得同样的灵活性。原因是，C++ 实体的链接必须考虑命名空间，以便生成的目标文件能够反映命名空间的使用或未使用情况。

### 15.2.6 链接与函数指针

当在一个程序中混合 C 和 C++ 代码片段时，我们有时希望将用其中一种语言定义的函数指针传递给用另一种语言定义的函数。如果这两种语言的实现共享链接约定和函数调用机制，那么这种函数指针的传递是微不足道的。然而，通常不能假定存在这样的共性，因此必须小心确保函数以其期望的方式被调用。

当为声明指定链接时，所指定的链接适用于该声明引入的所有函数类型、函数名和变量名。这使得各种奇怪——偶尔也是必要——的链接组合成为可能。例如：

```cpp
typedef int (*FT)(const void*, const void*);        // FT has C++ linkage

extern "C" {
    typedef int (*CFT)(const void*, const void*);    // CFT has C linkage
    void qsort(void* p, size_t n, size_t sz, CFT cmp); // cmp has C linkage
}

void isort(void* p, size_t n, size_t sz, FT cmp);    // cmp has C++ linkage
void isort(void* p, size_t n, size_t sz, CFT cmp);   // cmp has C linkage
extern "C" void yisort(void* p, size_t n, size_t sz, FT cmp); // cmp has C++ linkage

int compare(const void*, const void*);               // compare() has C++ linkage
extern "C" int cmp(const void*, const void*);        // cmp() has C linkage

void f(char* v, int sz)
{
    qsort(v,sz,1,&compare); // error
    qsort(v,sz,1,&cmp);     // OK

    isort(v,sz,1,&compare); // OK
    isort(v,sz,1,&cmp);     // error
}
```

在 C 和 C++ 使用相同调用约定的实现中，可能会将标记为*错误*的声明作为语言扩展接受。然而，即使对于兼容的 C 和 C++ 实现，`std::function`（§33.5.3）或带任何形式捕获的 lambda（§11.4.3）也无法跨越语言障碍。

## 15.3 使用头文件

为了说明头文件的使用，我给出几种表达计算器程序物理结构（§10.2，§14.3.1）的替代方式。

### 15.3.1 单头文件组织

将程序划分为多个文件的问题的最简单解决方案是，将定义放在适当数量的 `.cpp` 文件中，并将它们协作所需的类型、函数、类等声明放在单个 `.h` 文件中，每个 `.cpp` 文件都会 `#includes` 该文件。这是我自己使用的简单程序最初会采用的组织方式；如果发现需要更复杂的东西，我稍后会重新组织。

对于计算器程序，我们可能使用五个 `.cpp` 文件——`lexer.cpp`、`parser.cpp`、`table.cpp`、`error.cpp` 和 `main.cpp`——来保存函数和数据定义。头文件 `dc.h` 保存了在多个 `.cpp` 文件中使用到的每个名称的声明：

```cpp
// dc.h:

#include <map>
#include <string>
#include <iostream>

namespace Parser {
    double expr(bool);
    double term(bool);
    double prim(bool);
}

namespace Lexer {
    enum class Kind : char {
        name, number, end,
        plus='+', minus='-', mul='*', div='/', print=';', assign='=', lps='(', rp=')'
    };

    struct Token {
        Kind kind;
        string string_value;
        double number_value;
    };

    class Token_stream {
    public:
        Token_stream(istream& s) : ip(&s), owns(false), ct{Kind::end} { }
        Token_stream(istream* p) : ip(p), owns(true), ct{Kind::end} { }

        ~Token_stream() { close(); }

        Token get();              // read and return next token
        Token& current();         // most recently read token

        void set_input(istream& s) { close(); ip = &s; owns=false; }
        void set_input(istream* p) { close(); ip = p; owns = true; }
    private:
        void close() { if (owns) delete ip; }

        istream* ip;              // pointer to an input stream
        bool owns;                // does the Token_stream own the istream?
        Token ct {Kind::end};     // current_token
    };

    extern Token_stream ts;
}
```

```cpp
namespace Table {
extern map<string,double> table;
}

namespace Error {
extern int no_of_errors;
double error(const string& s);
}

namespace Driver {
void calculate();
}
```

每个变量声明都使用关键字 `extern`，以确保我们在各个 `.cpp` 文件中 `#include` `dc.h` 时不会出现多重定义。相应的定义位于适当的 `.cpp` 文件中。

我根据 `dc.h` 中的声明需要添加了标准库头文件，但没有添加仅为某个单独的 `.cpp` 文件方便而需要的声明（例如 `using`-声明）。

省略实际代码，`lexer.cpp` 将如下所示：

```cpp
// lexer.cpp:

#include "dc.h"
#include <cctype>
#include <iostream>      // redundant in dc.h

Lexer::Token_stream ts;

Lexer::Token Lexer::Token_stream::get() { /* ... */ }
Lexer::Token& Lexer::Token_stream::current() { /* ... */ }
```

我使用显式限定 `Lexer::` 来给出定义，而不是简单地将它们全部包含在

```cpp
namespace Lexer { /* ... */ }
```

这避免了意外向 `Lexer` 添加新成员的可能性。另一方面，如果我想向 `Lexer` 添加不属于其接口的成员，我就必须重新打开命名空间（§14.2.5）。

以这种方式使用头文件可确保头文件中的每个声明在某个时刻都会被包含在其定义所在的文件中。例如，编译 `lexer.cpp` 时，编译器将看到：

```cpp
namespace Lexer { // from dc.h
// ...
class Token_stream {
public:
    Token get();
// ...
};
}
```

```cpp
// ...
Lexer::Token Lexer::Token_stream::get() { /* ... */ }
```

这确保编译器将检测为某个名称指定的类型中的任何不一致。例如，如果 get() 被声明为返回 Token，但被定义为返回 int，那么 lexer.cpp 的编译将因类型不匹配错误而失败。如果缺少定义，链接器将捕获该问题。如果缺少声明，一些 `.cpp` 文件将无法编译。

文件 parser.cpp 将如下所示：

```cpp
// parser.cpp:

#include "dc.h"

double Parser::prim(bool get) { /* ... */ }
double Parser::term(bool get) { /* ... */ }
double Parser::expr(bool get) { /* ... */ }
```

文件 table.cpp 将如下所示：

```cpp
// table.cpp:

#include "dc.h"

std::map<std::string,double> Table::table;
```

符号表是一个标准库 map。

文件 error.cpp 变为：

```cpp
// error.cpp:

#include "dc.h"
// any more #includes or declarations

int Error::no_of_errors;
double Error::error(const string& s) { /* ... */ }
```

最后，文件 main.cpp 将如下所示：

```cpp
// main.cpp:

#include "dc.h"
#include <sstream>
#include <iostream>    // redundant in dc.h

void Driver::calculate() { /* ... */ }

int main(int argc, char* argv[]) { /* ... */ }
```

为了被识别为程序的 main()，main() 必须是全局函数（§2.2.1，§15.4），因此这里不使用命名空间。
