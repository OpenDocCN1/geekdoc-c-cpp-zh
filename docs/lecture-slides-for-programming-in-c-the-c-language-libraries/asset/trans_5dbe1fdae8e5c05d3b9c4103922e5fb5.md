

- 每个非静态成员函数都有隐式参数 *this
- 可以为隐式参数提供引用限定符
- 允许根据 *this 的左值/右值性对成员函数进行重载
- 不能在单个重载集中混合引用限定符和非引用限定符
- 提供了一种机制，用于对左值和右值情况进行不同处理
- 有助于促进移动语义或防止不适用于左值或右值的操作

## 引用限定成员函数示例

```cpp
#include <iostream>

class Widget {
public:
    void func() const &
    {std::cout << "const lvalue\n";}
    void func() &
    {std::cout << "non-const lvalue\n";}
    void func() const &&
    {std::cout << "const rvalue\n";}
    void func() &&
    {std::cout << "non-const rvalue\n";}
};

const Widget getConstWidget() {return Widget();}

int main() {
    Widget w;
    const Widget cw;
    w.func(); // non-const lvalue
    cw.func(); // const lvalue
    Widget().func(); // non-const rvalue
    getConstWidget().func(); // const rvalue
}
```

```cpp
class Int {
public:
    Int(int x = 0) : value_(x) {}
    // only allow prefix increment for lvalues
    Int& operator++() & {++value_; return *this;}
    // The following allows prefix increment for rvalues:
    // Int& operator++() {++value_; return *this;}
    ...
private:
    int value_;
};

int one() {return 1;}

int main() {
    int i = 0;
    int j = ++i; // OK
    // int k = ++one(); // ERROR (not lvalue)
    Int x(0);
    Int y = ++x; // OK
    // Int z = ++Int(1); // ERROR (not lvalue)
}
```

```cpp
#include <iostream>
#include <vector>
#include <utility>

class Buffer {
public:
    Buffer(char value = 0) : data_(1024, value) {}
    void data(std::vector<char>& x) const &
    {
        x = data_;
    }
    void data(std::vector<char>& x) &&
    {
        x = std::move(data_);
    }
    // ...
private:
    std::vector<char> data_;
};

Buffer getBuffer() { return Buffer(42); }

int main() {
    std::vector<char> d;
    Buffer buffer;
    buffer.data(d); // copy into d
    getBuffer().data(d); // move into d
}
```

## 第 3.4.6 节

## 引用折叠和转发引用

## 引用的引用

A reference to a reference is not allowed, since such a construct clearly makes no sense.

```cpp
int i = 0;
int & & j = i; // ILLEGAL: reference to reference
```

Although one cannot directly create a reference to a reference, a reference to a reference can arise indirectly in several contexts.

Typedef name:

```cpp
typedef int& RefToInt;
typedef RefToInt& T; // reference to reference
```

Template function parameters:

```cpp
template <class T> T func(const T& x) {return x;}
int x = 1;
func<int&>(x); // reference to reference
```

Decltype specifier:

```cpp
int i = 1;
decltype((i)) & j = i; // reference to reference
```

- **Auto specifier:**

```cpp
int i = 0;
auto&& j = i; // reference to reference
```

- **Class templates:**

```cpp
template <class T>
struct Thing {
void func(T&&) {} // reference to reference
// if T is reference type
};
Thing<int&> x;
```

If, during type analysis, a reference to a reference type is obtained, the reference to reference is converted to a simple reference via a process called **reference collapsing**.

## 引用折叠规则

Let `TR` denote a type that is a reference to type `T` (where `T` may be cv qualified).

The effect of reference collapsing is summarized below.

| 折叠前 | 折叠后 |
|---|---|
| TR& | T& |
| **const** TR& | T& |
| **volatile** TR& | T& |
| **const volatile** TR& | T& |
| TR&& | TR |
| **const** TR&& | TR |
| **volatile** TR&& | TR |
| **const volatile** TR&& | TR |

In other words:

- 对任何引用的左值引用产生左值引用。
- 对左值引用的右值引用产生左值引用。
- 对右值引用的右值引用产生右值引用。
- 应用于引用类型的任何 cv 限定符都会被丢弃（因为 cv 限定符不能应用于引用）。

## 引用折叠示例

Due to reference collapsing, T&& syntax may not always be an rvalue reference. Example:

```cpp
using IntRef = int&;
int i = 0;
IntRef&& r = i; // r is int& (i.e., lvalue reference)
```

Example:

```cpp
using IntRef = int&;
using IntRefRef = int&&;
using ConstIntRefRef = const int&&;
using ConstIntRef = const int&;
using T1 = const IntRef&; // T1 is int&
using T2 = const IntRefRef&; // T2 is int&
using T3 = IntRefRef&&; // T3 is int&&
using T4 = ConstIntRef&&; // T4 is const int&
using T5 = ConstIntRefRef&&; // T5 is const int&&
```

Example:

```cpp
int i = 0;
int& j = i;
auto&& k = j;
// j cannot be inferred to have type int
// since rvalue reference cannot be bound to lvalue
// j inferred to have type int&
// reference collapsing of int& && yields int&
```

## 转发引用

- A cv-unqualified rvalue reference that appears in a type-deducing context for template parameters is called a forwarding reference.
- Type deduction for template parameters of template functions is defined in such a way as to facilitate perfect forwarding.
- Consider the following template-parameter type-deduction scenario:

```cpp
template<class T>
void f(T&& p);
f(expr); // invoke f
```

- Let E denote the type of the expression expr. The type T is then deduced as follows:
- If expr is an lvalue, T is deduced as E&, in which case the type of p yielded by reference collapsing is E&.
- If expr is an rvalue, T is deduced as E, in which case p will have the type E&&.
- Thus, the type T&& will be an lvalue reference type if expr is an lvalue, and an rvalue reference type if expr is an rvalue.
- Therefore, the lvalue/rvalue-ness of expr can be determined inside f based on whether T&& is an lvalue reference type or rvalue reference type.

```cpp
#include <utility>

template <class T> void f(T&& p);

int main() {
    int i = 42;
    const int ci = i;
    const int& rci = i;
    f(i);
    // i is lvalue with type int
    // T is int&
    // p has type int&
    f(ci);
    // ci is lvalue with type const int
    // T is const int&
    // p has type const int&
    f(rci);
    // rci is lvalue with type const int&
    // T is const int&
    // p has type const int&
    f(2);
    // 2 is rvalue with type int
    // T is int
    // p has type int&&
    f(std::move(i));
    // std::move(i) is rvalue with type int&&
    // T is int
    // p has type int&&
}
```

## 第 3.4.7 节

## 完美转发

- Perfect forwarding is the act of passing a template function's arguments to another function:
- without rejecting any arguments that can be passed to that other function
- without losing any information about the arguments' cv-qualifications or lvalue/rvalue-ness; and
- without requiring overloading.

In C++03, for example, the best approximations of perfect forwarding turn all rvalues into lvalues and require at least two (and often more) overloads.

- Consider a *template* function `wrapper` and another function `func`, each of which takes one argument.
- Suppose that we want to perfectly forward the argument of `wrapper` to `func`.
- The function `wrapper` is to do nothing other than simply call `func`.
- In doing so, `wrapper` must pass its actual argument through to `func`.
- This must be done in such a way that the argument to `wrapper` and argument to `func` have *identical properties* (i.e., match in terms of cv-qualifiers and lvalue/rvalue-ness).
- In other words, the following two function calls must have *identical behavior*, where `expr` denotes an arbitrary expression:
  ```
  wrapper(expr);
  func(expr);
  ```
- The solution to a perfect-forwarding problem, such as this one, turns out to be more difficult than it might first seem.

