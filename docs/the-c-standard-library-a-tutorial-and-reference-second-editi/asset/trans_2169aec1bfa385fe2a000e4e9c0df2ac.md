

```cpp
// util/pair.cpp
#include <iostream>
#include <utility>
#include <tuple>
using namespace std;

class Foo {
public:
    Foo (tuple<int, float>) {
        cout << "Foo::Foo(tuple)" << endl;
    }
    template <typename... Args>
    Foo (Args... args) {
        cout << "Foo::Foo(args...)" << endl;
    }
};

int main()
{
    // create tuple t:
    tuple<int, float> t(1, 2.22);

    // pass the tuple as a whole to the constructor of Foo:
    pair<int, Foo> p1 (42, t);

    // pass the elements of the tuple to the constructor of Foo:
    pair<int, Foo> p2 (piecewise_construct, make_tuple(42), t);
}
```

程序的输出如下：

Foo::Foo(tuple)
Foo::Foo(args...)

只有当 `std::piecewise_construct` 作为第一个参数传递时，类 `Foo` 才会被迫使用一个接受 `tuple` 元素（一个 `int` 和一个 `float`）而非整个 `tuple` 的构造函数。这意味着在本例中，将调用 `Foo` 的可变参数构造函数。如果提供了，将调用构造函数 `Foo::Foo(int, float)`。

由此可见，要强制这种行为，两个参数都必须是 `tuple`。因此，第一个参数 `42` 被显式转换为一个 `tuple`，使用 `make_tuple()`（你也可以传递 `std::tuple(42)`）。

请注意，这种初始化形式是向（无序）`map` 或 `multimap` 中 `emplace()` 新元素所必需的（参见第 7.8.2 节，第 341 页，以及第 7.9.3 节，第 373 页）。

## 便捷函数 `make_pair()`

`make_pair()` 函数模板使你能够在不显式编写类型的情况下创建一个值对。[^5] 例如，不编写

```cpp
std::pair<int,char>(42,'@')
```

你可以编写如下内容：

```cpp
std::make_pair(42, '@')
```

在 C++11 之前，该函数简单地声明和定义如下：

```cpp
namespace std {
  // create value pair only by providing the values
  template <typename T1, typename T2>
    pair<T1,T2> make_pair (const T1& x, const T2& y) {
      return pair<T1,T2>(x,y);
  }
}
```

然而，自 C++11 以来，事情变得更加复杂，因为这个类也以有用的方式处理移动语义。因此，自 C++11 以来，C++ 标准库规定 `make_pair()` 的声明如下：

```cpp
namespace std {
  // create value pair only by providing the values
  template <typename T1, typename T2>
    pair<V1,V2> make_pair (T1&& x, T2&& y);
}
```

其中返回值及其类型 `V1` 和 `V2` 的细节取决于 `x` 和 `y` 的类型。不深入细节，标准现在规定 `make_pair()` 在可能时使用移动语义，否则使用复制语义。此外，它会“衰减”参数，因此表达式 `make_pair("a", "xy")` 产生一个 `pair<const char*,const char*>`，而不是 `pair<const char [2],const char[3]>`（参见第 5.4.2 节，第 132 页）。

`make_pair()` 函数使得可以方便地将一对中的两个值直接传递给需要 `pair` 作为参数的函数。考虑以下示例：

```cpp
void f(std::pair<int,const char*>);
void g(std::pair<const int,std::string>);
...
void foo() {
  f(std::make_pair(42,"empty"));    // pass two values as pair
  g(std::make_pair(42,"chair"));    // pass two values as pair with type conversions
}
```

[^5] 使用 `make_pair()` 不应产生运行时开销。编译器应始终优化任何隐含的开销。

如示例所示，`make_pair()` 即使在类型不完全匹配时也能工作，因为模板构造函数提供隐式类型转换。当使用 `map` 或 `multimap` 编程时，你经常需要这种能力（参见第 7.8.2 节，第 341 页）。

请注意，自 C++11 以来，你也可以改用初始化列表：

```cpp
f(42,"empty");    // pass two values as pair
g(42,"chair");    // pass two values as pair with type conversions
```

然而，带有显式类型描述的表达式有一个优势，因为生成的 `pair` 类型不是从值推导出来的。例如，表达式

```cpp
std::pair<int,float>(42,7.77)
```

与以下结果不同：

```cpp
std::make_pair(42,7.77)
```

后者创建一个 `pair`，其第二个值的类型为 `double`（未限定的浮点字面量具有 `double` 类型）。当使用重载函数或模板时，确切类型可能很重要。这些函数或模板可能例如同时提供 `float` 和 `double` 版本以提高效率。

借助 C++11 的新语义，你可以通过强制使用移动或引用语义来影响 `make_pair()` 产生的类型。对于移动语义，只需使用 `std::move()` 声明传递的参数不再被使用：

```cpp
std::string s, t;
...
auto p = std::make_pair(std::move(s),std::move(t));
// s and t are no longer used
```

要强制使用引用语义，必须使用 `ref()`（强制引用类型）或 `cref()`（强制常量引用类型；两者均由 `<functional>` 提供；参见第 5.4.3 节，第 132 页）。例如，在以下语句中，一个 `pair` 两次引用一个 `int`，因此最终 `i` 的值为 2：

```cpp
#include <utility>
#include <functional>
#include <iostream>

int i = 0;
auto p = std::make_pair(std::ref(i),std::ref(i)); // creates pair<int&,int&>
++p.first;    // increments i
++p.second;   // increments i again
std::cout << "i: " << i << std::endl;    // prints i: 2
```

自 C++11 以来，你还可以使用在 `<tuple>` 中定义的 `tie()` 接口，从 `pair` 中提取值：

```cpp
#include <utility>
#include <tuple>
#include <iostream>

std::pair<char,char> p=std::make_pair('x','y'); // pair of two chars

char c;
std::tie(std::ignore,c) = p; // extract second value into c (ignore first one)
```

实际上，这里 `pair p` 被赋值给一个 `tuple`，其中第二个值是对 `c` 的引用（详情见第 5.1.2 节，第 70 页）。

## Pair 比较

对于两个 `pair` 的比较，C++ 标准库提供了常用的比较运算符。如果两个值都相等，则两个值对相等：

```cpp
namespace std {
    template <typename T1, typename T2>
    bool operator== (const pair<T1,T2>& x, const pair<T1,T2>& y) {
        return x.first == y.first && x.second == y.second;
    }
}
```

在 `pair` 比较中，第一个值优先级更高。因此，如果两个 `pair` 的第一个值不同，则它们的比较结果被用作整个 `pair` 比较的结果。如果成员 `first` 相等，则成员 `second` 的比较产生整体结果：

```cpp
namespace std {
    template <typename T1, typename T2>
    bool operator< (const pair<T1,T2>& x, const pair<T1,T2>& y) {
        return x.first < y.first ||
               (!(y.first < x.first) && x.second < y.second);
    }
}
```

其他比较运算符也相应定义。

## Pair 使用示例

C++ 标准库大量使用 `pair`。例如，（无序）`map` 和 `multimap` 容器使用 `pair` 作为类型来管理其元素（即键/值对）。有关 `map` 和 `multimap` 的一般描述，请参见第 7.8 节，第 331 页；特别是第 6.2.2 节，第 179 页，其中展示了 `pair` 类型的使用示例。

`pair` 类型的对象也在 C++ 标准库内部用于返回两个值的函数中（示例见第 7.7.2 节，第 323 页）。

## 5.1.2 元组

元组在 TR1 中被引入，以将 *pair* 的概念扩展到任意数量的元素。也就是说，元组代表一个异构元素列表，其类型在编译时指定或推导。

然而，由于 TR1 使用 C++98 的语言特性，无法为可变数量的元素定义模板。因此，实现必须指定元组可能拥有的所有元素数量。TR1 的建议是支持至少十个参数，这意味着元组通常定义如下，尽管某些实现确实提供了更多模板参数：

```cpp
template <typename T0 = ..., typename T1 = ..., typename T2 = ...,
          typename T3 = ..., typename T4 = ..., typename T5 = ...,
          typename T6 = ..., typename T7 = ..., typename T8 = ...,
          typename T9 = ...>
class tuple;
```

也就是说，类 *元组* 至少有十个不同类型的模板参数，带有特定于实现的默认值，用于为未使用的元组元素提供默认类型且无功能。这实际上是对可变参数模板的模拟，但在实践中却非常笨拙且非常有限。

借助 C++11，引入了可变参数模板，以使模板能够接受任意数量的模板参数（参见 *第 3.1.9 节，第 26 页*）。因此，发生在 `<tuple>` 中的类 *元组* 的声明现在简化为以下内容：

```cpp
namespace std {
    template <typename... Types>
    class tuple;
}
```

## 元组操作

原则上，元组接口非常简单：

- 你可以通过显式或隐式声明，使用便捷函数 `make_tuple()` 来创建元组。
- 你可以使用函数模板 `get<>()` 来访问元素。

以下是该接口的基本示例：

```cpp
// util/tuple1.cpp

#include <tuple>
#include <iostream>
#include <complex>
#include <string>
using namespace std;
```

