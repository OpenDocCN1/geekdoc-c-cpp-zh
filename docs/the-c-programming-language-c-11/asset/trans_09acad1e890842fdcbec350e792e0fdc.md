

void Parser::logical(bool); // error: no logical() in Parser
double Parser::term(bool); // error: no term() in Parser (misspelling)
double Parser::prim(int); // error: Parser::prim() takes a bool argument (wrong type)

命名空间是一个作用域。常用的作用域规则适用于命名空间。因此，“命名空间”是一个非常基础且相对简单的概念。程序越大，命名空间越有助于表达其各部分的逻辑分离。全局作用域是一个命名空间，可以使用 :: 显式引用。例如：

```
int f(); // global function

int g()
{
    int f; // local variable; hides the global function
    f(); // error: we can’t call an int
    ::f(); // OK: call the global function
}
```

类是命名空间（§16.2）。

## 14.2.2 using-声明

当一个名称在其命名空间之外频繁使用时，反复用其命名空间名进行限定会很麻烦。请看：

```
#include<string>
#include<vector>
#include<sstream>

std::vector<std::string> split(const std::string& s)
// split s into its whitespace-separated substrings
{
    std::vector<std::string> res;
    std::istringstream iss(s);
    for (std::string buf; iss>>buf;)
        res.push_back(buf);
    return res;
}
```

反复限定 std 既乏味又分散注意力。特别是，在这个小示例中，我们重复了四次 std::string。为了缓解这一问题，我们可以使用 using-声明，表明在此代码中 string 表示 std::string：

```
using std::string; // use “string” to mean “std::string”

std::vector<string> split(const string& s)
// split s into its whitespace-separated substrings
{
    std::vector<string> res;
    std::istringstream iss(s);
    for (string buf; iss>>buf;)
        res.push_back(buf);
    return res;
}
```

using-声明将一个同义词引入作用域。通常，最好将局部同义词保持在尽可能局部的范围内，以避免混淆。

当用于重载名称时，using-声明适用于所有重载版本。例如：

```
namespace N {
    void f(int);
    void f(string);
}
```

```
void g()
{
    using N::f;
    f(789); // N::f(int)
    f("Bruce"); // N::f(string)
}
```

关于在类层次结构中使用 using-声明，参见 §20.3.5。

## 14.2.3 using-指令

在 split() 示例（§14.2.2）中，为 std::string 引入同义词后，我们仍剩下三次 std 的使用。通常，我们希望不加限定地使用命名空间中的每个名称。可以为命名空间中的每个名称提供一个 using-声明来实现，但这很乏味，并且每次向命名空间添加或删除名称时都需要额外工作。或者，我们可以使用 using-指令，请求命名空间中的每个名称在我们的作用域中都可不加限定地访问。例如：

```
using namespace std; // make every name from std accessible
```

```
vector<string> split(const string& s)
// split s into its whitespace-separated substrings
{
    vector<string> res;
    istringstream iss(s);
    for (string buf; iss>>buf;)
        res.push_back(buf);
    return res;
}
```

using-指令使命名空间中的名称几乎就像在其命名空间之外声明一样可用（另见 §14.4）。使用 using-指令使频繁使用且广为人知的库中的名称可不加限定地使用，是简化代码的流行技术。本书访问标准库设施时使用的就是这种技术。标准库设施定义在命名空间 std 中。

在函数内，using-指令可以安全地用作记号上的便利，但对全局 using-指令应谨慎使用，因为滥用可能导致命名空间最初引入的目的就是要避免的名称冲突。例如：

```
namespace Graph_lib {
    class Shape { ... };
    class Line : Shape { ... };
    class Poly_line: Shape { ... }; // connected sequence of lines
    class Text : Shape { ... }; // text label

    Shape operator+(const Shape&, const Shape&); // compose
    Graph_reader open(const char*); // open file of Shapes
}
```

```
namespace Text_lib {
    class Glyph { ... };
    class Word { ... }; // sequence of Glyphs
    class Line { ... }; // sequence of Words
    class Text : Shape { ... }; // sequence of Lines

    File* open(const char*); // open text file
    Word operator+(const Line&, const Line&); // concatenate
}
```

```
using namespace Graph_lib;
using namespace Text_lib;
Glyph g1; // Text_lib::Glyph
vector<Shape*> vs; // Graph_lib::Shape
```

到目前为止，一切都好。特别是，我们可以使用不冲突的名称，例如 Glyph 和 Shape。但是，一旦我们使用其中一个冲突的名称，名称冲突就会立即发生——就像没有使用命名空间一样。例如：

```
Text txt; // error: ambiguous
File* fp = open("my_precious_data"); // error: ambiguous
```

因此，我们必须谨慎在全局作用域中使用 using-指令。特别是，除非在非常特殊的情况下（例如，为了帮助过渡），否则不要在头文件的全局作用域中放置 using-指令，因为你永远不知道头文件会被 #include 到哪里。

## 14.2.4 参数相关查找

接受用户定义类型 X 参数的函数通常与 X 定义在同一个命名空间中。因此，如果函数在其使用上下文中找不到，我们会在其参数的命名空间中查找。例如：

```
namespace Chrono {
    class Date { /* ... */ };
    bool operator==(const Date&, const std::string&);
    std::string format(const Date&); // make string representation
    // ...
}
void f(Chrono::Date d, int i)
{
    std::string s = format(d); // Chrono::format()
    std::string t = format(i); // error: no format() in scope
}
```

这种查找规则（称为参数相关查找，或简称 ADL）与使用显式限定相比，为程序员节省了大量输入，但它不会像 using-指令（§14.2.3）那样污染命名空间。它对于操作符操作数（§18.2.5）和模板参数（§26.3.5）尤其有用，因为在这些情况下显式限定可能非常麻烦。

请注意，命名空间本身需要在作用域中，并且函数必须在被找到和使用之前声明。

自然地，一个函数可以接受来自多个命名空间的参数。例如：

```
void f(Chrono::Date d, std::string s)
{
    if (d == s) {
        ...
    } else if (d == "August 4, 1914") {
        ...
    }
}
```

在这种情况下，我们在调用作用域中（一如既往）以及每个参数的命名空间中（包括每个参数的类和基类）查找函数，并对找到的所有函数进行通常的重载决议（§12.3）。特别是，对于调用 d==s，我们在 f() 周围的作用域、std 命名空间（其中为 string 定义了 ==）以及 Chrono 命名空间中查找 operator==。存在 std::operator=()，但它不接受 Date 参数，因此我们使用 Chrono::operator==()，它接受。另见 §18.2.5。

当类成员调用一个命名函数时，同一类及其基类的其他成员优先于根据参数类型可能找到的函数（操作符遵循不同的规则；§18.2.1, §18.2.5）。例如：

```
namespace N {
    struct S { int i; };
    void f(S&);
    void g(S);
    void h(int);
}
```

```
struct Base {
    void f(N::S);
};

struct D : Base {
    void mf();
    void g(N::S x)
    {
        f(x); // call Base::f
        mf(x); // D::mf()
        h(x); // error: no h(int) available
    }
};
```

在标准中，参数相关查找的规则是用 *关联命名空间*（§6.3.4.2）的术语来表述的。基本上：

- 如果参数是类成员，关联命名空间是类本身（包括其基类）和类的封闭命名空间。
- 如果参数是命名空间的成员，关联命名空间是封闭命名空间。
- 如果参数是内置类型，则没有关联命名空间。

参数相关查找可以节省大量乏味且分散注意力的输入，但偶尔会产生令人惊讶的结果。例如，查找函数 f() 的声明时，并不优先选择 f() 被调用所在 *命名空间* 中的函数（就像它对 f() 被调用所在类中的函数所做的那样）：

```
namespace N {
    template<class T>
    void f(T, int); // N::f()
    class X { };
}
namespace N2 {
    N::X x;
    void f(N::X, unsigned);
    void g()
    {
        f(x,1); // calls N::f(N::X,int)
    }
}
```

选择 N2::f() 可能看起来显而易见，但事实并非如此。会应用重载决议并找到最佳匹配：N::f() 是 f(x,1) 的最佳匹配，因为 1 是 int 而不是 unsigned。反之，也有示例表明选择了调用者命名空间中的函数，但程序员期望使用已知命名空间中的更好函数（例如，来自 <std> 的标准库函数）。这可能非常令人困惑。另见 §26.3.6。

